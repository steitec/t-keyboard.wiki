Die Tastatur hat einen eigenen ESP32-C3. Er wird **seriell** geflasht, weil seine USB-Pins
(GPIO18/19) als Tastenzeilen benutzt werden.

## Was man braucht

- USB-TTL-Adapter mit 3,3-V-Pegel, z. B. mit CP2102 (Pins 3V3, TXD, RXD, GND, +5V)
- [esptool](https://github.com/espressif/esptool) (`pip install esptool`) oder PlatformIO

## Verkabelung

| Adapter | Tastatur-C3 |
|---|---|
| TXD | GPIO20 (RX) |
| RXD | GPIO21 (TX) |
| GND | GND |
| 3V3 | 3V3 – nur wenn der T-Deck aus ist |

> **Niemals +5V an die Platine.**

Der CP2102 hat kein DTR/RTS, deshalb startet man den **Bootmodus von Hand**:
GPIO9 auf GND halten, EN kurz auf GND tippen, GPIO9 loslassen.

## 1. Original-Firmware sichern

Vor dem ersten Flashen, damit man jederzeit zurück kann:

```
esptool.py --chip esp32c3 --port /dev/ttyUSB0 flash_id
esptool.py --chip esp32c3 --port /dev/ttyUSB0 read_flash 0 ALL original-backup.bin
```

## 2. T-Keyboard flashen

Aus dem Quellcode (siehe [[Entwicklung]]):

```
pio run -e c3 -t upload --upload-port /dev/ttyUSB0
pio device monitor -e c3 --port /dev/ttyUSB0
```

Im Log erscheint `T-Keyboard start`, danach Modus- und Helligkeitswechsel.

## Zurück zum Original

```
esptool.py --chip esp32c3 --port /dev/ttyUSB0 write_flash 0 original-backup.bin
```
