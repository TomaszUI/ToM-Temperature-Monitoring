# ToM Temperature Monitoring

**v0.1-beta — niezależny projekt społecznościowy, nieoficjalny względem Tuya i OpenBeken.**

Lokalne monitorowanie temperatury, wilgotności i baterii czujników BK7238 z CHT8310, z wykorzystaniem OpenBeken, OpenWrt i SQLite.

10 grudnia 2026 r. uruchomiono sześć czujników bez zależności od chmury Tuya: salon, sypialnia, łazienka, spiżarnia, pomieszczenie hobby i czujnik zewnętrzny.

[English](README.md) | [Szczegółowa procedura migracji (EN)](docs/migration.md)

## Jak to działa

Czujnik budzi się, łączy z Wi-Fi 2,4 GHz, wysyła lokalny pomiar HTTP do routera i przechodzi w głębokie uśpienie. Router zapisuje dane w SQLite, a panel i opcjonalna ramka fotograficzna odczytują aktualne wartości.

- Raportowanie w przybliżeniu co 5 minut.
- Indywidualny fabryczny MAC i rezerwacja DHCP.
- Napięcie baterii: surowy odczyt w mV × 1,506 / 1000.
- Procent baterii: orientacyjna skala liniowa 2,2–3,2 V, a nie rzeczywisty pomiar pojemności.
- Próg aktualności pomiaru: 420 sekund. Alarmy braku pomiaru i niskiej baterii.
- Histereza ogrzewania 1°C; ograniczone czasowo wyłączenia gniazdek oraz lokalne timery powrotu zasilania. Niezależny termostat grzejnika jest niezbędny. Nie jest to certyfikowany system bezpieczeństwa.

## Co jeszcze testujemy

Długoterminową stabilność, czas pracy baterii, zanik internetu, powrót zasilania oraz utratę pomiarów. Nie deklarujemy zakończenia tych testów.

To pierwsza wersja dokumentacyjna. Nie publikujemy prywatnych adresów, kluczy, haseł, kopii firmware ani produkcyjnych baz. Oryginalne narzędzia i firmware pozostają w repozytoriach ich twórców.

## Autorzy i źródła

Projekt ToM, z wykorzystaniem [OpenBeken](https://github.com/openshwprojects/OpenBK7231T_App) oraz [ltchiptool](https://github.com/libretiny-eu/ltchiptool).
