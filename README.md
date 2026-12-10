# ToM Temperature Monitoring

**v0.1-beta — independent community project, not an official Tuya or OpenBeken product.**

Local battery-powered temperature and humidity monitoring using BK7238-based sensors, OpenBeken and OpenWrt. Six sensors were migrated successfully on 2026-12-10. Continuous battery-life and unattended heating reliability tests are still in progress.

[Polska dokumentacja](README.pl.md) | [Migration guide](docs/migration.md)

## Architecture

Sensor (CHT8310 + BK7238) → 2.4 GHz Wi-Fi → local HTTP receiver on OpenWrt → SQLite → dashboard and optional photo frame. No Tuya cloud dependency for these six temperature sensors.

- Approximately five-minute reporting with deep sleep between reports.
- Temperature, humidity and calibrated battery voltage.
- Per-device original MAC preservation and DHCP reservations.
- Freshness threshold of 420 seconds for local reports.
- Heating controller uses 1 °C hysteresis, confirmed relay states and bounded device-side timers. Its fallback restores power to heaters with independent working thermostats. The controller is not a safety-certified thermostat. Test network/power failures before unattended operation.

## Status

Six sensors reporting locally, including outdoor measurements below zero. A first battery ADC calibration was performed against a bench supply. Actual battery endurance, environmental suitability, missed-report recovery and power-failure behavior are not yet validated over long periods.

This initial release documents the working approach rather than distributing the live private installation. No credentials, private backups or production databases are included. The example startup sequence requires a compatible local receiver; it is not a standalone deployment.

## Upstream projects

- [OpenBeken](https://github.com/openshwprojects/OpenBK7231T_App)
- [OpenBeken commands](https://github.com/openshwprojects/OpenBK7231T_App/blob/main/docs/commands.md)
- [OpenBeken drivers](https://github.com/openshwprojects/OpenBK7231T_App/blob/main/docs/drivers.md)
- [ltchiptool](https://github.com/libretiny-eu/ltchiptool)

Upstream firmware and tools are not redistributed here; their respective licenses apply. This repository contains project documentation only at this stage. Contributions and reproducible test reports are welcome.
