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
- Firmware packages from LG and Technisat/Preh (MOI3, CNS3, MEI3) are searched for 3D files
- Audi IAA files (view only)

**3D viewer**
- Complete vehicle with textures, glass, lighting, day and night
- Show and hide parts, play MCF animations, doors and indicators

**Repaint the body (new)**
- Choose a colour and see it on the vehicle right away
- Only the paint is changed: windows, lights, grille, trim and emblems stay as they are
- The paint mask can be exported as a picture, touched up and imported again (white = paint)

**Ride height (new)**
- Lower or raise the vehicle by up to 100 mm, front and rear also separately, visible on the vehicle right away
- Brakes, shadow, reflection and the vehicle pictures of the unit follow
- Back to factory height at any time, also later in the saved file

**Parts and wheels (new)**
- Export wheels, seats and other parts as a package with textures and position, and place them in another vehicle
- Position and size are adjusted automatically, also between different models
- Wheel database: collect, import and export wheel sets and try them on the vehicle (no wheel sets included)
- The vehicle status pictures of the unit (warnings, tyres, oil, service) show the new wheels as well

**Unit view**
- Fixed views like in the unit: vehicle status, tyres, oil level, service, charging, driving data, settings
- Simulate messages (engine, tyres, lights, battery, tank, ...) as info, warning or error
- Shows the position of every symbol, so you can see whether everything is in the right place

**Edit**
- Export and import textures as PNG, mask editor
- UV editor
- Mesh editor: export and import OBJ with textures, move, rotate, scale, mirror

**Check and save**
- Checks whether the unit can load the file before saving
- Missing blocks can be added from an original file

### Screenshots

Repaint the body
![Repaint the body](images/repaint.png)

Ride height, here 40 mm lower
![Ride height](images/ride-height.png)

Wheel database (no wheel sets included)
![Wheel database](images/wheels.png)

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
- Firmware-Pakete von LG und Technisat/Preh (MOI3, CNS3, MEI3) werden nach 3D-Dateien durchsucht
- Audi-IAA-Dateien (nur ansehen)

**3D-Viewer**
- Komplettes Fahrzeug mit Texturen, Glas, Beleuchtung, Tag und Nacht
- Bauteile ein- und ausblenden, MCF-Animationen abspielen, Türen und Blinker

**Karosserie umfärben (neu)**
- Farbe wählen und direkt am Fahrzeug ansehen
- Gefärbt wird nur der Lack: Scheiben, Leuchten, Kühlergrill, Zierleisten und Embleme bleiben wie sie sind
- Die Lackmaske lässt sich als Bild exportieren, nacharbeiten und wieder importieren (Weiß = Lack)

**Fahrzeughöhe (neu)**
- Bis zu 100 mm tiefer oder höher, vorne und hinten auch verschieden, sofort am Fahrzeug zu sehen
- Bremsen, Schatten, Spiegelbild und die Fahrzeugbilder der Unit passen sich an
- Zurück auf Werkshöhe jederzeit, auch später in der gespeicherten Datei

**Teile und Räder (neu)**
- Räder, Sitze und andere Bauteile als Paket mit Texturen und Position exportieren und in ein anderes Fahrzeug einsetzen
- Position und Größe werden automatisch angepasst, auch zwischen verschiedenen Modellen
- Rad-Datenbank: Radsätze sammeln, importieren, exportieren und am Fahrzeug ausprobieren (Radsätze sind nicht enthalten)
- Auch der Fahrzeugstatus der Unit (Meldungen, Reifen, Öl, Service) zeigt danach die neuen Räder

**Unit-Ansicht**
- Feste Ansichten wie in der Unit: Fahrzeugstatus, Reifen, Ölstand, Service, Laden, Fahrdaten, Einstellungen
- Meldungen simulieren (Motor, Reifen, Beleuchtung, Batterie, Tank, ...) als Info, Warnung oder Fehler
- Zeigt die Position von jedem Symbol an, so sieht man ob alles richtig sitzt

**Bearbeiten**
- Texturen als PNG exportieren und importieren, Maskeneditor
- UV-Editor
- Mesh-Editor: OBJ mit Texturen exportieren und importieren, verschieben, drehen, skalieren, spiegeln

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
