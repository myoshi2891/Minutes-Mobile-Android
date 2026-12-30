# MinutesMobile Android

Android スマートフォンだけで会議を録音し、アプリ自身は端末の外へデータを送らずに文字起こしまで行う議事録アプリ。PC/Web 版 Minutes と iPhone 版 MinutesMobile の原則（Recording is Source of Truth / Zero External Data Egress）を Android へ移植する。

## 現在の状態

- 要件定義の 4 文書の初版（2026-12-02）。
- 基本設計に着手（architecture.md の初版 2026-12-06、recording.md の初版 2026-12-13、storage.md の初版 2026-12-15、transcription.md の初版 2026-12-30）。残りの MVP の 3 文書は未着手。
- アプリと Gradle のプロジェクトは未着手。
- 作業の順番と次のアクションは [PROGRESS.md](PROGRESS.md) を参照。

## ドキュメント

- [docs/README.md](docs/README.md) — 文書の索引・ディレクトリ規約・要件 ID の体系・オーナー決定
- [要件定義書](docs/01-requirements/requirements.md)
- [セキュリティ・プライバシー要件](docs/01-requirements/security-requirements.md)
- [テスト要件](docs/01-requirements/test-requirements.md)
- [依存・ライセンス・費用の台帳](docs/01-requirements/dependencies-and-costs.md)
- [基本設計書](docs/02-basic-design/README.md) — 文書の一覧と OQ の解決の状況

## 検査

未整備。作業単位 1 で `scripts/check.sh` を作る（[CLAUDE.md](CLAUDE.md) §3）。
