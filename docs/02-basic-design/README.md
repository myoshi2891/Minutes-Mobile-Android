# 基本設計書

要件定義書（[../01-requirements/](../01-requirements/)）を受けて、アーキテクチャ・データの持ち方・状態遷移・画面の構成・技術の選定を確定する。MVP の 7 文書を、下の表の順に作る（UD-07）。2026-12-06 に architecture.md、2026-12-13 に recording.md、2026-12-15 に storage.md、2026-12-30 に transcription.md の初版を作った。

各文書は、冒頭（文書の全体）と各節の冒頭（その節）の両方に「満たす要件」を書き、「セキュリティ」節と「テスト観点」節を持つ（[../README.md](../README.md) §3、[../01-requirements/security-requirements.md](../01-requirements/security-requirements.md) §2）。設計の決定には `BD-<領域>-nn` の ID を振る。未作成の文書は、作るまでリンクせずに名前だけを書く。

## 1. 文書の一覧（読む順）

満たす要件: NFR-MNT 群、TST-GEN 群、TST-CI 群、SEC 全般、FR-CNS・REC・INT・SAV・FIN・RCV・MTG・SET・STT・TRV・EXP 群、NFR-PRF-01、NFR-UX 群（P2 は FR-SUM・NOT 群、SEC-AI 群）。文書ごとの一覧は各文書の冒頭にある

| 順 | 文書 | 内容 | 主な要件 | 状態 |
| --- | --- | --- | --- | --- |
| 1 | [architecture.md](architecture.md) | 確認した事実、全体の構成と信頼の境界、層とモジュール、並行性、状態モデル、2 つの時間軸、注入点、**セキュリティとテストの注意点の総覧** | NFR-MNT 群、TST-GEN 群、SEC 全般 | 初版（2026-12-06） |
| 2 | [recording.md](recording.md) | 録音パイプライン、マイクのフォアグラウンドサービス、割り込み・無音化・経路の変更の状態遷移、Chunk の分割、省電力機能への対策 | FR-REC 群、FR-INT 群、NFR-PRF-01 | 初版（2026-12-13） |
| 3 | [storage.md](storage.md) | ファイルの配置、メタデータの DB、Chunk の保存、未保存の記録、確定、空き容量の縮退、保護、復旧、削除 | FR-SAV 群、FR-FIN 群、FR-RCV 群、SEC-DAT 群 | 初版（2026-12-15） |
| 4 | [transcription.md](transcription.md) | エンジンの抽象と可否、ファイル入力の確認、ジョブの基盤、Overlap と統合、版の管理、延期、背面の実行、OS 標準の認識が使えるかの確かめ方 | FR-STT 群、FR-TRV 群 | 初版（2026-12-30） |
| 5 | `ui.md` | 画面の一覧と遷移、各画面、問題の伝え方、プライバシーを守る UI、ロック画面の表示、アクセシビリティ | FR-CNS 群、FR-MTG 群、FR-SET 群、NFR-UX 群 | 未着手 |
| 6 | `export.md` | 書き出しの種類と手順、アーカイブ、ファイル名、一時ファイル、緊急の書き出し | FR-EXP 群、SEC-DAT-06 | 未着手 |
| 7 | `dev-environment.md` | 環境の版、Gradle のプロジェクトの設定、依存と版の固定、ローカルの検査、静的解析の規則 | TST-CI 群、SEC-SUP 群 | 未着手 |
| 8 | `summary-and-notes.md`（P2） | 端末内 LLM による要約、検証、版の管理、手動ノート | FR-SUM 群、FR-NOT 群、SEC-AI 群 | 未着手（MVP の実装の後。接続点は [architecture.md](architecture.md) §10） |

## 2. 設計の要点

満たす要件: SEC-DAT-01・02、SEC-NET-01、NFR-MNT-02・03、NFR-REL-04、FR-REC-05・09、FR-SAV-01、FR-FIN-01、INV-08、INV-10 ／ 決定: UD-11

| 要点 | 内容 | 文書 |
| --- | --- | --- |
| 原本はファイル、DB は索引 | 音声と文字起こしの本文（D1・D2）は会議のディレクトリのファイルにだけ置く。DB には D3 と処理の状態だけを置く。保存データは CE ストレージで守り、MVP はアプリ独自の暗号化をしない（UD-11） | architecture.md BD-ARC-03、storage.md BD-STO-02・04 |
| 書き込みは原子的に、喪失は検出できるように | Chunk は書きかけのファイルへ約 1 秒ごとに追記し、一時ファイル → 同期 → 置き換えない公開で保存する。未保存の記録は保存とは別の文脈で、Chunk ごとの別のファイルに書く。DB は OS 同梱の SQLite を同期 `FULL` で使う | storage.md BD-STO-01・03・09・10・12 |
| 時間軸は 2 本 | 音声の正は累積のサンプル数。画面の時刻は、そこにサンプルのない空白区間を足して導く。欠落区間と空白区間は重ねず、重なりは欠落区間が受け持つ | architecture.md §6 |
| 判断は純粋な関数 | 状態遷移・Barrier・Chunk の分割・統合・再試行・縮退の判定を、I/O を持たない関数にして、表の形のテストで網羅する。中核は Android に依存しない JVM のモジュールに置く | architecture.md BD-ARC-01・02 |
| 録音は画面から独立 | マイク種別のフォアグラウンドサービスで録音し、セッションはプロセスの寿命の持ち主が持つ。OS による再起動では録音を再開せず、次の起動で復旧する | architecture.md BD-ARC-09・12 |
| 文字起こしは Chunk ごとに、いつ止まってもよい | 1 Chunk ずつ認識し、結果をファイルに残す。背面で拒まれたり打ち切られたりしたら止まり、前面に戻ったら続きから進める。録音の開始は文字起こしを待たない | transcription.md BD-STT-03・10 |
| 通信のコードを持たない | INTERNET 権限を宣言せず、MVP には通信を集める型も置かない。マージ後のマニフェストと静的解析で確かめる | architecture.md BD-ARC-05 |
| 組み込む依存は公式のものだけ | Kotlin の標準ライブラリ・kotlinx-coroutines・AndroidX に限り、ほかのサードパーティー製品は 0 件（例外は、MVP に繰り上げるときの代替エンジンだけ。UD-14）。DI は手で組み立てる | architecture.md BD-ARC-07・11 |

## 3. 未解決事項（OQ）の解決の状況

満たす要件: —（未解決事項の索引） ／ 解決: OQ-01〜03・08〜14、OQ-05（確かめ方と進め方だけ。対応するかの判定は未了）

| ID | 結論 | 文書 | 実機での確認 |
| --- | --- | --- | --- |
| OQ-01 | 解決（UD-08）。同じ会議の続きとして自動で再開し、中断の間は空白区間として記録する | [recording.md](recording.md) BD-REC-07・08 で設計した | TST-DEV-02 |
| OQ-02 | 解決（BD-STO-01。2026-12-15 にオーナーが選んだ）。OS 同梱の SQLite（`android.database.sqlite`）を薄い自作のラッパーで使う。Room と androidx.sqlite のドライバは使わない | [storage.md](storage.md) | —（移行の前の複製と同期 `FULL` の費用はエミュレータと実機で測る） |
| OQ-03 | 解決（BD-STT-10。2026-12-30 にオーナーが選んだ）。録音用とは別のフォアグラウンドサービス（API 35 以上は時間の上限のある `mediaProcessing`、34 は上限のない `dataSync`）を前面で始め、背面で拒まれたり打ち切られたりしたら、前面に戻ったときに続ける。WorkManager・`JobScheduler`・マイク種別は使わない | [transcription.md](transcription.md) | TST-DEV-10・11（背面とロック中に進むか） |
| OQ-04 | 未解決（Live Updates は API 36.1 以上。requirements.md §11.8） | `ui.md` | TST-DEV-12 |
| OQ-05 | 確かめ方と進め方は解決（§3.4・§11。使えないと分かったら、代替エンジンを MVP に繰り上げる。UD-14）。**利用者の端末が対応するかの判定は未了**で、試験に使う機種が決まってから実機で行う | [transcription.md](transcription.md) と実機 | TST-STT-07（対応するかの判定。[transcription.md](transcription.md) §11 の試作で行う） |
| OQ-06 | **持ち越し**（P2 の基本設計で扱う） | — | — |
| OQ-07 | 未解決 | `export.md` | — |
| OQ-08 | 解決（BD-STO-06 と §7）。開始の前は `getAllocatableBytes()`、録音中は Chunk の完成ごとに `StatFs`。予備 200 MB、段階 1 は開始時 120 分未満・録音中 30 分未満、段階 2 は 10 分未満（初期値） | [storage.md](storage.md) | TST-DEV-06（閾値の見直し） |
| OQ-09 | 解決（BD-STO-03）。約 1 秒ごとに書きかけのファイルへ追記し、損失の目標は約 1 秒。要件の上限（30 秒）は実測まで変えない | [storage.md](storage.md) | TST-DEV-05・TST-RCV-01（損失の実測） |
| OQ-10 | 解決（UD-11）。MVP は CE ストレージだけで守り、アプリ独自の暗号化はしない。P2 で再評価する | [storage.md](storage.md) の BD-STO-04 と §8 で設計した | TST-DEV-03・10 |
| OQ-11 | 解決（BD-REC-07）。無音化の通知を開始の前に登録して受け、通知の後の無音化の期間を、OS が厳密な 0 を渡すかによらず必ず空白区間として記録する。期間の中のちょうど 0 のフレームが一定の長さ以上続く連なりだけを捨ててサンプルのない空白区間とし、ほかのフレームは捨てずに Chunk に入れてサンプルのある空白区間とする（受け取った 0 でないフレームは捨てない。ただし、入力の経路が Bluetooth 機器の間は FR-INT-03 を優先し、検出した後のフレームをすべて捨てる） | [recording.md](recording.md) | TST-INT-08（厳密な 0 の前提と通知の遅れ） |
| OQ-12 | 解決（BD-REC-10。2026-12-13 にオーナーが選んだ）。MVP では Bluetooth のマイクを使わない。Bluetooth 機器の入力がある間は Bluetooth でない入力（内蔵マイクなど）を `setPreferredDevice()` で指定し、指定の後も経路が Bluetooth の間は、それを検出した後の音声を Chunk に入れずに空白区間にする（検出の前後の短い間は残りうる。FR-INT-03） | [recording.md](recording.md) | TST-DEV-04 |
| OQ-13 | 方針は解決（BD-REC-14。2026-12-13 にオーナーが選んだ）。状態の表示と OS の設定画面への導線だけとし、直接の除外は求めない。機種ごとの効果は実機で記録する | [recording.md](recording.md) と実機 | TST-DEV-13 |
| OQ-14 | 解決（UD-12）。IME の個人の学習の無効化・同梱でない IME の警告・残る危険の明記とし、入力は拒まない | `ui.md` で設計する | TST-SEC-10 |
| OQ-15 | 未解決（見張り。2026-12-06 に再確認し、ADB の記述は残っていた） | 2027 年の拡大の前に再確認 | — |

## 4. オーナーの確認が要る事項

満たす要件: — ／ 制約: CON-07・09 ／ 決定: UD-05

| 事項 | 内容 | 期限 |
| --- | --- | --- |
| applicationId | 確定した後は変えられない（CON-09）。決まるまで実機で実際の会議を録音しない | 最初の実録音の前 |
| リリースの署名の鍵 | リポジトリの外で作って保管し、バックアップする（SEC-KEY-02） | 実データを入れるビルドの導入の前 |
| 実機の試験に使う機種 | OQ-05 の判断、OQ-13 の機種ごとの効果の記録、TST-DEV 群の試験に要る（COST-06） | 文字起こしの詳細設計の前（[transcription.md](transcription.md) §11） |
| 費用 | architecture.md・recording.md・storage.md・transcription.md では、新たに費用が発生する項目はなかった（Bluetooth のヘッドセットは COST-06 の周辺機器。storage.md と transcription.md は OS の API だけを使う。代替エンジンの候補は、本体とモデルとも無償のライセンス） | 該当したとき |

## 5. 詳細設計へ進む前に

満たす要件: NFR-MNT-04 ／ 参照: security-requirements.md §2（工程表）

- 各文書の末尾に「詳細設計への申し送り」を置く。詳細設計は基本設計と 1 対 1 で対応させる。
- 実装の最初の作業単位は `dev-environment.md` の内容（Gradle のプロジェクト・検査・静的解析の規則）で、機能の実装より先に行う。
- 「実機で確かめるまで断定しない」とした事項は、各文書の「断定しない事項」節に置く。結果が出たら、同じ作業で該当の設計の決定を確定するか改める。
