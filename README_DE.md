# 🎬 DiDiGo StreamRecorder — Moderner automatisierter Live-Stream-Downloader & Rekorder

<p align="center">
  <img src="icons/icon128.png" width="100" height="100" alt="DiDiGo StreamRecorder Logo" />
</p>

<p align="center">
  <b>Browser-Erweiterung fur moderne HLS-, LL-HLS (#EXT-X-PART)- und fMP4-Live-Streams</b><br>
  Unterstutzt auf Chromium-Browsern (Brave, Google Chrome, Microsoft Edge); Firefox experimentell
</p>

<p align="center">
  <a href="README_CH.md">繁體中文</a> | 
  <a href="README_EN.md">English</a> | 
  <a href="README_JA.md">日本語</a> | 
  <a href="README_DE.md"><b>Deutsch</b></a> | 
  <a href="README_RU.md">???????</a> | 
  <a href="README_ES.md">Espanol</a> | 
  <a href="README_FR.md">Francais</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.4.9.1-brightgreen.svg" alt="Version 1.4.9.1" />
  <img src="https://img.shields.io/badge/Manifest-V3-blue.svg" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/Languages-7%20Languages-yellow.svg" alt="7 Languages" />
  <img src="https://img.shields.io/badge/Chromium-Supported-brightgreen.svg" alt="Chromium Supported" />
  <img src="https://img.shields.io/badge/Firefox-Experimental-orange.svg" alt="Firefox Experimental" />
  <img src="https://img.shields.io/badge/License-MIT-purple.svg" alt="License MIT" />
</p>

---

## ✨ Neuigkeiten in v1.4.9

- 🚦 **Download-Kapazitätssteuerung & Auto-Bremse**: Konfigurierbare maximale parallele Downloads und Bandbreitenlimit (Mbps) mit 5-Sekunden-Live-Telemetrie; pausiert neue Downloads automatisch bei hoher Segment-Fehlerrate.
- ⭐ **Prioritätswarteschlange & Schnellsortierung**: Hoch / Normal / Niedrig-Priorität pro Regel mit `⤒` / `▲` / `▼` / `⤓`-Sortierung, automatischem Nachrücken aus der Warteschlange und optionaler Prioritätsverdrängung (mit sicherer Speicherung).
- 🎬 **Auto-Fallback bei leerer Video-Playlist**: Wechselt bei CMAF-Dual-Track-Streams automatisch auf eine Ausweichqualität, um reine Audio-Aufnahmen zu verhindern.
- 🛡️ **Gehärteter 403- / Werbe-Abbruch & Auto-Entsperrung**: Verhindert Endlosschleifen und gibt Regel-Sperren bei fehlgeschlagener Initialanalyse automatisch frei.

---


## ?? Einfuhrung & Editionen (Introduction & Editions)

**DiDiGo StreamRecorder** ist eine universelle Browser-Erweiterung (Manifest V3) und lokale Aufnahme-Suite fur moderne HLS-, LL-HLS (`#EXT-X-PART`)- und fMP4-Live-Streams.

| Edition / Modul | Kernfunktionen |
| :--- | :--- |
| **1. ?? Standard-Browser-Erweiterung** | M3U8/LL-HLS-Erkennung, `CaptureStream`/`MSE`-Aufnahme, automatische MB/GB-Dateiaufteilung, Zeitlimit-Schutz und 5-Minuten-Prufintervall direkt im Browser. |
| **2. ?? Externes Add-on-Regelpaket (`.json`)** | Dynamischer Import von CDN-Domain-Whitelists und plattformspezifischen DOM-Selektoren per `.json`-Datei ohne Neuinstallation der Erweiterung. |
| **3. ?? Desktop Pro Engine (`DiDiGoHub.exe`)** | Windows-GUI-Starter mit System-Tray, automatischer Einrichtung von portablem FFmpeg (`app/bin/ffmpeg.exe`), paralleler Hintergrundaufnahme und `DiDiGoMuxer.exe` Audio/Video-Muxer. |

---

## ? Hauptfunktionen (Key Features)

### 1. ? Unterstutzung fur LL-HLS (`#EXT-X-PART`)
- **Prazises Fragment-Parsing**: Extrahiert Teilsegmente zuverlassig aus `#EXT-X-PART`-Tags.
- **Sauberes dynamisches Polling**: Entfernt veraltete `HLS_msn`- und `HLS_part`-Parameter zur Vermeidung von Timeouts.
- **Automatisches Uberspringen von Werbe-Streams**: Wartet vor dem Haupt-Stream automatisch auf das Ende von Einblendungen (`#EXT-X-MOUFLON-ADVERT`).

### 2. ?? Dynamische Qualitatsanpassung & Automatische Ableitung
- **Dynamische Playlist-Erkennung**: Zeigt die in der Master-Playlist verfugbaren Auflosungen an oder leitet Standardvarianten (`1080p`, `720p`, `480p`, `360p`) ab, falls nur ein einzelner Unter-Stream vorliegt.
- **Schnellwahl-Buttons**: Wechsel zwischen den verfugbaren Qualitatsstufen per Klick.

### 3. ?? Mehrfachziel-Verfolgung & 5-Minuten-Prufintervall
- **Individuelle Regeln**: Unterstutzung von Wildcards (z.B. `domain.com/user*`).
- **Energiesparende 5-Minuten-Prufung**: Verhindert unnotige Dauerabfragen und schont CPU und Netzwerk.
- **Einzelfenster-Sperre**: Begrenzt die Ausfuhrung auf ein Download-Fenster pro Zielseite.

### 4. ?? Intelligente Bildschirmuberwachung (Start bei Live, Stopp bei Pause)
- **Auto-Watch-Modus**: Startet die Aufzeichnung, sobald der Stream lauft; speichert und stoppt nach mehrfacher Bestatigung eines Offline-Status oder langeren Stream-Stillstands.
- **Private-Show-Erkennung**: Beendet die Aufnahme nach mehrfacher Bestatigung von VIP-, Gruppen- oder Ticket-Shows.

### 5. ?? Automatische Dateiaufteilung (Auto-Split by Size)
- **Einstellbare Grenzen**: Dateiaufteilung nach `MB` oder `GB` (z.B. 200 MB, 500 MB, 1 GB; `0` fur eine Gesamtdatei).
- **Standalone-Kompatibilitat**: Fugt `#EXT-X-MAP` (`init.mp4`) jedem fMP4-Dateiteil voran, um die Wiedergabe in gangigen Mediaplayern zu unterstutzen.

### 6. ?? Lautlose automatische Speicherung (Silent Download)
- **Keine storenden Popups**: Nutzt die Chrome Downloads API (`saveAs: false`) ohne Bestatigungsdialoge.
- **Strukturierte Benennung**: Speichert ubersichtlich als `[Name]_partX_YYYYMMDD_HHmmss.mp4`.

---

## ?? Installation

Entwickelt fur Chromium-basierte Browser (Brave, Google Chrome, Microsoft Edge). Die Unterstutzung fur Mozilla Firefox ist derzeit **experimentell / nicht vollstandig verifiziert** (Testprotokolle siehe [`TEST_RECORDS.md`](TEST_RECORDS.md)).

### ?? Chromium (Brave / Chrome / Edge)
1. Repository klonen oder als ZIP herunterladen:
   ```bash
   git clone https://github.com/your-username/DiDiGo.git
   ```
2. Erweiterungsverwaltung aufrufen:
   - **Brave**: `brave://extensions/`
   - **Chrome**: `chrome://extensions/`
   - **Edge**: `edge://extensions/`
3. Oben rechts den **Entwicklermodus** aktivieren.
4. Auf **Entpackte Erweiterung laden** klicken und den Ordner `DiDiGo` auswahlen.

### ?? Mozilla Firefox (Experimentell / Nicht verifiziert)
1. In Firefox `about:debugging#/runtime/this-firefox` aufrufen.
2. Auf **Temporares Add-on laden...** klicken.
3. Die Datei `manifest.json` im `DiDiGo`-Ordner auswahlen.
*Hinweis: Aufgrund von Unterschieden bei Manifest V3 Service Workern und `declarativeNetRequest` ist die Firefox-Unterstutzung experimentell.*

### 7. ??? Lokale FFmpeg-Steuerzentrale (`DiDiGoHub.exe`) & Add-on-Regelpakete
- **Ein-Klick-Starter (`DiDiGoHub.exe`)**: Lokaler Server auf `127.0.0.1:3000` mit System-Tray-Unterstutzung und automatischer Einrichtung von portablem FFmpeg (`app/bin/ffmpeg.exe`) sowie `DiDiGoMuxer.exe` zum Zusammenfuhren von Video und Audio.
- **Dynamische Add-on-Regelpakete (`.json`)**: Importieren Sie externe Regelpakete (z.B. `addons/live-sites-addon-pack.json`) im Tab „Bibliothek“, um CDN-Whitelists und DOM-Selektoren ohne Neuinstallation der Erweiterung zu aktualisieren.

---

## ?? Unterstutzung & Spenden (Donate)

Wenn Ihnen **DiDiGo StreamRecorder** gefallt, unterstutzen Sie gerne die Weiterentwicklung (Details siehe [`SPONSOR_AND_MONETIZATION_GUIDE.md`](SPONSOR_AND_MONETIZATION_GUIDE.md)):

- ? **Ko-fi / Desktop Pro Portable**: [https://ko-fi.com/didigo](https://ko-fi.com/didigo)
- 🛡️ **Empfohlenes VPN für Geo-Entsperrung & stabiles Streaming (Surfshark VPN, Affiliate-Link)**: [Zum Angebot](https://get.surfshark.net/SH5od)

---

## ?? Haftungsausschluss (Disclaimer)

- Dieses Tool dient ausschlieslich der personlichen technischen Analyse, Netzwerkprufung und rechtmasigen privaten Sicherung.
- Die Benutzer sind fur die Einhaltung der geltenden Urheberrechtsgesetze und Nutzungsbedingungen selbst verantwortlich.

---

## ?? Lizenz (License)

Veroffentlicht unter der [MIT-Lizenz](LICENSE).
