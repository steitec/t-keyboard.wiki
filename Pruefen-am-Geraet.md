`tools/s3-tester/` im Repository ist ein kleines Programm für den **ESP32-S3 des T-Deck**. Es
spricht die Tastatur über I2C an und gibt die Ergebnisse über die USB-Konsole aus (115200 Baud).

## Bauen und installieren

```
cd tools/s3-tester && pio run      # .pio/build/s3-tester/firmware.bin
```

Installation wie andere Apps, z. B. in [T-Boot](https://github.com/steitec/t-boot) über
**SD** → Datei → Slot, oder per USB in Slot 1:

```
esptool.py --chip esp32s3 write_flash 0x1A0000 .pio/build/s3-tester/firmware.bin
```

## Ablauf

Nach dem Start 3 Sekunden warten (Zeit, die Konsole zu öffnen), dann:

1. **Automatische Prüfungen** bei 100 kHz und 400 kHz, jeweils `PASS` oder `FAIL`:
   - `0x04` + Lesen → `00` (so erkennt Meshtastic die Tastatur)
   - `0x08` → `C3 01` (Versionsabfrage)
   - Raw-Modus liefert 5 Bytes
   - zwei Prüfungen mit *Repeated Start*: Sie zeigen, ob der I2C-Slave Befehle ohne STOP rechtzeitig
     verarbeitet. Ein `FAIL` hier ist eine bekannte Grenze des Arduino-Cores; Apps senden STOP
     (siehe [[Protokoll]]).
2. **Beleuchtung** zum Anschauen: an – Schlaf (aus) – Helligkeit ändern im Schlaf (bleibt aus) –
   Aufwachen (an).
3. **20 s Ereignismodus:** Tasten drücken, halten, loslassen. Ausgabe `P<Nr>` / `R<Nr>`
   (Tastennummern siehe [[Protokoll]]).
4. **20 s Standardmodus:** tippen, die Zeichen erscheinen in der Konsole.

Am Ende steht die Anzahl fehlgeschlagener automatischer Prüfungen.
