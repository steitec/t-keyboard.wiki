# Comparison with the original firmware

T-Keyboard compared with LilyGO's original keyboard firmware (as of June 2025, see
[docs/reference](https://github.com/steitec/t-keyboard/blob/main/docs/reference/Keyboard_ESP32C3_original.ino)).

| | LilyGO original firmware | T-Keyboard |
|---|---|---|
| Meshtastic and existing apps | ✅ | ✅ same characters, same commands `0x01`–`0x04` |
| Raw mode, ALT+B, ALT+C | ✅ | ✅ unchanged |
| Typing fast | ❌ buffer for **one** character: the next key press overwrites a character the S3 has not fetched yet | ✅ queue of 32 characters, nothing is lost |
| Several keys in the same scan | ❌ only the last one arrives | ✅ each arrives exactly once |
| Debouncing | ❌ none: a bouncing contact can type a character twice | ✅ 5 ms per key |
| Scan rate | ⚠️ about 35 ms per pass (1 ms wait per key) | ✅ every 1 ms |
| Raw mode values | ⚠️ not debounced | ✅ debounced |
| Brightness command `0x01` | ❌ bug: it also swallows the next byte, so in `0x01 0x80 0x05` the `0x05` is lost | ✅ fixed |
| Backlight off/on with the screen | ❌ the app must remember the brightness and set it again | ✅ sleep `0x05` / wake `0x06`, the keyboard remembers it |
| Press **and** release of every key (games, Shift/SYM/ALT alone) | ❌ only by polling raw mode and comparing yourself; a short tap between two polls is lost | ✅ event mode `0x07`, also several keys at once, overflow marker |
| Detect the firmware | ❌ not possible | ✅ version query `0x08` → `0xC3 0x01` |
| Automated tests | ❌ none | ✅ unit tests for all logic (`pio test -e native`) |

✅ works · ⚠️ works with limits · ❌ missing or faulty

What speaks for the original: it is pre-installed, and changing it means opening the T-Deck and
flashing over serial (mind the [[antenna warning|Flashing-step-by-step]]). An app written for T-Keyboard still runs
with the original firmware: it detects it with `0x08` and falls back to characters
([[Using it in your app|Using-it-in-your-app]]).
