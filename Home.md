# T-Keyboard

T-Keyboard ist eine **Ersatz-Firmware für den Tastatur-Controller (ESP32-C3) des LilyGO T-Deck**.
Für Meshtastic und alle anderen Programme verhält sie sich wie die Original-Firmware von LilyGO.
Eigene Apps bekommen zusätzliche Befehle:

- **Schlafen / Aufwachen** der Tastaturbeleuchtung (`0x05` / `0x06`): Die App schaltet das Licht
  zusammen mit dem Bildschirm aus und wieder ein, die Tastatur merkt sich die Helligkeit.
- **Ereignismodus** (`0x07`): Drücken und Loslassen jeder Taste, auch mehrere gleichzeitig –
  z. B. für Spiele im C64-Emulator [t-64](https://github.com/steitec/t-64).
- **Versionsabfrage** (`0x08`): Apps erkennen die neue Firmware und bleiben sonst beim alten Verhalten.
- **Entprellung und Warteschlange:** Beim schnellen Tippen geht kein Zeichen mehr verloren.

> **Status:** Die Firmware ist auf dem PC vollständig getestet, aber noch nicht auf dem Gerät.
> Vor dem Flashen unbedingt die Original-Firmware sichern (siehe [[Installation]]).

## Seiten

- [[Installation]] – Verkabelung, Original sichern, Flashen, zurück zum Original
- [[Protokoll]] – alle I2C-Befehle, Ereignisse, Tastennummern, Beispielcode für Apps
- [[Prüfen am Gerät|Pruefen-am-Geraet]] – das S3-Testprogramm
- [[Entwicklung]] – Aufbau, Tests, Bauen
- [[Changelog]]
