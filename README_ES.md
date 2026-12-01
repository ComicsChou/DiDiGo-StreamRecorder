# 🎬 DiDiGo StreamRecorder — Centro de Descarga y Grabación Desatendida de Transmisiones en Vivo

<p align="center">
  <img src="icons/icon128.png" width="100" height="100" alt="DiDiGo StreamRecorder Logo" />
</p>

<p align="center">
  <b>Extensión de navegador diseñada para transmisiones dinámicas HLS / LL-HLS / fMP4</b><br>
  Compatible con navegadores basados en Chromium (Brave, Chrome, Edge); el soporte en Firefox es experimental / no verificado
</p>

<p align="center">
  <a href="README_CH.md">繁體中文</a> | 
  <a href="README_EN.md">English</a> | 
  <a href="README_JA.md">?�本�?/a> | 
  <a href="README_DE.md">Deutsch</a> | 
  <a href="README_RU.md">????кий</a> | 
  <a href="README_ES.md"><b>Español</b></a> | 
  <a href="README_FR.md">Français</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.4.9.1-brightgreen.svg" alt="Versión 1.4.9.1" />
  <img src="https://img.shields.io/badge/Manifest-V3-blue.svg" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/Idiomas-7%20Idiomas-yellow.svg" alt="Idiomas" />
  <img src="https://img.shields.io/badge/Chromium-Supported-brightgreen.svg" alt="Chromium Supported" />
  <img src="https://img.shields.io/badge/Firefox-Experimental-orange.svg" alt="Firefox Experimental" />
  <img src="https://img.shields.io/badge/Licencia-MIT-purple.svg" alt="Licencia MIT" />
</p>

---

## ✨ Novedades en v1.4.9

- 🚦 **Control de capacidad y freno automático**: Límite configurable de descargas simultáneas y ancho de banda (Mbps) con telemetría cada 5 s; pausa nuevas descargas si aumenta la tasa de reintentos.
- ⭐ **Cola de prioridad y reordenamiento rápido**: Prioridad Alta / Normal / Baja por regla con botones `⤒` / `▲` / `▼` / `⤓`, reanudación automática en cola y opción de preferencia con guardado seguro.
- 🎬 **Respaldo automático ante lista de video vacía**: Cambia automáticamente a una calidad alternativa en transmisiones CMAF de doble pista para evitar grabaciones solo de audio.
- 🛡️ **Protección contra bucles 403 / anuncios y desbloqueo automático**: Límites estrictos de reintentos y liberación automática de bloqueos si falla el análisis inicial.

---


## ?? Introducción y Ediciones Modulares

**DiDiGo StreamRecorder** es una extensión universal de navegador (Manifest V3) y suite de grabación local para transmisiones en vivo HLS / LL-HLS (`#EXT-X-PART`) / fMP4. Para consultar los registros de pruebas trazables, vea [`TEST_RECORDS.md`](TEST_RECORDS.md).

- **1. ?? Extensión Estándar de Navegador**: Detección M3U8/LL-HLS, grabación `CaptureStream`/`MSE`, división automática en MB/GB, límite de duración y monitoreo cada 5 minutos directamente en el navegador.
- **2. 🧩 Paquete de Reglas Externo (Add-on Pack `.json`)**: Importe archivos `.json` desde la pestaña Biblioteca para ampliar dinámicamente las listas blancas de CDN y los selectores DOM de estado sin reinstalar la extensión.
- **3. ?? Motor Desktop Pro (`DiDiGoHub.exe`)**: Lanzador GUI nativo para Windows con bandeja del sistema, descarga automática de FFmpeg portátil (`app/bin/ffmpeg.exe`), grabación multitarea en segundo plano y `DiDiGoMuxer.exe` para fusionar audio y video.

---

## ??Características Principales

### 1. ??Compatibilidad con LL-HLS (`#EXT-X-PART`)
- **Análisis de microfragmentos**: Captura transmisiones de baja latencia (`lowLatency`), incluyendo fragmentos dentro de `#EXT-X-PART`.
- **Sondeo dinámico limpio**: Limpieza automática de parámetros obsoletos `HLS_msn` y `HLS_part`.
- **Filtrado de anuncios previos**: Detección y salto de etiquetas de anuncios introductorios (`#EXT-X-MOUFLON-ADVERT`).

### 2. 🎯 Adaptación Dinámica de Calidad y Resoluciones
- **Opciones dinámicas**: Muestra las resoluciones disponibles en el Master Playlist o deriva variantes estándar (`1080p`, `720p`, `480p`, `360p`) cuando solo se expone un sub-flujo.
- **Acceso rápido**: Botones para alternar entre las calidades disponibles.

### 3. ?? Biblioteca de Grabaciones e Historial (Library & History)
- **Pestaña de biblioteca**: Revise el historial de videos guardados, horas de finalización, tamaños de archivo y partes desde el menú emergente.
- **Ubicación rápida**: Abra la carpeta de descargas del sistema.

### 4. ⏱️ Límite Máximo de Duración (Protección de Disco)
- **Protección de almacenamiento**: Configure un límite de tiempo (30 min, 60 min, 120 min, 240 min o sin límite).
- **Cierre automático**: Guarda y finaliza la grabación automáticamente al alcanzar el límite configurado.

### 5. ?? Detección de Estado de Transmisión (Experimental según el sitio)
- **Detección con confirmación múltiple**: Identifica indicadores de `Private Show`, `Ticket Show` o desconexión tras múltiples confirmaciones consecutivas para detener la grabación. *(Nota: Los selectores DOM dependen de la estructura de cada sitio y requieren verificación en vivo; consulte [`TEST_RECORDS.md`](TEST_RECORDS.md)).*

### 6. 🔍 Múltiples Objetivos Rastreados e Inspección Cada 5 Minutos
- **Gestión independiente**: Añada objetivos mediante comodines (ej. `domain.com/username*`).
- **Inspección ligera**: Revisa cada 5 minutos para reducir el uso de CPU y red.
- **Antiduplicación**: Una sola pestaña de descarga activa por página de origen.

### 7. ✂️ División Automática por Tamaño y Descarga Silenciosa
- **Umbral configurable**: Divida archivos por `MB` o `GB` (ej. 200 MB, 500 MB, 1 GB o 0 para archivo único).
- **Encabezado fMP4 (`#EXT-X-MAP`)**: Adjunta el segmento de inicialización (`init.mp4`) al inicio de cada parte fMP4 para facilitar su reproducción en reproductores compatibles.
- **Descarga mediante API del navegador**: Utiliza la API `chrome.downloads` (`saveAs: false`) para guardar en la subcarpeta configurada.

---

## ?? Instalación y Compatibilidad de Navegadores

- **Chromium (Google Chrome, Brave, Microsoft Edge)**: Soportado mediante modo desarrollador (`chrome://extensions/` -> **Cargar descomprimida**).
- **Mozilla Firefox (109+)**: **Experimental / No verificado**. Debido a diferencias en Manifest V3 Service Workers y `declarativeNetRequest`, la compatibilidad en Firefox es experimental.
- **Aplicación Local FFmpeg (`DiDiGoHub.exe`) y Paquetes Add-on (`.json`)**: Ejecute `DiDiGoHub.exe` para iniciar el servidor local en `127.0.0.1:3000` con descarga automática de FFmpeg portátil (`app/bin/ffmpeg.exe`) y fusión mediante `DiDiGoMuxer.exe`. También puede importar paquetes de reglas JSON (`addons/live-sites-addon-pack.json`) desde la pestaña de biblioteca.

---

## ?? Patrocinio y Soporte (Donate & Support)

Si **DiDiGo StreamRecorder** le resulta útil, puede apoyar el desarrollo continuo (consulte [`SPONSOR_AND_MONETIZATION_GUIDE.md`](SPONSOR_AND_MONETIZATION_GUIDE.md)):

- ??**Ko-fi / Obtener Desktop Pro**: [https://ko-fi.com/didigo](https://ko-fi.com/didigo)
- 🛡️ **VPN recomendada para transmisiones estables sin restricciones (Surfshark VPN, enlace de afiliado)**: [Ver oferta](https://get.surfshark.net/SH5od)
