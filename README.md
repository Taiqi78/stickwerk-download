# Stickwerk – Download

Stick-Software für den **Brother Skitch PP1**: Text eintippen, Schrift und Stichart wählen und per
Bluetooth an die Maschine senden. Jeder Auftrag landet als PES-Datei im Archiv und lässt sich
jederzeit nochmal sticken. Mit Gurt-Modus für lange Texte auf Gurtband.

Von Taiqi78 – [instagram.com/taiqi78](https://www.instagram.com/taiqi78/)

![Stickwerk: STICKWERK in Füllstich auf einem Gurt](anleitung/titel.jpg)

## Herunterladen

**[Neueste Version](https://github.com/Taiqi78/stickwerk-download/releases/latest)** (Windows 10 und 11, 64 Bit)

- `Stickwerk-Setup.exe`: Installer, empfohlen. Stickwerk aktualisiert sich danach selbst.
- `Stickwerk-win32-x64-….zip`: zum Entpacken ohne Installation, Updates von Hand.

## Anleitung

📘 **[Benutzeranleitung als PDF](anleitung/Stickwerk-Anleitung.pdf)** (19 Seiten, mit Bildern):
Installieren, PP1 koppeln, Text gestalten, die richtige Stichart, Gurte, Sticken an der Maschine,
Archiv und Hilfe bei Problemen.

## In fünf Schritten zum ersten Stick

1. **Installieren:** `Stickwerk-Setup.exe` starten. Meldet Windows „Der Computer wurde durch Windows
   geschützt“, auf **Weitere Informationen** und dann **Trotzdem ausführen** klicken (die Datei ist
   noch nicht signiert).
2. **Koppeln (einmalig):** Bluetooth am Handy aus oder die Brother-App schließen. In Windows
   *Einstellungen › Bluetooth und Geräte › Gerät hinzufügen › Bluetooth*, dann die Bluetooth-Taste
   am PP1 lange drücken, bis es piept, und *Brother PP1-…* wählen.
3. **Gestalten:** Text eintippen, Schrift, Höhe und Stichart wählen. Die Vorschau zeigt die echten
   Stiche, darüber stehen Stichzahl, Größe und Dauer.
4. **Senden:** In Stickwerk unter *Maschine* auf **Verbinden**, dann **An Maschine senden** und
   **Rahmen prüfen**.
5. **Sticken:** Auf **Sticken starten** klicken und am PP1 die Start/Pause-Taste drücken.
   Anhalten geht nur an der Maschine. Danach kannst du die Stichposition ändern, weitersticken
   oder abbrechen.

![Stickwerk: Text gestalten](anleitung/gestalten.jpg)

## Welche Stichart?

![Laufstich, Satin und Füllung](anleitung/sticharten.jpg)

| Stichart | Gut für |
| --- | --- |
| Laufstich | kleine Schrift unter 5 mm, feine Linien |
| Satin | schmale Striche, Schrift etwa 5 bis 15 mm |
| **Füllung** (Standard) | große, kräftige Buchstaben ab etwa 15 mm, Gurte |

Die Füllung nutzt seit Version 0.3.14 bewährte Werte aus Ink/Stitch-Dateien, die auf dem PP1
dicht und sauber gestickt haben: 45° schräge Reihen, 0,25 mm Abstand, Stiche bis 3 mm, Unterlage
quer dazu. Mit **Standard** neben dem Dichte-Regler kommst du jederzeit dahin zurück.

## Wichtig: Alpha-Version

- Frühe Testversion. Neue Muster und neue Versionen zuerst auf einem Stoffrest ausprobieren.
- Die Verbindung zum PP1 nutzt ein inoffizielles Protokoll (nicht von Brother). Keine Haftung für
  Schäden an Maschine oder Material.
- **Keine Firmware-Updates** am PP1 einspielen, auch nicht über Brothers App. Danach funktioniert
  die Verbindung möglicherweise nicht mehr.
- Fehler oder Idee? In Stickwerk unten in der Seitenleiste auf **Feedback senden** klicken, bei
  Problemen mit der Maschine mit Verbindungsprotokoll.

## Lizenzen

Stickwerk enthält Software aus [Respira](https://github.com/jhbruhn/respira) (Apache-2.0),
[ZigZag](https://github.com/simpsoka/zigzag) (Apache-2.0) und
[tsembroidery](https://github.com/GuillaumeMMM/tsembroidery) (MIT).
Einzelheiten in [NOTICE](NOTICE), Lizenztexte im Ordner [LICENSES](LICENSES).
Brother, Skitch, PE-Design und Artspira sind Marken ihrer Inhaber; Stickwerk ist kein Produkt von Brother.
