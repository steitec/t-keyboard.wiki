# T-Keyboard

T-Keyboard is a **replacement firmware for the keyboard controller (ESP32-C3) of the LilyGO T-Deck**.
For Meshtastic and every other program it behaves like LilyGO's original firmware. Your own apps
get additional commands:

- **Sleep / wake** for the keyboard backlight (`0x05` / `0x06`): the app switches the light off and
  on together with the screen, the keyboard remembers the brightness.
- **Event mode** (`0x07`): press and release of every key, also several at once – e.g. for games in
  the C64 emulator [t-64](https://github.com/steitec/t-64).
- **Version query** (`0x08`): apps detect the new firmware and otherwise keep the old behaviour.
- **Debouncing and a queue:** no character is lost when typing fast.

All differences at a glance: [[Comparison with the original|Comparison-with-the-original]].

> **Status:** version 0.1.0 is tested on the PC and on the device (all keys, backlight, event mode
> in t-64, keyboard in Meshtastic). Back up the original firmware before flashing (see
> [[Installation]]).

> **⚠ Antenna warning:** the LoRa antenna is unplugged to open the T-Deck – **plug it back in before
> flashing**. Flashing needs the T-Deck switched on, so the antenna must be connected whenever it
> has power, also with the case open. Our T-Deck was flashed without antenna, and its **SX1262
> LoRa radio is defective** since then. See [[Flashing step by step|Flashing-step-by-step]].

## Pages

- [[Comparison with the original|Comparison-with-the-original]] – what T-Keyboard does better, at a glance
- [[Installation]] – wiring, backing up the original, flashing, going back to the original
- [[Flashing step by step|Flashing-step-by-step]] – exactly how we flashed it the first time, with pitfalls
- [[Protocol]] – all I2C commands, events, key numbers, example code for apps
- [[Using it in your app|Using-it-in-your-app]] – a driver for your app that also works with the original firmware
- [[Testing on the device|Testing-on-the-device]] – the S3 test program
- [[Development]] – layout, tests, building
- [[Changelog]]
