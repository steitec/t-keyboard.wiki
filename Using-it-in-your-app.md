This page shows how your own T-Deck app uses the T-Keyboard firmware **and still works for users
whose keyboard runs LilyGO's original firmware** – then simply without the new features.

The complete, buildable example is in the repository:
[examples/app-integration](https://github.com/steitec/t-keyboard/tree/main/examples/app-integration).
Copy the folder `lib/TDeckKeyboard/` into your project; it has no dependencies besides `Wire`.

## How the fallback works

| | T-Keyboard firmware | Original firmware |
|---|---|---|
| Detection | `0x08` → `C3 01` | `0x08` is ignored, the reply is a character or `00` |
| Mode | event mode `0x07` | standard mode `0x04` |
| `poll()` returns | press **and** release, key number, character | characters only (`key = kNoKey`, `pressed = true`) |
| `isHeld(key)` | works (Shift, ALT, arrows for games …) | always `false` |
| `sleep()` / `wake()` | `0x05` / `0x06`, the keyboard remembers the brightness | `0x01 0` / `0x01 <brightness>`, the driver remembers it |
| ALT+B | ends the sleep, lights up | toggles the light (original behaviour) |

Rules that keep both firmwares happy:

- **Detect once at start** (`begin()`) and keep the result. Do not send new commands to an
  old keyboard: they are ignored, but you would wait for answers that never come.
- **Always end a write with a STOP** (`Wire.endTransmission()`, not `false`) before reading.
- **Write your app against the common part** – characters from `ev.ch` – and use press/release
  only as an extra where `hasNewFirmware()` is `true`.
- With the original firmware, one character typed during start-up can be swallowed by the
  version query. That is harmless.

## Using the driver

```cpp
TDeckKeyboard keyboard;

void setup() {
    pinMode(10, OUTPUT); digitalWrite(10, HIGH);   // power for keyboard, LoRa, ...
    delay(500);
    Wire.begin(18, 8);
    keyboard.begin(Wire);                          // detects the firmware
    keyboard.setBrightness(128);
}

void loop() {
    TDeckKeyboard::Event ev;
    while (keyboard.poll(ev)) {
        if (ev.ch) typeCharacter(ev.ch);                     // works with both firmwares
        if (keyboard.hasNewFirmware() && ev.key == 5)        // 5 = Space
            ev.pressed ? startFire() : stopFire();           // only with the new firmware
    }
    delay(10);
}

void screenOff() { /* ...your screen... */ keyboard.sleep(); }
void screenOn()  { /* ...your screen... */ keyboard.wake(); }
```

Key numbers are listed on the [[Protocol]] page.

## The complete example

The example app prints every key on the USB console and switches screen and keyboard light off
after 15 seconds without input. Any key wakes both; that key is not typed.

```
cd examples/app-integration && pio run -t upload && pio device monitor
```

### `src/main.cpp`

```cpp
// Example app for the LilyGO T-Deck: reads the keyboard with the TDeckKeyboard driver and
// switches screen and keyboard light off after 15 s without input. Any key wakes both.
// Works with the T-Keyboard firmware and with LilyGO's original keyboard firmware.
#include <Arduino.h>
#include <Wire.h>
#include "TDeckKeyboard.h"

namespace {
constexpr int kPowerOnPin = 10;   // powers keyboard, LoRa, ...
constexpr int kScreenLightPin = 42;
constexpr int kSdaPin = 18;
constexpr int kSclPin = 8;
constexpr uint32_t kIdleMs = 15000;

TDeckKeyboard keyboard;
uint32_t lastInputMs = 0;
bool screenOn = true;
uint8_t wakeKey = TDeckKeyboard::kNoKey;  // the key that woke us: swallow its release too

void setScreen(bool on) {
    if (on == screenOn) return;
    screenOn = on;
    digitalWrite(kScreenLightPin, on ? HIGH : LOW);
    if (on) keyboard.wake();
    else keyboard.sleep();
}
}  // namespace

void setup() {
    Serial.begin(115200);
    pinMode(kPowerOnPin, OUTPUT);
    digitalWrite(kPowerOnPin, HIGH);
    pinMode(kScreenLightPin, OUTPUT);
    digitalWrite(kScreenLightPin, HIGH);
    delay(500);  // the keyboard controller needs a moment after power-on
    Wire.begin(kSdaPin, kSclPin);

    if (!keyboard.begin(Wire)) {
        Serial.println("No keyboard found");
        return;
    }
    Serial.println(keyboard.hasNewFirmware() ? "T-Keyboard firmware: events, sleep/wake"
                                             : "Original keyboard firmware: characters only");
    keyboard.setBrightness(128);
    lastInputMs = millis();
}

void loop() {
    TDeckKeyboard::Event ev;
    while (keyboard.poll(ev)) {
        lastInputMs = millis();
        if (!screenOn) {
            setScreen(true);  // a key wakes the device ...
            wakeKey = ev.key;
            continue;         // ... but is not typed
        }
        if (!ev.pressed && ev.key == wakeKey) {
            wakeKey = TDeckKeyboard::kNoKey;
            continue;
        }
        if (ev.key != TDeckKeyboard::kNoKey) {
            Serial.printf("key %u %s", ev.key, ev.pressed ? "pressed " : "released");
            if (ev.ch) Serial.printf("  '%c'", ev.ch);
            Serial.println();
        } else if (ev.ch) {
            Serial.printf("char '%c'\n", ev.ch);  // original firmware
        }
    }
    if (screenOn && millis() - lastInputMs > kIdleMs) setScreen(false);
    delay(10);
}
```

### `lib/TDeckKeyboard/src/TDeckKeyboard.h`

```cpp
// Driver for the LilyGO T-Deck keyboard (I2C 0x55).
//
// With the T-Keyboard firmware it uses event mode (press and release of every key) and
// sleep/wake for the backlight. With LilyGO's original firmware it falls back to reading
// single characters and to switching the backlight with the brightness command.
// The app code is the same for both.
#pragma once
#include <Arduino.h>
#include <Wire.h>

class TDeckKeyboard {
public:
    static constexpr uint8_t kAddress = 0x55;
    static constexpr uint8_t kNoKey = 0xFF;

    struct Event {
        uint8_t key;   // key number 0..34 (see the Protocol page), kNoKey with the original firmware
        bool pressed;  // true = pressed, false = released (original firmware: always true)
        char ch;       // character for this press (0 = none, e.g. Shift itself or a release)
    };

    // wire must already be started (on the T-Deck: Wire.begin(18, 8)).
    // Returns false if no keyboard answers.
    bool begin(TwoWire& wire = Wire);

    // true: T-Keyboard firmware (events, sleep/wake); false: original firmware.
    bool hasNewFirmware() const { return newFirmware_; }

    // Call every 5-15 ms. Returns true and fills ev if something happened.
    bool poll(Event& ev);

    // true while the key is held (only with the new firmware).
    bool isHeld(uint8_t key) const { return key < 35 && (held_ >> key) & 1ull; }

    void setBrightness(uint8_t duty);  // 0..255, works with both firmwares
    void sleep();                      // backlight off together with the screen
    void wake();                       // backlight back to the previous brightness

private:
    void send(uint8_t cmd);
    void send(uint8_t cmd, uint8_t arg);
    char charFor(uint8_t key) const;

    TwoWire* wire_ = nullptr;
    bool newFirmware_ = false;
    bool asleep_ = false;
    uint8_t brightness_ = 0;
    uint64_t held_ = 0;  // bit n = key n held
};
```

### `lib/TDeckKeyboard/src/TDeckKeyboard.cpp`

```cpp
#include "TDeckKeyboard.h"

namespace {
constexpr uint8_t kCmdBrightness = 0x01;
constexpr uint8_t kCmdModeKey = 0x04;
constexpr uint8_t kCmdSleep = 0x05;
constexpr uint8_t kCmdWake = 0x06;
constexpr uint8_t kCmdModeEvent = 0x07;
constexpr uint8_t kCmdVersion = 0x08;
constexpr uint8_t kVersionMagic = 0xC3;
constexpr uint8_t kOverflow = 0x7F;
constexpr uint8_t kReleased = 0x80;

// Key numbers (col * 7 + row) of the special keys
constexpr uint8_t kKeySym = 2, kKeyAlt = 4, kKeyLShift = 13, kKeyRShift = 17;
constexpr uint8_t kKeyEnter = 24, kKeyBackspace = 31;

// Characters by key number, same as the original firmware (0 = no character)
const char kBase[35] = {
    'q', 'w', 0, 'a', 0, ' ', 0,      // SYM, ALT, Mic
    'e', 's', 'd', 'p', 'x', 'z', 0,  // left Shift
    'r', 'g', 't', 0, 'v', 'c', 'f',  // right Shift
    'u', 'h', 'y', 0, 'b', 'n', 'j',  // Enter
    'o', 'l', 'i', 0, '$', 'm', 'k',  // Backspace
};
const char kSymbol[35] = {
    '#', '1', 0, '*', 0, 0, '0',
    '2', '4', '5', '@', '8', '7', 0,
    '3', '/', '(', 0, '?', '9', '6',
    '_', ':', ')', 0, '!', ',', ';',
    '+', '"', '-', 0, 0, '.', '\'',
};
}  // namespace

bool TDeckKeyboard::begin(TwoWire& wire) {
    wire_ = &wire;
    wire_->beginTransmission(kAddress);
    if (wire_->endTransmission() != 0) return false;

    // Version query. Always end the write with a STOP before reading.
    send(kCmdVersion);
    uint8_t reply[2] = {};
    if (wire_->requestFrom(kAddress, (uint8_t)2) == 2) {
        reply[0] = wire_->read();
        reply[1] = wire_->read();
    }
    // The original firmware ignores 0x08 and answers with a character or 0x00, never 0xC3.
    newFirmware_ = reply[0] == kVersionMagic && reply[1] >= 1;

    send(newFirmware_ ? kCmdModeEvent : kCmdModeKey);
    return true;
}

bool TDeckKeyboard::poll(Event& ev) {
    if (wire_->requestFrom(kAddress, (uint8_t)1) != 1) return false;
    const uint8_t b = wire_->read();
    if (b == 0) return false;

    if (!newFirmware_) {  // original firmware: b is a character
        ev = {kNoKey, true, static_cast<char>(b)};
        return true;
    }
    if (b == kOverflow) {
        // Events were lost: start again. 0x07 reports every key held right now.
        held_ = 0;
        send(kCmdModeEvent);
        return false;
    }
    const uint8_t key = (b & 0x7F) - 1;
    if (key >= 35) return false;
    const bool pressed = !(b & kReleased);
    if (pressed) held_ |= 1ull << key;
    else held_ &= ~(1ull << key);
    ev = {key, pressed, pressed ? charFor(key) : static_cast<char>(0)};
    return true;
}

char TDeckKeyboard::charFor(uint8_t key) const {
    if (key == kKeyEnter) return '\r';
    if (key == kKeyBackspace) return '\b';
    if (isHeld(kKeyAlt)) return 0;  // ALT combinations: the app decides (see isHeld)
    char c = isHeld(kKeySym) ? kSymbol[key] : kBase[key];
    if (c >= 'a' && c <= 'z' && (isHeld(kKeyLShift) || isHeld(kKeyRShift))) c -= 32;
    return c;
}

void TDeckKeyboard::setBrightness(uint8_t duty) {
    brightness_ = duty;
    // New firmware while asleep: only stores the value for wake(). Original firmware has no
    // sleep, so don't switch the light on behind the screen's back.
    if (newFirmware_ || !asleep_) send(kCmdBrightness, duty);
}

void TDeckKeyboard::sleep() {
    if (asleep_) return;
    asleep_ = true;
    if (newFirmware_) send(kCmdSleep);
    else send(kCmdBrightness, 0);  // fallback: switch off, wake() sets it again
}

void TDeckKeyboard::wake() {
    if (!asleep_) return;
    asleep_ = false;
    if (newFirmware_) send(kCmdWake);
    else send(kCmdBrightness, brightness_);
}

void TDeckKeyboard::send(uint8_t cmd) {
    wire_->beginTransmission(kAddress);
    wire_->write(cmd);
    wire_->endTransmission();  // STOP – required before the next read
}

void TDeckKeyboard::send(uint8_t cmd, uint8_t arg) {
    wire_->beginTransmission(kAddress);
    wire_->write(cmd);
    wire_->write(arg);
    wire_->endTransmission();
}
```
