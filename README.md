<div align="center">

<img src="branding/sylvron-logo.png" width="96" alt="Sylvron"/>

# MileBack

**Fahrtkosten berechnen und dokumentieren — lokal, kostenlos, ohne Tracker.**

[![Latest Release](https://img.shields.io/github/v/release/BadFameZz/mileback-releases?style=for-the-badge&color=E55A1F&labelColor=1a1a1a)](https://github.com/BadFameZz/mileback-releases/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-E55A1F?style=for-the-badge&labelColor=1a1a1a)](https://github.com/BadFameZz/mileback-releases/blob/main/LICENSE)
[![Platform](https://img.shields.io/badge/platform-Android-E55A1F?style=for-the-badge&labelColor=1a1a1a)](https://github.com/BadFameZz/mileback-releases/releases/latest)

</div>

---

## Was ist MileBack

MileBack ist eine Android-App für die Kilometerpauschale. Sie berechnet Fahrtkosten, führt ein lokales Fahrtenbuch und exportiert alles als PDF — komplett offline, ohne Konto, ohne Cloud, ohne Werbung.

- **100 % lokal** — alle Daten liegen in einer SQLite-DB auf deinem Gerät
- **Kostenlos & werbefrei** — kein IAP, keine Tracker, keine Netzwerk-Calls außer dem Update-Check
- **PDF-Export** — Fahrtenbuch druckfertig, Spalten frei wählbar
- **Mehrere Fahrzeuge** — PKW, Motorrad, E-Bike, Firmenwagen, alles getrennt auswertbar
- **Selbst-Update** — die App prüft auf neue Releases und verlinkt den Download

---

## Screenshots

<div align="center">

<img src="screenshots/01-calculator.png" width="260" alt="Rechner"/>
<img src="screenshots/02-trips.png" width="260" alt="Fahrtenbuch"/>
<img src="screenshots/04-vehicles.png" width="260" alt="Fahrzeuge"/>

<img src="screenshots/05-export.png" width="260" alt="PDF-Export"/>
<img src="screenshots/03-trip-detail.png" width="260" alt="Fahrt-Detail"/>
<img src="screenshots/06-about.png" width="260" alt="Über MileBack"/>

</div>

---

## Installation

1. Lade die neueste APK von der [Releases-Seite](https://github.com/BadFameZz/mileback-releases/releases/latest)
2. Wähle die passende Variante:
   - **`mileback-vX.Y.Z-arm64-v8a.apk`** — moderne Android-Geräte (empfohlen)
   - **`mileback-vX.Y.Z-armeabi-v7a.apk`** — ältere 32-Bit-Geräte
   - **`mileback-vX.Y.Z-universal.apk`** — läuft überall, etwas größer
3. Übertrage die APK aufs Gerät und öffne sie
4. Falls Android warnt: **Einstellungen → Sicherheit → Installation aus unbekannten Quellen erlauben**

Die App ist mit einem persönlichen Keystore signiert. Beim ersten Update aus späteren Releases bleibt die Signatur gleich, sodass deine Daten erhalten bleiben.

---

## Features im Detail

### Schnellrechner
Kilometer eingeben → Pauschale wählen → Betrag. Unterstützt Pauschalen für **Deutschland**, **Österreich** und die **Schweiz**. Für DE automatische Splittung nach 20 km (0,30 € / 0,38 €).

### Fahrtenbuch
Fahrten anlegen mit Datum, Zweck, Start-/Zieladresse, Fahrzeug, Kilometerstand. Fahrten werden **nach Fahrzeug gruppiert** angezeigt — Summen pro Fahrzeug auf einen Blick. Filter nach Monat und Jahr.

### Fahrzeugverwaltung
Mehrere Fahrzeuge mit Typ (PKW, Motorrad, E-Bike, …), Kennzeichen und aktuellem Kilometerstand. Aktives Fahrzeug wird in neuen Fahrten vorbelegt.

### PDF-Export
Wähle **Zeitraum** (Monat, Jahr, alles), **Fahrzeug** und **Spalten**. Das PDF enthält Roboto-Schrift mit korrektem Euro-Glyph und wird direkt über das Share-Sheet verteilt.

### Selbst-Update
Beim Start prüft die App die aktuelle Release-Version gegen dieses Repo. Bei neuer Version öffnet sich ein Dialog mit Release-Notes und einem Link zur APK.

---

## Datenschutz

MileBack sendet **keine** Daten an Server. Die einzige Netzwerk-Anfrage ist ein `GET` auf `api.github.com/repos/BadFameZz/mileback-releases/releases/latest` beim App-Start für den Update-Check. Es werden keine Nutzungsdaten, Standorte, Identifier oder Analytics erfasst.

Alle Fahrten, Fahrzeuge und Einstellungen liegen ausschließlich in der lokalen `mileback.db` im App-Privatverzeichnis.

---

## Daten sichern beim Update

Die App speichert ihre DB im privaten App-Verzeichnis. Solange du die App über die neue APK **drüber-installierst** (nicht deinstallierst), bleiben alle Fahrten und Fahrzeuge erhalten.

**Vor großen Updates empfohlen:** Im Export-Screen ein PDF aller Fahrten erzeugen.

---

## Tech

- **Flutter** (Android) · **Dart 3**
- **sqflite** lokale DB · **Riverpod** State · **GoRouter** Navigation
- **pdf** für Export · **share_plus** fürs Share-Sheet
- Signierte Release-Builds via GitHub Actions

---

## Lizenz

MIT · © 2026 BadFameZz / Sylvron

---

<div align="center">

**Ein Produkt von**

<img src="branding/sylvron-logo.png" width="64" alt="Sylvron"/>

**Sylvron**

</div>
