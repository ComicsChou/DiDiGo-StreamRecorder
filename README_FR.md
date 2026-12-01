# 🎬 DiDiGo StreamRecorder — Centre de Telechargement et d'Enregistrement Automatise de Flux en Direct

<p align="center">
  <img src="icons/icon128.png" width="100" height="100" alt="DiDiGo StreamRecorder Logo" />
</p>

<p align="center">
  <b>Extension de navigateur concue pour les flux dynamiques HLS / LL-HLS / fMP4</b><br>
  Compatible avec les navigateurs Chromium (Brave, Chrome, Edge) ; la prise en charge de Firefox est experimentale / non verifiee
</p>

<p align="center">
  <a href="README_CH.md">繁體中文</a> | 
  <a href="README_EN.md">English</a> | 
  <a href="README_JA.md">日本語</a> | 
  <a href="README_DE.md">Deutsch</a> | 
  <a href="README_RU.md">???????</a> | 
  <a href="README_ES.md">Espanol</a> | 
  <a href="README_FR.md"><b>Francais</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.4.9.1-brightgreen.svg" alt="Version 1.4.9.1" />
  <img src="https://img.shields.io/badge/Manifest-V3-blue.svg" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/Langues-7%20Langues-yellow.svg" alt="Langues" />
  <img src="https://img.shields.io/badge/Chromium-Supported-brightgreen.svg" alt="Chromium Supported" />
  <img src="https://img.shields.io/badge/Firefox-Experimental-orange.svg" alt="Firefox Experimental" />
  <img src="https://img.shields.io/badge/Licence-MIT-purple.svg" alt="Licence MIT" />
</p>

---

## ✨ Nouveautés de la version v1.4.9

- 🚦 **Contrôle de capacité et frein automatique** : Limite configurable de téléchargements simultanés et de bande passante (Mbps) avec télémétrie toutes les 5 s ; met en pause les nouveaux téléchargements en cas de forte hausse des erreurs.
- ⭐ **File de priorité et tri rapide** : Priorité Haute / Normale / Basse par règle avec boutons `⤒` / `▲` / `▼` / `⤓`, reprise automatique en file d’attente et préemption haute priorité optionnelle avec sauvegarde sécurisée.
- 🎬 **Basculement automatique sur playlist vidéo vide** : Passe automatiquement à une qualité de secours sur les flux CMAF double piste afin d’éviter les enregistrements audio seuls.
- 🛡️ **Arrêt sécurisé des boucles 403 / publicité et déverrouillage auto** : Plafond strict de tentatives et libération automatique des verrous en cas d’échec initial.

---


## ?? Presentation et Editions Modulaires

**DiDiGo StreamRecorder** est une extension universelle de navigateur (Manifest V3) et une suite d'enregistrement locale pour les flux en direct HLS / LL-HLS (`#EXT-X-PART`) / fMP4. Pour consulter les journaux de tests tracables, voir [`TEST_RECORDS.md`](TEST_RECORDS.md).

- **1. ?? Extension Standard de Navigateur** : Detection M3U8/LL-HLS, capture `CaptureStream`/`MSE`, decoupage automatique en Mo/Go, limite de duree et verification toutes les 5 minutes directement dans le navigateur.
- **2. ?? Pack de Regles Externe (Add-on Pack `.json`)** : Importez des fichiers `.json` depuis l'onglet Bibliotheque pour mettre a jour dynamiquement les listes blanches CDN et les selecteurs DOM sans reinstaller l'extension.
- **3. ?? Moteur Desktop Pro (`DiDiGoHub.exe`)** : Lanceur GUI Windows avec icone dans la barre d'etat, configuration automatique de FFmpeg portable (`app/bin/ffmpeg.exe`), enregistrement multitache en arriere-plan et utilitaire `DiDiGoMuxer.exe`.

---

## ? Fonctionnalites Principales

### 1. ? Compatibilite LL-HLS (`#EXT-X-PART`)
- **Analyse des micro-segments** : Extrait les segments des flux a faible latence (`lowLatency`), y compris ceux references dans `#EXT-X-PART`.
- **Interrogation dynamique nettoyee** : Suppression automatique des parametres d'interrogation obsoletes `HLS_msn` et `HLS_part`.
- **Filtrage des annonces pre-roll** : Detecte et attend la fin des balises d'annonces d'introduction (`#EXT-X-MOUFLON-ADVERT`).

### 2. ?? Adaptation Dynamique de la Qualite et des Resolutions
- **Selection dynamique** : Affiche les resolutions disponibles dans la Master Playlist ou deduit les variantes standard (`1080p`, `720p`, `480p`, `360p`) lorsqu'un seul sous-flux est expose.
- **Acces rapide** : Boutons de selection rapide selon les resolutions detectees.

### 3. ?? Bibliotheque et Historique d'Enregistrement (Library & History)
- **Onglet Bibliotheque** : Consultez l'historique des fichiers enregistres, la date, la taille et les parties scindees depuis la fenetre de l'extension.
- **Localisation rapide** : Ouvrez le dossier de telechargements du systeme.

### 4. ?? Limite Maximale de Duree (Protection de l'Espace Disque)
- **Protection du stockage** : Definissez une limite de temps (30 min, 60 min, 120 min, 240 min ou sans limite).
- **Finalisation automatique** : Sauvegarde et arrete l'enregistrement lorsque la duree configuree est atteinte.

### 5. ?? Detection de l'Etat du Flux (Experimental selon le site)
- **Detection avec anti-rebond** : Identifie les indicateurs `Private Show`, `Ticket Show` ou hors-ligne apres plusieurs confirmations consecutives pour arreter l'enregistrement. *(Note : Les selecteurs DOM dependent de la structure de chaque site et necessitent une verification en conditions reelles ; voir [`TEST_RECORDS.md`](TEST_RECORDS.md)).*

### 6. ?? Surveillance Multi-Cibles et Inspection Toutes les 5 Minutes
- **Gestion independante** : Ajoutez des cibles avec prise en charge des caracteres generiques (ex. `domain.com/username*`).
- **Inspection economique** : Verifie l'etat toutes les 5 minutes pour limiter l'utilisation du processeur et du reseau.
- **Anti-duplication** : Un seul atelier de telechargement actif par page source.

### 7. ?? Decoupage Automatique par Taille et Telechargement Silencieux
- **Seuil configurable** : Scindez vos fichiers par `Mo` ou `Go` (ex. 200 Mo, 500 Mo, 1 Go ou 0 pour un fichier unique).
- **En-tete fMP4 (`#EXT-X-MAP`)** : Ajoute l'en-tete d'initialisation (`init.mp4`) au debut de chaque partie fMP4 pour faciliter la lecture sur les lecteurs compatibles.
- **Enregistrement via l'API du navigateur** : Utilise l'API Chrome Downloads (`saveAs: false`) pour enregistrer dans le sous-dossier choisi.

---

## ?? Installation et Compatibilite des Navigateurs

- **Chromium (Google Chrome, Brave, Microsoft Edge)** : Pris en charge via le mode developpeur (`chrome://extensions/` -> **Charger l'extension non empaquetee**).
- **Mozilla Firefox (109+)** : **Experimental / Non verifie**. En raison des differences d'implementation des Service Workers Manifest V3 et de `declarativeNetRequest`, le support Firefox reste experimental.
- **Centre Local FFmpeg (`DiDiGoHub.exe`) et Packs Add-on (`.json`)** : Lancez `DiDiGoHub.exe` pour demarrer le serveur local sur `127.0.0.1:3000` avec configuration automatique de FFmpeg portable (`app/bin/ffmpeg.exe`) et fusion via `DiDiGoMuxer.exe`. Vous pouvez egalement importer des packs de regles JSON (`addons/live-sites-addon-pack.json`) depuis l'onglet Bibliotheque.

---

## ?? Soutenir le Projet (Donate & Support)

Si **DiDiGo StreamRecorder** vous est utile, vous pouvez soutenir la maintenance continue (voir [`SPONSOR_AND_MONETIZATION_GUIDE.md`](SPONSOR_AND_MONETIZATION_GUIDE.md)) :

- ? **Ko-fi / Obtenir Desktop Pro** : [https://ko-fi.com/didigo](https://ko-fi.com/didigo)
- 🛡️ **VPN recommandé pour débloquer et stabiliser vos flux (Surfshark VPN, lien affilié)** : [Voir l'offre](https://get.surfshark.net/SH5od)
