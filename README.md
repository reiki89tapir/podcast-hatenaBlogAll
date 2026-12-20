# podcast-hatenaBlogAll-summary

はてなブックマーク人気エントリーのAI音声要約（`hatena-cast`）を自動配信する GitHub Pages リポジトリです。

## 配信ファイル構成

- `audio/YYYY-MM-DD.mp3` — 日次の音声要約ファイル（直近14日分を自動保持・古いファイルは自動削除）
- `podcast.xml` — Podcast アプリ登録用 RSS 2.0 フィード（iTunes Podcast 拡張準拠）
- `alexa.json` — Amazon Alexa フラッシュニューススキル用 JSON フィード
- `cover.png` — Podcast カバーアート（1400×1400px）

※本リポジトリの配信ファイルは Google Apps Script により毎日自動更新されます。
