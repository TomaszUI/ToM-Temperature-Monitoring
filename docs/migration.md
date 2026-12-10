# Migration notes: BK7238 / CHT8310

Tested on our specific battery sensor hardware with OpenBeken 1.18.323. Do not assume the same flash layout or pinout on other revisions. Opening and flashing hardware can permanently damage it or void warranty. Work only on hardware you own. Remove the batteries; use verified 3.3 V UART logic and an appropriate regulated supply, common ground, crossed TX/RX and a momentary CEN reset. Do not connect 5 V logic to the chip.

## 1. Read and preserve the original flash

Windows PowerShell, with ltchiptool installed; replace COM7 with your actual UART port.

```powershell
New-Item -ItemType Directory -Force .\Backup
py -3.14 -m ltchiptool -v flash read -d COM7 -B 115200 -b 115200 -t 120 bk7238 .\Backup\original.bin
Get-Item .\Backup\original.bin
Get-FileHash .\Backup\original.bin
```

Reset CEN when the tool requests a connection. Require a successful completed read and exactly 2,097,152 bytes for this 2 MiB layout. Keep the backup private; it may contain credentials and device-specific calibration.

## 2. Extract the device-specific RF sector

For the particular factory images observed here, the RF TLV header was at 0x1E3000, and the original MAC at sector offset 0x24. Check these assumptions against your own hardware and backup. Do not proceed if they do not match.

```powershell
$b=[IO.File]::ReadAllBytes((Resolve-Path .\Backup\original.bin))
if($b.Length -ne 2097152){throw 'Incomplete backup'}
if([BitConverter]::ToString($b,0x1e3000,4) -ne '54-4C-56-00'){throw 'Unexpected RF layout'}
$rf=New-Object byte[] 4096
[Array]::Copy($b,0x1e3000,$rf,0,4096)
[IO.File]::WriteAllBytes((Join-Path (Get-Location) 'Backup\rf.bin'),$rf)
[BitConverter]::ToString($rf,0x24,6)
```

## 3. Flash and restore RF

Obtain the correct BK7238 QIO image from the upstream release. The procedure below retained the existing bootloader by starting at 0x11000. The OpenBeken RF destination used successfully on this board is 0x1E0000, not the factory offset 0x1E3000. Verify the layout for your revision first.

```powershell
py -3.14 -m ltchiptool -v flash write -d COM7 -B 115200 -b 115200 -t 120 -f bk7238 -s 0x11000 -S 0x11000 .\OpenBK7238_QIO_1.18.323.bin
if($LASTEXITCODE -ne 0){throw 'Firmware write failed'}
py -3.14 -m ltchiptool -v flash write -d COM7 -B 115200 -b 115200 -t 120 -f bk7238 -s 0x1E0000 .\Backup\rf.bin
if($LASTEXITCODE -ne 0){throw 'RF write failed'}
```

Power-cycle, configure your own Wi-Fi via the device setup access point, check that the MAC matches the backup, and reserve its IP in DHCP. Never copy RF sectors between devices. The first prototype used a unique-in-our-installation default MAC; subsequent devices restored their individual factory addresses.

## 4. Configure sensor and ADC

OpenBeken console commands tested on this board:

```text
SetPinRole 22 CHT83XX_SDA
SetPinChannel 22 2 0
SetPinRole 23 CHT83XX_SCK
SetPinRole 20 BAT_ADC
SetPinChannel 20 4
setChannelType 2 temperature_div10
setChannelType 0 Humidity
startDriver Battery
Battery_Setup 2000 3200 1 2400 4096
Battery_Cycle 1
startDriver CHT83XX
GetChannel 2
GetChannel 0
```

Channel 2 is temperature in tenths of a degree Celsius, channel 0 humidity in percent. Verify both values before enabling sleep.

ADC measurements on the prototype (reference voltage / raw reported mV): 3.2 V / 2127, 2.8 V / 1858, 2.5 V / 1657, 2.2 V / 1454. Receiver calibration: V = raw_mV × 1.506 / 1000. Display estimate: clamp(round((V − 2.2) × 100), 0, 100). This is board-specific and not a calibrated state-of-charge model; verify with your own supply and batteries.

## 5. Local reporting and sleep

Test a manual report before enabling the startup script. Replace ROUTER_IP and SENSOR_ENDPOINT with your own local receiver. The receiver must accept temperature in tenths of a degree, humidity in percent and raw battery mV. Do not use a public internet endpoint.

```text
SendGET http://ROUTER_IP/cgi-bin/SENSOR_ENDPOINT?t=$CH2&h=$CH0&v=$batteryVoltage
```

Example startup command from the installation:

```text
backlog SetPinRole 22 CHT83XX_SDA;SetPinChannel 22 2 0;SetPinRole 23 CHT83XX_SCK;SetPinRole 20 BAT_ADC;SetPinChannel 20 4;startDriver Battery;Battery_Setup 2000 3200 1 2400 4096;Battery_Cycle 1;startDriver CHT83XX;addRepeatingEvent 8 -1 SendGET http://ROUTER_IP/cgi-bin/SENSOR_ENDPOINT?t=$CH2&h=$CH0&v=$batteryVoltage&ack=1;addRepeatingEvent 30 1 DeepSleep 290
```

The receiver stores a valid report first, then requests DeepSleep 290 back from the sensor. A timeout on that request can occur as the sensor disconnects; it is not proof of an acknowledged sleep. The local 30-second fallback avoids indefinite wakefulness. Verify actual subsequent reports. With no receiver-side sleep request the fallback cycle can exceed five minutes.

## 6. Receiver and thermostat design

The live receiver is private and not distributed in this beta. Implementation requirements:

- Restrict access to the trusted local IoT network. Source IP/MAC checks and reservations are not cryptographic authentication.
- Validate finite temperature, humidity and battery readings, keep source identifiers stable, and persist a server-side timestamp.
- Suppress near-identical retry duplicates within 30 seconds. Preserve history in SQLite.
- Mark local temperature stale after 420 seconds. Do not allow cloud polling to overwrite local measurements.
- A stale sensor disables temperature-based pauses. Existing price-based scheduling is a separate rule; do not confuse stale-data fallback with unconditional heating.
- Use 1 °C hysteresis and confirmed relay/timer readback, with finite pauses and independent appliance thermostats. No unattended operation until appropriate electrical safety and outage behavior are verified.

Long-duration tests, fault injection and a standalone reference implementation remain planned.
