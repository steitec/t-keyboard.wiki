The keyboard has its own ESP32-C3. It is flashed **over serial**, because its USB pins
(GPIO18/19) are used as keyboard rows.

## What you need

- A USB-TTL adapter with 3.3 V levels, e.g. with a CP2102 (pins 3V3, TXD, RXD, GND, +5V)
- [esptool](https://github.com/espressif/esptool) (`pip install esptool`) or PlatformIO

## Wiring

| Adapter | Keyboard C3 |
|---|---|
| TXD | GPIO20 (RX) |
| RXD | GPIO21 (TX) |
| GND | GND |
| 3V3 | 3V3 – only when the T-Deck is switched off |

> **Never connect +5V to the board.**

The CP2102 has no DTR/RTS, so enter **boot mode by hand**:
hold GPIO9 to GND, briefly tap EN to GND, release GPIO9.

## 1. Back up the original firmware

Before the first flash, so you can always go back:

```
esptool.py --chip esp32c3 --port /dev/ttyUSB0 flash_id
esptool.py --chip esp32c3 --port /dev/ttyUSB0 read_flash 0 ALL original-backup.bin
```

## 2. Flash T-Keyboard

From source (see [[Development]]):

```
pio run -e c3 -t upload --upload-port /dev/ttyUSB0
pio device monitor -e c3 --port /dev/ttyUSB0
```

The log shows `T-Keyboard start`, then mode and brightness changes.

## Back to the original

```
esptool.py --chip esp32c3 --port /dev/ttyUSB0 write_flash 0 original-backup.bin
```
