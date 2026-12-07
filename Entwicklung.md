## Aufbau

```
src/core/   Logik ohne Hardware: Entprellung, Original-Zeichen, Beleuchtung, Protokoll
src/hw/     Matrix-Abtastung, I2C-Slave
src/main.cpp
test/       Unity-Tests, ein Ordner je Modul
tools/s3-tester/   Prüfprogramm für den T-Deck (ESP32-S3)
docs/reference/    Original-Firmware von LilyGO (MIT), Maßstab für die Kompatibilität
```

Die gesamte Logik liegt in `src/core/` und läuft ohne Hardware. `src/hw/` liest nur die Tastenmatrix,
setzt die PWM und reicht die I2C-Zugriffe an den Kern weiter.

## Bauen und Testen

```
pio test -e native     # alle Tests auf dem PC
pio run -e c3          # Firmware -> .pio/build/c3/firmware.bin
```

Plattform `espressif32@6.9.0` (Arduino-Core 2.0.17), Board `esp32-c3-devkitm-1`.

## Hardware

| Funktion | GPIO |
|---|---|
| I2C SDA / SCL (Slave 0x55) | 2 / 10 |
| Zeilen | 0, 3, 19, 12, 18, 6, 7 |
| Spalten | 1, 4, 5, 11, 13 |
| Beleuchtung (PWM) | 9 |
| UART (Flashen, Log) | 20 (RX), 21 (TX) |

## Kompatibilität

Maßstab ist `examples/Keyboard_ESP32C3` aus dem
[LilyGO-Repository](https://github.com/Xinyuan-LilyGO/T-Deck) (Commit `12f12f8`). Die Tests in
`test/test_legacy/` legen die Zeichen des Originals fest, auch seine Eigenheiten (z. B. Shift zieht 32 ab,
auch auf der Symbolebene).
