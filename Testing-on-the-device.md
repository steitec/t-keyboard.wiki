`tools/s3-tester/` in the repository is a small program for the **T-Deck's ESP32-S3**. It talks to
the keyboard over I2C and prints the results on the USB console (115200 baud).

## Build and install

```
cd tools/s3-tester && pio run      # .pio/build/s3-tester/firmware.bin
```

Install it like other apps, e.g. in [T-Boot](https://github.com/steitec/t-boot) via
**SD** → file → slot, or over USB into slot 1:

```
esptool.py --chip esp32s3 write_flash 0x1A0000 .pio/build/s3-tester/firmware.bin
```

## Sequence

After start-up it waits 3 seconds (time to open the console), then:

1. **Automatic checks** at 100 kHz and 400 kHz, each `PASS` or `FAIL`:
   - `0x04` + read → `00` (this is how Meshtastic detects the keyboard)
   - `0x08` → `C3 01` (version query)
   - raw mode returns 5 bytes
   - two checks with a *repeated start*: they show whether the I2C slave processes commands
     without STOP in time. A `FAIL` here is a known limitation of the Arduino core; apps send a
     STOP (see [[Protocol]]).
2. **Backlight** to look at: on – sleep (off) – change brightness while asleep (stays off) –
   wake (on).
3. **20 s event mode:** press, hold, release keys. Output `P<no>` / `R<no>`
   (key numbers see [[Protocol]]).
4. **20 s standard mode:** type, the characters appear on the console.

At the end it prints the number of failed automatic checks.
