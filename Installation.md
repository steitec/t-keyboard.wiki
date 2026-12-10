The keyboard has its own ESP32-C3. It is flashed **over serial**, because its USB pins
(GPIO18/19) are used as keyboard rows. [[Flashing step by step|Flashing-step-by-step]] describes
exactly how we did it the first time, including the problems we ran into.

> **⚠ Antenna: plug the LoRa antenna back in before flashing.** Opening the T-Deck means
> unplugging the antenna, but flashing needs the T-Deck switched on, and the S3 keeps running its
> own firmware meanwhile. If it transmits over LoRa (e.g. Meshtastic), the SX1262 is damaged. So the
> antenna (or a 50 Ω dummy load) must be connected **whenever the T-Deck has power – also while
> flashing with the case open**. This happened to us: our T-Deck's LoRa radio is defective since
> then. Details in [[Flashing step by step|Flashing-step-by-step]].

## What you need

- A USB-TTL adapter with **3.3 V logic levels**, e.g. with a CP2102 (pins 3V3, TXD, RXD, GND, +5V).
  A CP210x always uses 3.3 V; check a CH340 with a multimeter on TXD.
- PlatformIO (it ships esptool), or [esptool](https://github.com/espressif/esptool)
- A short wire or clip for the boot pin

## Wiring

The connections have **no labels** on the board. They are on the right-hand side, below the
microphone, in this order from top to bottom: TX(21), RX(20), IO09(Boot), RST, GND, VCC.

| Adapter | Keyboard header |
|---|---|
| TXD | RX (GPIO20) |
| RXD | TX (GPIO21) |
| GND | GND |
| 3V3 | leave open |
| +5V | **never connect** |

**Power:** VCC on the header is the T-Deck's 3.3 V rail. Feeding it from the adapter powers the
whole T-Deck (S3, display), which is more than a typical adapter's 3V3 pin can supply. Power the
T-Deck from its own USB-C instead, **switched on**, with the battery disconnected. Never power from
both sides at once.

While the T-Deck is switched off, the C3 is partly powered through the adapter's TXD line and keeps
resetting (a flood of `ESP-ROM:` banners on the console). This is harmless, but do not leave it like
that for long.

## Boot mode

The adapter has no DTR/RTS, so enter the bootloader by hand. Holding loose wire ends together is
not reliable enough. This works:

1. T-Deck off.
2. Twist the wires from IO09 and GND firmly together (or use a clip).
3. T-Deck on. The C3 now waits in the bootloader.
4. Untwist IO09 only after flashing, then switch the T-Deck off and on to start the firmware.

At 115200 baud the ROM confirms it:

```
rst:0x1 (POWERON),boot:0x5 (DOWNLOAD(USB/UART0/1))
waiting for download
```

`boot:0xc`/`0xd`/`0xf (SPI_FAST_FLASH_BOOT)` means GPIO9 was not low during power-up. The
original firmware prints `onRequest` for every I2C poll; if esptool reports
`Invalid head of packet (0x6F)`, that text is what it sees, and the C3 is not in boot mode.

## esptool

Every call needs `--before no_reset --after no_reset`, because there is no DTR/RTS. With
PlatformIO's esptool:

```
ESPTOOL="$HOME/.platformio/penv/bin/python $HOME/.platformio/packages/tool-esptoolpy/esptool.py \
  --chip esp32c3 --port /dev/ttyUSB0 --baud 460800 --before no_reset --after no_reset"
```

## 1. Back up the original firmware

Before the first flash, so you can always go back. The keyboard C3 has 4 MB of flash; give the
size explicitly, since older esptool versions (such as PlatformIO's 4.5.1) do not know `ALL`:

```
$ESPTOOL flash_id
$ESPTOOL read_flash 0 0x400000 original-backup.bin
$ESPTOOL read_flash 0 0x400000 verify-read.bin
cmp original-backup.bin verify-read.bin && echo OK
```

The first byte of a good backup is `0xE9`.

## 2. Flash T-Keyboard

With the C3 in boot mode, either the single image from the
[latest release](https://github.com/steitec/t-keyboard/releases):

```
$ESPTOOL write_flash 0x0 t-keyboard-0.1.0-full.bin
```

or from source (see [[Development]]):

```
pio run -e c3
$ESPTOOL write_flash -z --flash_mode dio --flash_freq 80m --flash_size 4MB \
  0x0     .pio/build/c3/bootloader.bin \
  0x8000  .pio/build/c3/partitions.bin \
  0xe000  $HOME/.platformio/packages/framework-arduinoespressif32/tools/partitions/boot_app0.bin \
  0x10000 .pio/build/c3/firmware.bin
```

Untwist IO09, switch the T-Deck off and on, and watch the log:

```
pio device monitor -e c3 --port /dev/ttyUSB0
```

It shows `T-Keyboard start`, then `mode <n> asleep <n>` once the S3 talks to it, and brightness
changes.

## Back to the original

In boot mode:

```
$ESPTOOL write_flash 0 original-backup.bin
```
