# MIB3-3D-Viewer
An editor and viewer for 3D MCF files from MIB3, MHI3, ICAS3, MPR3, and MBA3.

This program is not yet 100% complete.

**[Download the latest version](https://github.com/n3oka/MIB3-3D-Viewer/releases/latest)**

[English](#english) · [Deutsch](#deutsch)

![3D viewer](images/3d-viewer.png)

---

## English

### Features

**Open**
- MCF files, including directly from archives, update packages and folders
- Audi IAA files (view only)

**3D viewer**
- Complete vehicle with textures, glass, lighting, day and night
- Show and hide parts, play MCF animations, doors and indicators

**Unit view (new)**
- Fixed views like in the unit: vehicle status, tyres, oil level, service, charging, driving data, settings
- Simulate messages (engine, tyres, lights, battery, tank, ...) as info, warning or error
- Shows the position of every symbol, so you can see whether everything is in the right place

**Edit**
- Export and import textures as PNG, mask editor
- UV editor
- Mesh editor: export and import OBJ with textures, move, rotate, scale, mirror
- Export and replace wheels, all four at once

**Check and save**
- Checks whether the unit can load the file before saving
- Missing blocks can be added from an original file

### Screenshots

Unit view with all messages at once
![Unit view, all messages](images/unit-view-messages.png)

Unit view, tyre rear right
![Unit view, tyre](images/unit-view-tyre.png)

Mesh editor
![Mesh editor](images/mesh-editor.png)

UV editor
![UV editor](images/uv-editor.png)

### Usage
1. Download the ZIP and extract it completely
2. Start `VW3DViewer.exe`
3. Open an MCF file, or drag it into the window

Requires Windows 10/11 with .NET Framework 4.8. The program is in German.

For the unit view it is best to have the `car.res` in the folder of the scenes. Without it, the sequence is taken from the names in the file.

Always keep a backup of the original file. No vehicle files are included.

---

## Deutsch

Das Programm ist noch nicht zu 100 % fertig.

### Funktionsumfang

**Öffnen**
- MCF-Dateien, auch direkt aus Archiven, Update-Paketen und Ordnern
- Audi-IAA-Dateien (nur ansehen)

**3D-Viewer**
- Komplettes Fahrzeug mit Texturen, Glas, Beleuchtung, Tag und Nacht
- Bauteile ein- und ausblenden, MCF-Animationen abspielen, Türen und Blinker

**Unit-Ansicht (neu)**
- Feste Ansichten wie in der Unit: Fahrzeugstatus, Reifen, Ölstand, Service, Laden, Fahrdaten, Einstellungen
- Meldungen simulieren (Motor, Reifen, Beleuchtung, Batterie, Tank, ...) als Info, Warnung oder Fehler
- Zeigt die Position von jedem Symbol an, so sieht man ob alles richtig sitzt

**Bearbeiten**
- Texturen als PNG exportieren und importieren, Maskeneditor
- UV-Editor
- Mesh-Editor: OBJ mit Texturen exportieren und importieren, verschieben, drehen, skalieren, spiegeln
- Räder exportieren und austauschen, alle vier auf einmal

**Prüfen und Speichern**
- Prüft vor dem Speichern ob die Unit die Datei laden kann
- Fehlende Blöcke können aus einer Originaldatei ergänzt werden

### Benutzung
1. ZIP herunterladen und komplett entpacken
2. `VW3DViewer.exe` starten
3. MCF-Datei öffnen oder ins Fenster ziehen

Benötigt Windows 10/11 mit .NET Framework 4.8.

Für die Unit-Ansicht am besten die `car.res` im Ordner der Scenes liegen lassen. Ohne sie wird der Ablauf aus den Namen in der Datei genommen.

Immer eine Sicherung der Originaldatei behalten. Fahrzeugdateien sind nicht enthalten.

---

Copyright © 2026 n3oka
