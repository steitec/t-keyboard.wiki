This is exactly how T-Keyboard was first flashed onto a T-Deck (2026-12-09), including the problems
we ran into and how we got past them. [[Installation]] is the short version.

> ## ⚠ Antenna warning – read this first
>
> To get at the keyboard header you have to open the T-Deck, and for that the **LoRa antenna has to
> be unplugged**. **Plug it back in before you connect power for flashing.** Flashing the C3 needs
> the T-Deck switched on, and meanwhile the S3 runs its own firmware as usual. If that firmware
> transmits over LoRa (Meshtastic does, for example right after booting), the transmitter of the
> SX1262 LoRa chip is damaged. The antenna is only allowed to be off while the T-Deck has no power
> at all.
>
> **This happened to us. The SX1262 of our T-Deck is defective.** During flashing the T-Deck was
> switched on several times while the antenna was unplugged. We first thought everything was
> fine, because Meshtastic still exchanged messages with a second Meshtastic device lying right
> next to it. With the second device switched off, the T-Deck finds **no nodes at all**; before
> the conversion it saw **more than 100 nodes** at the same location.
>
> So:
>
> - **Connect the antenna before every power-on – also for flashing, with the case still open**,
>   whatever firmware you think will boot. Do not
>   rely on the S3 booting a firmware that does not transmit (a boot loader may start the last app,
>   an app may fall back to Meshtastic, ...). If the antenna cannot stay connected while the case is
>   open, put a 50 Ω dummy load on the antenna connector.
> - **A test next to a second Meshtastic device proves nothing about the radio**: a damaged
>   receiver still hears a transmitter a few centimetres away. Check the radio with the second
>   device switched off, and compare the number of nodes with the number before opening the T-Deck.
> - The keyboard firmware itself has nothing to do with this; only the radio is affected.

## What we used

- LilyGO T-Deck, opened, **battery unplugged**, **LoRa antenna plugged back in** after opening.
  Ours stayed unplugged while flashing – **that destroyed the radio**, see the warning above. Keep
  the antenna (or a 50 Ω dummy load) connected the whole time the T-Deck has power.
- USB-TTL adapter with a CP2102 (pins 3V3, TXD, RXD, GND, +5V; no DTR/RTS, no level jumper).
  `lsusb` shows `10c4:ea60 Silicon Labs CP210x UART Bridge`, Linux names it `/dev/ttyUSB0`.
- Thin wires, soldered to the keyboard header
- A Linux PC with PlatformIO (its esptool, v4.5.1, is used below), user in group `dialout`

The connections have **no labels** on the board. They are on the right-hand side, below the
microphone, in this order from top to bottom: **TX(21), RX(20), IO09(Boot), RST, GND, VCC**.

## Step 1 – check the adapter's logic level

The C3 only tolerates 3.3 V. A CP210x always works with 3.3 V levels, so it is fine without a
jumper. With a CH340 or an unknown adapter, measure TXD against GND with the adapter plugged in
(but not connected to the T-Deck): it must be about 3.3 V, not 5 V.

The **+5V pin stays unused**.

## Step 2 – wiring

TX and RX are **crossed**:

| Adapter | Wire colour (ours) | Keyboard header |
|---|---|---|
| TXD | yellow | RX (GPIO20) |
| RXD | green | TX (GPIO21) |
| GND | blue | GND |
| 3V3 | orange | **not connected** |
| – | extra wire | IO09 (Boot) |
| – | extra wire | RST (optional) |

**Power the T-Deck from its own USB-C, not from the adapter.** We first connected 3V3 of the
adapter to VCC: the whole T-Deck started (VCC is the T-Deck's 3.3 V rail), which is far more than
the adapter's 3V3 pin can supply. With 3V3 removed and the T-Deck on USB-C it was stable. Never
power from both sides at once.

**The T-Deck's power switch must be on.** With USB-C plugged in but the switch off, the C3 gets no
power and nothing arrives. **Before switching on: is the antenna plugged in?** (Antenna warning
above.)

## Step 3 – check that the C3 talks

Open the port at 115200 baud (e.g. `pio device monitor --port /dev/ttyUSB0 -b 115200`). With the
original firmware running, it prints a line for every I2C poll of the S3:

```
onRequest
onRequest
...
```

What we saw on the way there:

| Symptom | Cause |
|---|---|
| nothing at all | T-Deck switched off |
| a few garbage bytes | TX/RX the wrong way round – swap yellow and green |
| `onRequest` lines | correct |

## Step 4 – boot mode

The adapter has no DTR/RTS, so the C3 has to be put into its bootloader by hand: GPIO9 must be
low while it starts.

What did **not** work for us: holding the stripped wire ends of IO09 and GND together by hand and
tapping RST, or switching off and on while holding them. Contact was not good enough; the C3 always
started normally.

What **worked**:

1. Switch the T-Deck off.
2. **Twist the stripped ends of the IO09 and GND wires firmly together** (a clip works too), so they
   stay connected without your hands.
3. Switch the T-Deck on.

The ROM tells you at 115200 baud which way it went:

```
rst:0x1 (POWERON),boot:0x5 (DOWNLOAD(USB/UART0/1))     <- boot mode, good
waiting for download
```

```
rst:0x1 (POWERON),boot:0xd (SPI_FAST_FLASH_BOOT)       <- normal start, GPIO9 was not low
```

The original firmware's boot log ends with `SHA-256 comparison failed … Attempting to boot
anyway...`; that is harmless.

Leave IO09 twisted to GND until flashing is done.

## Step 5 – esptool

Every call needs `--before no_reset --after no_reset`, because the adapter cannot reset the chip:

```
ESPTOOL="$HOME/.platformio/penv/bin/python $HOME/.platformio/packages/tool-esptoolpy/esptool.py \
  --chip esp32c3 --port /dev/ttyUSB0 --baud 460800 --before no_reset --after no_reset"

$ESPTOOL flash_id
```

Our output:

```
Chip is ESP32-C3 (revision v0.4)
Crystal is 40MHz
Manufacturer: ef
Device: 4016
Detected flash size: 4MB
Staying in bootloader.
```

If it fails with `Invalid head of packet (0x6F)`, the C3 is **not** in boot mode: the `0x6F` is
the "o" of `onRequest`. Go back to step 4.

## Step 6 – back up the original firmware

Read the whole 4 MB twice and compare, so a bad contact cannot spoil the backup. esptool 4.5.1 does
not know `ALL`, so give the size:

```
$ESPTOOL read_flash 0 0x400000 original-backup.bin
$ESPTOOL read_flash 0 0x400000 verify-read.bin
cmp original-backup.bin verify-read.bin && echo IDENTICAL
xxd -l1 -p original-backup.bin        # must print e9
```

Our original backup had the partitions nvs, otadata, app0, app1 and spiffs (the standard Arduino
layout, the same that T-Keyboard uses). Keep the backup somewhere safe and **not** in the
repository.

## Step 7 – flash T-Keyboard

Either the single image from the [release](https://github.com/steitec/t-keyboard/releases):

```
$ESPTOOL write_flash 0x0 t-keyboard-0.1.0-full.bin
```

or the parts from your own build (see [[Development]]):

```
pio run -e c3
$ESPTOOL write_flash -z --flash_mode dio --flash_freq 80m --flash_size 4MB \
  0x0     .pio/build/c3/bootloader.bin \
  0x8000  .pio/build/c3/partitions.bin \
  0xe000  $HOME/.platformio/packages/framework-arduinoespressif32/tools/partitions/boot_app0.bin \
  0x10000 .pio/build/c3/firmware.bin
```

Each part must end with `Hash of data verified.`

## Step 8 – start the new firmware

1. **Untwist IO09** from GND, otherwise the C3 lands in the bootloader again.
2. Switch the T-Deck off and on.

The log at 115200 baud:

```
T-Keyboard start
mode 2 asleep 0
```

`mode 2` means the app on the S3 (here t-64) switched the keyboard to event mode; with an app
that only knows the original protocol it stays at `mode 0`.

While the T-Deck is switched off and the adapter is still connected, the C3 gets a little power
through the adapter's TXD line and keeps resetting – the console shows hundreds of `ESP-ROM:`
banners and garbage. This is harmless, but do not leave it like that for long.

## Step 9 – test, then close the T-Deck

What we checked: every key, ALT+B (backlight), ALT+2 (F2 in t-64), fast typing, several keys at
once, Meshtastic with the original protocol (keyboard detection and typing). See
[[Testing on the device|Testing-on-the-device]] for the S3 test program.

That Meshtastic test only covered the keyboard. It did **not** show that the LoRa radio was
broken, because a second Meshtastic device was lying next to the T-Deck (see the antenna warning
above). Check the radio separately, with no other node nearby.

Then switch off, desolder the wires (IO09 must be left free) and close the T-Deck. The antenna
stays plugged in; if you have to unplug it to close the case, do it only with the power off and
plug it in again before switching on.

## Going back to the original

Boot mode as in step 4, then:

```
$ESPTOOL write_flash 0 original-backup.bin
```
