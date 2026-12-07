## Layout

```
src/core/   logic without hardware: debouncing, original characters, backlight, protocol
src/hw/     matrix scanning, I2C slave
src/main.cpp
test/       Unity tests, one folder per module
tools/s3-tester/   test program for the T-Deck (ESP32-S3)
docs/reference/    LilyGO's original firmware (MIT), the reference for compatibility
```

All logic lives in `src/core/` and runs without hardware. `src/hw/` only reads the key matrix,
sets the PWM and hands the I2C accesses to the core.

## Build and test

```
pio test -e native     # all tests on the PC
pio run -e c3          # firmware -> .pio/build/c3/firmware.bin
```

Platform `espressif32@6.9.0` (Arduino core 2.0.17), board `esp32-c3-devkitm-1`.

## Hardware

| Function | GPIO |
|---|---|
| I2C SDA / SCL (slave 0x55) | 2 / 10 |
| Rows | 0, 3, 19, 12, 18, 6, 7 |
| Columns | 1, 4, 5, 11, 13 |
| Backlight (PWM) | 9 |
| UART (flashing, log) | 20 (RX), 21 (TX) |

## Compatibility

The reference is `examples/Keyboard_ESP32C3` from the
[LilyGO repository](https://github.com/Xinyuan-LilyGO/T-Deck) (commit `12f12f8`). The tests in
`test/test_legacy/` pin the original's characters, including its quirks (e.g. Shift subtracts 32,
also on the symbol layer).
