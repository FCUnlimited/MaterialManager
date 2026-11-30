# MaterialManager

Materialien, Hersteller, Lieferanten und Stücklisten an einem Ort – für Werkstätten, Entwickler und
technische Teams, die ihr Material strukturiert verwalten wollen, ohne Server und ohne Lizenzkosten.

[Readme English](readmeEN.md) · [Download (Releases)](https://github.com/FCUnlimited/MaterialManager/releases/latest)

![Material mit Übersicht](images/material.png)

## Funktionen

### Material
- Suchen über Name, Hersteller, Nummern, Bestellnummern und Tags; umschalten zwischen **Liste**, **Gefiltert**
  (Gruppe, Kategorie, Hersteller, Tag, Liste) und **Suche**
- Übersicht zuerst, **✎ Bearbeiten** für Änderungen – Parameter, Lieferanten mit Preisen, Tags, Übersetzungen
- Bilder und Datenblätter aus dem eigenen Kontakte-Ordner, Bild per **Strg+V** aus der Zwischenablage speichern
- Kurze, merkbare IDs wie `B-12`

### Positionen und Stücklisten
- Baugruppen als **Baum**: aufklappen, hineinzoomen, Material im Baum suchen, Positionen verschieben,
  ausschneiden und einfügen, in eine eigene Baugruppe auslagern
- Jede Position hat eine eigene ID wie `P-B17` zum Kopieren in den Schaltplan
- **Projekte** mit InstID je Position und **Parameter-Spalte** (auch schlechtester Wert der ganzen Baugruppe)
- **📌 Anpinnen**: Die Baugruppe bleibt stehen, während links weiter gesucht wird

![Positionen mit Projekt, InstID und Parameter-Spalte](images/positions.png)

- **Stückliste (BOM)**: aufgelöst bis zum Kaufteil, Mengen hochgerechnet, Lager-Lieferant vorgewählt, Summe,
  Werkzeuge mit Hinweisen (z. B. Einstellung der Crimpzange), als Tabelle für Excel kopieren
- **Warenkorb** pro Benutzer und Datenbank

![Stückliste mit Werkzeugen](images/bom.png)

### Geräte aus dem Schaltplan
- Geräte eines Projekts als Baum nach Kennzeichnung (`=FB+S1-S1`), Filter mit `*` und `?`, „nur offene“
- Gerät der im Positionen-Baum gewählten Position zuordnen
- Geräteliste aus dem Schaltplan-Export einfügen

![Geräte zuordnen](images/devices.png)

### Import
- **Angebots-PDF** einlesen, der Lieferant wird erkannt (derzeit HiPlo und OJ)
- **Shop-Schnittstelle** (derzeit Mouser-Bestellungen)
- **JSON aus der Zwischenablage** – z. B. von einem Tampermonkey-Skript auf der Artikelseite eines Shops. Die
  Anweisung für ein KI-Chatprogramm, das so ein Skript schreibt, kopiert „🤖 KI-Anweisung kopieren“.
- Abgleich mit vorhandenem Material (Preise werden übernommen), Fehlendes samt Hersteller und Lieferant anlegen
- **ReqView-Export** der Materialliste eines Projekts

![Import mit Abgleich](images/import.png)

### Listen
- Material in Listen sammeln, neue Materialien eines Geräts automatisch in eine Liste aufnehmen

## Synchronisierung ohne Server

Jedes Gerät schreibt seine eigene Datei in einen Sync-Ordner – Syncthing, OneDrive, Dropbox, Nextcloud oder
ein Netzlaufwerk. Die Geräte lesen die Dateien der anderen und führen die Daten zusammen, Eintrag für Eintrag:
Zwei Geräte, die verschiedene Positionen oder Parameter ändern, kommen sich nicht in die Quere. Nur wenn
dieselbe Stelle auf zwei Geräten verschieden geändert wurde, fragt die App unter „Konflikte“ nach.

Offline arbeiten geht immer, mehrere Datenbanken (z. B. Arbeit und privat) in eigenen Ordnern ebenso.

## Handy

Die App läuft auch auf Android: eine Seite pro Spalte, wischen zum Wechseln.

<p>
  <img src="images/phone-1.png" alt="Material-Liste auf dem Handy" width="260">
  <img src="images/phone-2.png" alt="Material auf dem Handy" width="260">
</p>

## Installation

- **Windows**: In den [Releases](https://github.com/FCUnlimited/MaterialManager/releases/latest) die
  `MaterialManager_<version>_x64-setup.exe` herunterladen und starten. Die App sucht selbst nach Updates.
- **Android**: APK auf Anfrage.

Beim ersten Start unter **Einstellungen** den Sync-Ordner und deinen Namen (für den Warenkorb) eintragen,
optional den Kontakte-Ordner für Bilder und Datenblätter.

**Von Version 0.x umsteigen**: Version 2 ist eine Neuentwicklung (Tauri statt Avalonia). Bestehende Datenbanken
werden einmalig übernommen; die alte Version bleibt in den Releases verfügbar.

## Danke an

- [Tauri](https://tauri.app/) und [React](https://react.dev/)
- [pdf.js](https://mozilla.github.io/pdf.js/)
- [Material Design Icons](https://pictogrammers.com/library/mdi/)
- Version 0.x: [AvaloniaUI](https://avaloniaui.net/), [ReactiveUI](https://www.reactiveui.net/),
  [LiteDB](https://www.litedb.org/), [Velopack](https://velopack.io/)
