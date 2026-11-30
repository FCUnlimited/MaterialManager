# MaterialManager

Materials, manufacturers, suppliers and bills of materials in one place – for workshops, developers and
technical teams who want to manage their material in a structured way, without a server and without licence fees.

[Readme Deutsch](README.md) · [Download (Releases)](https://github.com/FCUnlimited/MaterialManager/releases/latest)

The app itself is in German.

![Material overview](images/material.png)

## Features

### Material
- Search by name, manufacturer, numbers, order numbers and tags; switch between **list**, **filtered**
  (group, category, manufacturer, tag, list) and **search**
- Overview first, **✎ Bearbeiten** (edit) for changes – parameters, suppliers with prices, tags, translations
- Pictures and data sheets from your own contacts folder; paste a picture with **Ctrl+V**
- Short ids that are easy to remember, like `B-12`

### Positions and bills of materials
- Assemblies as a **tree**: expand, zoom in, locate a material, move, cut and paste positions, extract them into
  an assembly of their own
- Every position has an id like `P-B17` to copy into the schematic
- **Projects** with an InstID per position and a **parameter column** (also the worst value of the whole assembly)
- **📌 Pin** an assembly: it stays while you keep searching in the list

![Positions with project, InstID and parameter column](images/positions.png)

- **Bill of materials**: resolved down to the bought parts, quantities multiplied, stock supplier preselected,
  total, tools with notes (e.g. the setting of a crimping tool), copy as a table for Excel
- **Basket** per user and database

![Bill of materials with tools](images/bom.png)

### Devices from the schematic
- Devices of a project as a tree of their designations (`=FB+S1-S1`), filter with `*` and `?`, "only open"
- Assign a device to the position picked in the position tree
- Paste the device list exported from the schematic

![Assigning devices](images/devices.png)

### Import
- Read a **supplier quote (PDF)**, the supplier is recognised (currently HiPlo and OJ)
- **Shop interface** (currently Mouser orders)
- **JSON from the clipboard** – e.g. from a Tampermonkey script on a shop's product page. "🤖 KI-Anweisung
  kopieren" copies a prompt for an AI chat that writes such a script.
- Matching with existing material (prices are taken over), missing material created with manufacturer and supplier
- **ReqView export** of a project's material list

![Import with matching](images/import.png)

### Lists
- Collect material in lists; new material of a device can go into a list automatically

## Sync without a server

Every device writes its own file into a sync folder – Syncthing, OneDrive, Dropbox, Nextcloud or a network drive.
The devices read each other's files and merge the data entry by entry: two devices changing different positions
or parameters do not get in each other's way. Only when the same entry was changed differently on two devices
does the app ask under "Konflikte".

Working offline always works, and so do several databases (e.g. work and private) in folders of their own.

## Phone

The app also runs on Android: one page per column, swipe to switch.

<p>
  <img src="images/phone-1.png" alt="Material list on the phone" width="260">
  <img src="images/phone-2.png" alt="Material on the phone" width="260">
</p>

## Installation

- **Windows**: download `MaterialManager_<version>_x64-setup.exe` from the
  [releases](https://github.com/FCUnlimited/MaterialManager/releases/latest) and run it. The app checks for updates itself.
- **Android**: APK on request.

On the first start, enter the sync folder and your name (for the basket) under **Einstellungen**, optionally the
contacts folder for pictures and data sheets.

**Coming from version 0.x**: version 2 is a new development (Tauri instead of Avalonia). Existing databases are
migrated once; the old version stays available in the releases.

## Thanks to

- [Tauri](https://tauri.app/) and [React](https://react.dev/)
- [pdf.js](https://mozilla.github.io/pdf.js/)
- [Material Design Icons](https://pictogrammers.com/library/mdi/)
- Version 0.x: [AvaloniaUI](https://avaloniaui.net/), [ReactiveUI](https://www.reactiveui.net/),
  [LiteDB](https://www.litedb.org/), [Velopack](https://velopack.io/)
