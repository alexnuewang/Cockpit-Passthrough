# Cockpit Passthrough

**Deine echte Buttonbox im VR-Cockpit sehen, ohne die Brille abzunehmen.** Auch für Elgato Stream Deck.

Cockpit Passthrough blendet einen Ausschnitt deiner echten Umgebung in VR-Spiele ein: deine Buttonbox, ein Tastenfeld wie das Elgato Stream Deck oder alles andere, was fest an deinem Rig sitzt. Es erscheint auf Knopfdruck am Lenkrad, per Tastenkürzel oder wenn du mit der Hand darauf zeigst.

> **Alpha:** Das ist eine frühe Testversion. Sie funktioniert, kann aber Fehler enthalten und sich noch stark ändern. Rückmeldungen helfen sehr.

![Oberfläche](bilder/start.png)

> **English:** Cockpit Passthrough shows your real button box (or a key pad such as the Elgato Stream Deck) inside OpenXR VR games, toggled by a wheel button, a hotkey or your hand. This is an early alpha. The program and its guide are currently available in German only.

> **⚠️ Vorsicht bei Online-Rennen:** Das Programm klinkt sich als OpenXR-Zusatz in das Spiel ein. Anti-Cheat-Systeme können das als unerlaubten Eingriff werten. Das Spiel startet dann vielleicht nicht oder beendet sich, und im schlimmsten Fall wird dein Spielkonto gesperrt. Geprüft ist das bisher für kein Spiel. Frag im Zweifel beim Anbieter nach und klicke vorher im Reiter „Start“ bei „In VR-Spielen“ auf „Ausschalten“.

## Was es kann

- Ein oder mehrere Fenster, frei in Größe, Lage und Form
- Einblenden per Lenkradtaste, Tastenkürzel oder Handerkennung
- Bild aus dem Passthrough der Quest oder von einer USB-Webcam
- VR-Raum zum Ausrichten ohne Spiel
- Profile für Rennen, Fliegen und einzelne Spiele
- Assistent beim ersten Start und eine Anleitung passend zur Brille

![Form bearbeiten](bilder/form.png)

## Was du brauchst

| Brille | Bildquelle |
|---|---|
| Meta Quest | Virtual Desktop mit Passthrough (Chroma Key) |
| Pimax (SLAM oder Lighthouse) | USB-Webcam |
| Andere Brillen mit OpenXR | USB-Webcam |

Dazu Windows 10 oder 11 und ein Spiel, das OpenXR nutzt. Spiele mit OpenVR brauchen einen Umweg wie OpenComposite.

Am meisten erprobt ist es mit der Quest 3 und Virtual Desktop. Mit anderen Brillen kann noch etwas haken.

## Installieren

1. Unter [Releases](../../releases/latest) die Datei `Cockpit-Passthrough-vNN-Alpha.zip` herunterladen.
2. ZIP mit der rechten Maustaste anklicken, „Alle extrahieren“ wählen und den Ordner an einen festen Platz legen.
3. `CockpitPassthrough.exe` starten. Der Assistent führt dich durch die Einrichtung.

**Windows warnt beim ersten Start.** Das Programm hat kein gekauftes Zertifikat, deshalb kennt Windows den Herausgeber nicht. Lade es nur von dieser Seite herunter und lass deinen Virenscanner eingeschaltet. Die Prüfsumme (SHA-256) der ZIP-Datei steht bei jedem Release.

## Updates

Das Programm fragt bei GitHub nach neuen Versionen und spielt sie erst ein, wenn du auf „Aktualisieren“ klickst. Jede Update-Datei trägt eine digitale Unterschrift, die vorher geprüft wird. Die Suche lässt sich abschalten.

## Bitte beachten

- In VR siehst du deine echte Umgebung nur teilweise. Sorge für einen sicheren Platz.
- Die Nutzung erfolgt auf eigene Gefahr.

## Fehler oder Wünsche

Dafür gibt es zwei kurze Formulare: [**Fehler melden oder Wunsch schicken**](../../issues/new/choose). Du brauchst dazu ein kostenloses GitHub-Konto. Schau vorher kurz unter [Issues](../../issues), ob es deinen Punkt schon gibt. Alles, was du dort schreibst, ist öffentlich.

## Nutzung

Kostenlos für private Nutzung. © 2026 Alexander Nübel, alle Rechte vorbehalten. Der Quellcode ist nicht veröffentlicht. Es gelten die [Nutzungsbedingungen](NUTZUNG.txt).

Dieses Projekt steht in keiner Verbindung zu Elgato/Corsair, Meta, Virtual Desktop, Fanatec, Pimax oder den Spieleherstellern. Genannte Namen und Marken gehören ihren Inhabern.
