# 🎬 DiDiGo StreamRecorder — 現代ライブ配信向け無人自動ダウンローダー＆レコーダー

<p align="center">
  <img src="icons/icon128.png" width="100" height="100" alt="DiDiGo StreamRecorder Logo" />
</p>

<p align="center">
  <b>最新の HLS / LL-HLS (`#EXT-X-PART`) / fMP4 動的セグメント配信に特化した汎用ブラウザ拡張機能＆ローカル録画ツールキット</b><br>
  Chromium 系ブラウザ（Brave、Chrome、Edge）完全対応；Firefox 対応は実験的サポート
</p>

<p align="center">
  <a href="README_CH.md">繁體中文</a> | 
  <a href="README.md">標準版</a> | 
  <a href="README_EN.md">English</a> | 
  <a href="README_JA.md"><b>日本語</b></a> | 
  <a href="README_DE.md">Deutsch</a> | 
  <a href="README_RU.md">Русский</a> | 
  <a href="README_ES.md">Español</a> | 
  <a href="README_FR.md">Français</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.4.9.1-brightgreen.svg" alt="バージョン 1.4.9.1" />
  <img src="https://img.shields.io/badge/Manifest-V3-blue.svg" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/Languages-7%20Languages-yellow.svg" alt="7 Languages" />
  <img src="https://img.shields.io/badge/Chromium-Supported-brightgreen.svg" alt="Chromium Supported" />
  <img src="https://img.shields.io/badge/Firefox-Experimental-orange.svg" alt="Firefox Experimental" />
  <img src="https://img.shields.io/badge/License-MIT-purple.svg" alt="License MIT" />
</p>

---

## ✨ v1.4.9 最新アップデート

- 🚦 **ダウンロード容量制御と自動ブレーキ**：最大同時ダウンロード数と帯域幅上限 (Mbps) を設定可能。5秒ごとのリアルタイム計測により、リトライ率上昇時は新規ダウンロードを自動一時停止します。
- ⭐ **優先ダウンロード順とクイック並び替え**：ルールごとの高 / 中 / 低優先度と `⤒` / `▲` / `▼` / `⤓` 並び替え、自動待機キュー、および任意の高優先プリエンプト（安全保存後に枠を解放）に対応。
- 🎬 **空ビデオプレイリストの自動フォールバック**：CMAF デュアルトラック配信で映像が空の場合に自動で予備画質へ切り替え、音声のみの録画を防止します。
- 🛡️ **403 / 広告ループの安全終了と自動ロック解除**：連続 403・広告待機の上限強化および自動モード初期解析失敗時の自動ロック解除に対応。

---

## 📖 プロジェクト概要とエディション構成

**DiDiGo StreamRecorder** は、最新の HLS、LL-HLS (`#EXT-X-PART`)、および fMP4 ライブ配信向けに設計された汎用ブラウザ拡張機能（Manifest V3）およびローカル録画システムです。

| エディション / モジュール | 主な用途 | コア機能 |
| :--- | :--- | :--- |
| **1. 🌐 ブラウザ拡張機能 標準版** | 追加ソフト不要でブラウザ内完結のストリーム検出・自動録画 | M3U8 / LL-HLS / DASH / FLV (LIVE) 自動検出、`CaptureStream` / `MSE` 画面録画、**🕶️ ボスキー / ステルスモード (`Alt+B`)**、**🔇 巡回タブ自動ミュート**、**📨 Discord / Telegram Webhook 通知**、MB/GB 自動分割保存 |
| **2. 🧩 外部サイト拡張ルールパック (`.json`)** | 拡張機能を再インストールせずにサイト仕様変更へ即座に対応 | CDN ドメインホワイトリスト（`proxyDomains`）、防盗鏈ヘッダー（`headerRules`）、DOM セレクタ（`siteRules`）を動的インポート。**🎯 ビジュアル要素ピッカー**搭載 |
| **3. 🚀 デスクトップ Pro エンジン (`DiDiGoHub.exe`)** | 大規模な同時録画とデュアルトラック高速結合 | Windows トレイ常駐 GUI、ポータブル FFmpeg ワンクリック導入、**🖼️ 4x4 プレビューサムネイル (`_preview.jpg`) 自動生成**、**💾 ディスク空き容量ガード**、`DiDiGoMuxer.exe` 搭載 |

---

## ⚡ 主な機能

### 1. ⚡ LL-HLS (`#EXT-X-PART`) 低遅延配信に完全対応
- **マイクロセグメント解析**：`#EXT-X-PART` を含む低遅延 HLS チャンクを安定して取得。
- **クリーンな動的ポーリング**：古い `_HLS_msn` / `_HLS_part` パラメータを自動除去し、CDN タイムアウトを防止。
- **プレロール広告の自動スキップ**：`#EXT-X-MOUFLON-ADVERT` 広告タグを検出し、本編開始まで待機・スキップ。

### 2. 🎯 動的画質適応＆解像度選択
- **リアルタイム解像度解析**：Master Playlist から配信が実際に提供する画質（1080p / 720p / 480p 等）を自動取得。
- **スマート複数画質推論**：単一プレイリストしか露出しない配信でも利用可能な画質を推論し、デフォルトで最高画質を選択。

### 3. 🔍 複数ターゲットの無人バックグラウンド巡回＆優先キュー
- **複数ルール管理**：URL やキーワード（ワイルドカード `*` 対応）を複数登録可能。
- **軽量な定期チェック**：デフォルト 5 分間隔で効率よく開播をチェックし、CPU・メモリ負荷を大幅に抑制。
- **容量制御＆優先順位**：同時録画数上限、帯域幅上限、ルール優先度（高 / 中 / 低）と `⤒` / `▲` / `▼` / `⤓` 並び替えで安定した無人運用を実現。

### 4. ✂️ ファイルサイズ自動分割＆サイレント保存
- **柔軟な分割設定**：`MB` または `GB` 単位で分割サイズを指定可能（`0` で単一ファイル保存）。
- **独立再生互換**：fMP4 分割時に各パートの先頭へ `#EXT-X-MAP` 初期化ヘッダー（`init.mp4`）を自動注入。
- **ポップアップなしの自動保存**：ブラウザのダウンロード API（`saveAs: false`）により、保存ダイアログなしで `Downloads/DiDiGo` へ整理保存。

---

## 🛠️ インストール方法

### 🌐 Chromium 系ブラウザ（Brave / Chrome / Edge）
1. リポジトリをダウンロードまたはクローンします。
2. 拡張機能管理ページを開きます：
   - **Chrome**: `chrome://extensions/`
   - **Brave**: `brave://extensions/`
   - **Edge**: `edge://extensions/`
3. 右上の **デベロッパーモード** をオンにします。
4. **パッケージ化されていない拡張機能を読み込む** をクリックし、`manifest.json` が含まれる `DiDiGo` フォルダを選択します。

### 🦊 Mozilla Firefox（実験的サポート）
1. `about:debugging#/runtime/this-firefox` を開きます。
2. **一時的なアドオンを読み込む...** をクリックし、`manifest.json` を選択します。

---

## ☕ 開発支援 / サポート

**DiDiGo StreamRecorder** がお役に立ちましたら、継続的なメンテナンスをご支援いただけますと幸いです：

- ☕ **Ko-fi / Desktop Pro ポータブル版**: [https://ko-fi.com/didigo](https://ko-fi.com/didigo)
- 🛡️ **地域制限解除＆配信安定化におすすめ（Surfshark VPN・アフィリエイトリンク）**：[お得なプランを見る](https://get.surfshark.net/SH5od)

---

## ⚠️ 免責事項

- 本拡張機能は個人的な技術検証・ネットワーク解析・私的バックアップ用途に限定して設計されています。
- ご利用にあたっては各国の著作権法および対象サイトの利用規約を遵守してください。

---

## 📄 ライセンス

[MIT License](LICENSE) の下で公開されています。
