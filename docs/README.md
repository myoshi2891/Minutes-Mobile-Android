# MinutesMobile Android 設計文書

MinutesMobile Android 版（Android スマートフォン向け・端末内完結の議事録アプリ）の設計文書を集約する。要件定義 → 基本設計 → 詳細設計の順に番号付きディレクトリへ配置し、すべての設計判断が要件 ID まで逆引きできる状態を保つ。

## 1. 文書一覧

| 区分 | 文書 | 状態 | 概要 |
| --- | --- | --- | --- |
| 要件定義 | [01-requirements/requirements.md](01-requirements/requirements.md) | 初版（2026-12-02） | 目的・スコープ・機能要件（FR）・非機能要件（NFR）・不変条件（INV）・制約（CON）・未解決事項（OQ）・確認済みの技術情報・用語集 |
| 要件定義 | [01-requirements/security-requirements.md](01-requirements/security-requirements.md) | 初版（2026-12-02） | データの分類・脅威・セキュリティとプライバシーの要件（SEC）・静的解析で禁止するもの・OWASP MASVS v2 対応表 |
| 要件定義 | [01-requirements/test-requirements.md](01-requirements/test-requirements.md) | 初版（2026-12-02） | テストの方針・必須の試験シナリオ（TST）・CI のゲート・エミュレータの限界・完了の定義 |
| 要件定義 | [01-requirements/dependencies-and-costs.md](01-requirements/dependencies-and-costs.md) | 初版（2026-12-02） | 費用が発生しうる項目（COST）・OS 標準の API・依存とライセンスの台帳・依存を追加する手順 |
| 基本設計 | [02-basic-design/README.md](02-basic-design/README.md) | 着手（architecture.md 初版 2026-12-06、recording.md 初版 2026-12-13、storage.md 初版 2026-12-15、transcription.md 初版 2026-12-30。ほかの 3 文書は未着手） | MVP の 7 文書（architecture・recording・storage・transcription・ui・export・dev-environment。UD-07）と、OQ の解決の状況 |
| 詳細設計 | `03-detailed-design/` | 未着手 | 基本設計の後に作る |
| 試験記録 | `04-test-records/` | 未着手 | 実機の試験の記録（様式は test-requirements.md §3.8） |

参照元（どちらも読み取り専用の別リポジトリ。出典として参照時点を記録する）:

- **Minutes**（Web 版。`myoshi2891/Meeting-Minutes-App` の `docs/design-local-phase1.md`・`docs/design-local-phase2.md`、main `9babaa7b`、2026-12-01 時点）。本文では「P1 §n」「P2 §n」（Minutes P1・P2 の略）と書く。Minutes の `archive/` は参照しない。
- **iOS 版 MinutesMobile**（`myoshi2891/Minutes-Mobile` の `docs/`、main `30002494`、2026-12-01 時点）。本文では「iOS 版 <ID>」と書く。

## 2. ディレクトリ規約

```text
Minutes-Mobile-Android/
├── README.md                      # 概要と文書への入口
├── CLAUDE.md                      # Claude Code 向けの規則
├── PROGRESS.md                    # 作業の順番・次のアクション・記録
├── .gitignore  .gitleaks.toml  .coderabbit.yaml
├── .claude/skills/
│   ├── update-specs/SKILL.md      # 仕様書の更新手順
│   ├── review-findings-fix/SKILL.md  # レビュー指摘への対応手順
│   └── tdd-implement/SKILL.md     # Kotlin の TDD 実装手順（作業単位 1 で作る）
├── docs/
│   ├── README.md                  # 索引・規約・ID 体系・UD（本書）
│   ├── 01-requirements/           # 何を満たすか（WHAT）。4 文書
│   ├── 02-basic-design/           # どう構成するか（MVP の 7 文書。README.md に一覧と OQ の解決の状況）
│   ├── 03-detailed-design/        # どう実装するか（型・アルゴリズム・テスト・設定値）
│   └── 04-test-records/           # 試験の設計・項目書・実機試験の記録（録音データは置かない）
│   （以下は予定。開発環境の基本設計 BD-DEV で確定する）
├── app/                           # :app — Compose の画面・Activity・録音のフォアグラウンドサービス・依存の組み立て
├── core/
│   ├── domain/                    # :core:domain — 純粋 Kotlin（JVM）。状態遷移・Barrier・Chunk 分割・WAV・統合・判定
│   ├── storage/                   # :core:storage — ファイル・SQLite・SHA-256・保存ルート
│   ├── audio/                     # :core:audio — 変換（リサンプリング）・VAD・Chunk の組み立て
│   └── transcription/             # :core:transcription — ジョブ・統合・認識エンジンの抽象
├── testing/                       # :testing — テスト支援（手動の時計・一時ディレクトリ・合成音声）
├── gradle/                        # libs.versions.toml・verification-metadata.xml・wrapper/
├── scripts/                       # 検査（bash 3.2 と python3 の標準ライブラリだけで動かす）
├── tools/                         # versions（開発ツールの版と SHA-256）・dependency-allowlist.json・lint-fixtures/
└── .githooks/                     # pre-commit・pre-push
```

依存の向きは iOS 版と同じく `画面 → 状態保持（ViewModel 相当）→ サービス → ドメイン` とし、インフラは interface で注入し、ドメインは何にも依存しない（予定。基本設計 architecture.md の BD-ARC で確定する）。

| ディレクトリ | 役割 |
| --- | --- |
| `01-requirements/` | 何を満たすか（WHAT）。実装の技術は「候補」までとし、決定は基本設計の `BD-xxx-nn` で行う |
| `02-basic-design/` | 構成・データモデル・状態遷移・画面。各文書の §1 に BD の決定（決定・理由・退けた代替案）を置く（architecture.md は §3。§3 の表の BD-xxx-nn の行） |
| `03-detailed-design/` | 型・アルゴリズム・テストのコード・設定値 |
| `04-test-records/` | 試験の設計・項目書・実機の試験の記録。録音データと書き起こしの本文は置かない（SEC-SUP-05） |

- 1 文書が 2,000 行を超えそうなら、機能の単位に分割する。詳細設計の長いコード片は分冊（`<基本設計の名前>-<名前>.md`）へ移す。
- ファイル名は英小文字のケバブケース、本文は日本語、図は Mermaid とする。コードフェンスには言語を必ず指定する（`text`・`kotlin`・`mermaid`・`xml`・`yaml`・`json`・`toml`・`bash` など）。コードは必ずフェンスで書き、字下げしたコードブロック（4 個以上の空白の字下げだけで示すコード）は使わない（update-specs スキルの検査は、開きのフェンスの字下げを区別しないため）。

## 3. 要件 ID 体系

| 形式 | 意味 | 定義する場所 |
| --- | --- | --- |
| `FR-xxx-nn` | 機能要件（xxx は群: CNS・REC・INT・SAV・FIN・RCV・STT・TRV・SUM・NOT・MTG・EXP・SET） | requirements.md §5 |
| `NFR-xxx-nn` | 非機能要件（REL・PRF・CAP・PWR・UX・L10N・MNT） | requirements.md §6 |
| `INV-nn` | 不変条件（Minutes P2 §25 の Invariant 1〜10） | requirements.md §7 |
| `CON-nn` | 制約・前提 | requirements.md §9 |
| `OQ-nn` | 未解決事項 | requirements.md §12 |
| `SEC-xxx-nn` | セキュリティ・プライバシーの要件（NET・DAT・LOG・APP・PLT・PRV・INP・INT・AI・KEY・SUP） | security-requirements.md §3〜§9 |
| `D1`〜`D5`・`T-nn` | データの分類・脅威 | security-requirements.md §1 |
| `TST-xxx-nn` | テストの要件（GEN・AUD・INT・SAV・FIN・RCV・STT・SUM・NOT・SEC・DEV・CI） | test-requirements.md |
| `COST-nn` | 費用が発生しうる項目 | dependencies-and-costs.md §1 |
| `UD-nn` | オーナーの決定 | 本書 §5 |
| `BD-xxx-nn` | 基本設計の決定（決定・理由・退けた代替案を持つ） | 各基本設計書の §1（architecture.md は §3） |

規則:

- ID は再利用しない。廃止する場合は行を残し、「廃止（理由・日付）」と書く。
- **iOS 版から継承した要件は、同じ ID を同じ意味で使う。** Android 固有の要件は、各群の末尾に追番する。OQ と UD は本プロジェクトの番号とする（OQ-01・02・10 は iOS 版と同じ論点）。
- FR・NFR・CON・INV には出典を、FR・NFR・SEC にはフェーズ（MVP・P2・P3）を、SEC には MASVS の分類と「作り込み / 検証」を、TST には対応する要件とレベルを必ず書く。
- 基本設計・詳細設計の各節の冒頭に「満たす要件:」として ID を書く。
- テスト名か注釈に要件 ID を含める（TST-GEN-03）。

ID の省略記法:

| 記法 | 意味 | 例 |
| --- | --- | --- |
| 範囲「〜」 | 連番の範囲 | `SEC-DAT-01〜07` |
| 並び「・」 | 同じ群の複数の番号 | `SEC-INT-01・03` |
| 群「群」 | 群のすべて | `SEC-INP 群` |

出典の書き方:

| 出典 | 書き方 | 例 |
| --- | --- | --- |
| Web 版 Minutes の設計書 | `P1 §n`・`P2 §n`（Minutes P1・P2 の略）。P2 §25 の不変条件は `P2 §25 Invariant n`、ほかの出典と並べるときは `Invariant n` と略してよい | `P1 §3.9`・`Invariant 3` |
| Minutes のその他の文書 | `Minutes README の …`・`Minutes CLAUDE.md …` | `Minutes README の stopReason の読み替え` |
| iOS 版の要件 | `iOS 版 <ID>`。読み替えたら「の読み替え」を添える | `iOS 版 FR-REC-05 の読み替え` |
| Android の仕様 | `新規（Android 固有。…）`。requirements.md §11 に載せた場合は `Web 確認（§11.n）` | `Web 確認（§11.4）` |
| オーナーの決定 | `UD-nn` | `UD-03` |
| ほかの要件からの派生 | 派生元の ID に「から派生」を添える | `FR-INT-02 から派生` |
| 本プロジェクトで新たに定めたもの | `新規` | `新規` |

## 4. 版管理と更新ルール

- 正は Git とする。`dev` で編集し、`main` へは PR で入れる。文書のコミットは `docs(<scope>): <subject>` の形式とする。
- 要件を変えたら、同じ作業で、影響する設計書とテストの要件も直す（update-specs スキル）。
- 技術の版数・提供状況は記憶で書かず、確認日と出典の URL を添える。3 か月以上経ったら、設計の着手時に確かめ直す。
- 費用が発生するものは、オーナーの承認が本書 §5 に記録されるまで採用しない（UD-05）。
- 参照元（iOS 版・Minutes）が更新されたら、取り込むかを判断し、出典の参照時点（コミット）を更新する。
- 文書の検査のスクリプト（`scripts/verify-docs.py`）は作業単位 1 で作る。それまでは、update-specs スキルの手作業の確認を行う。
- 利用者の氏名・メールアドレスなどの個人情報は文書に書かない（リポジトリは公開）。

## 5. オーナー決定事項（UD）

UD-02・03・09・10 は 2026-12-02 の質問への回答、UD-11〜13 は 2026-12-06 の質問への回答、UD-14・15 は 2026-12-30 の質問への回答、ほかは iOS 版から継承した決定（計画の承認をもって記録）である。

| ID | 日付 | 決定 | 影響 |
| --- | --- | --- | --- |
| UD-01 | 2026-12-02 | 処理構成は**端末内で完結**する（録音・文字起こし・要約をすべて端末内で行う）。PC 版のサーバーとの連携は対象外（iOS 版 UD-01 を継承） | Zero External Data Egress を Android で維持する（SEC-NET 群） |
| UD-02 | 2026-12-02 | 配布は**自分の端末へ ADB で導入**する（無料。Google Play・限定配布のアカウントは使わない）。実際の会議の録音には、debuggable=false のリリースビルドを、利用者が保管する鍵で署名して導入する | CON-02・09、SEC-APP-03、SEC-KEY-02。COST-01 は不要 |
| UD-03 | 2026-12-02 | 対象は **Android スマートフォンだけ**。**minSdk 34（Android 14）**、targetSdk と compileSdk は 37（Android 17）。タブレット・大画面の折りたたみ端末・Wear OS・TV・Android Auto・ChromeOS は対象外 | CON-01・03、requirements.md §3.2 |
| UD-04 | 2026-12-02 | MVP は**録音の保存と、確定後の文字起こし**。AI 要約と手動ノートは Phase 2（iOS 版 UD-04 を継承） | 要件の表の「フェーズ」列 |
| UD-05 | 2026-12-02 | ライブラリは最新の安定版を使い、サードパーティー製品は無償のものに限る。費用が発生するものは必ずオーナーに確認する（iOS 版 UD-05 を継承） | CON-07・08、dependencies-and-costs.md |
| UD-06 | 2026-12-02 | テストとセキュリティは、初期の段階からシフトレフトで扱う（iOS 版 UD-06 を継承） | security-requirements.md・test-requirements.md |
| UD-07 | 2026-12-02 | 基本設計は **MVP の 7 文書**（architecture・recording・storage・transcription・ui・export・dev-environment）を先に作る。P2 の summary-and-notes.md は MVP の実装の後に作る（iOS 版 UD-07 を継承） | `02-basic-design/` |
| UD-08 | 2026-12-02 | 割り込み（OS による入力の停止・無音化）の後は、**同じ会議の続きとして自動で再開**し、中断の間は空白区間として記録する（iOS 版 UD-08 を継承。OQ-01 を解決） | FR-INT-01・02 |
| UD-09 | 2026-12-02 | 文字起こしは **OS 標準の端末内の音声認識（`SpeechRecognizer` の端末内認識）を第一候補**とする。使えない端末向けの代替（whisper.cpp・sherpa-onnx などの OSS）は基本設計で比較して決める。ML Kit GenAI は既定では採用しない（alpha・独自のライセンス・Google への診断データの送信。alpha の状態は [01-requirements/requirements.md](01-requirements/requirements.md) §11.3 で確認した。確認日 2026-12-02、出典 <https://developers.google.com/ml-kit/genai/speech-recognition/android>） | FR-STT-01・11、SEC-NET-06 |
| UD-10 | 2026-12-02 | iOS 版の文書体系と要件 ID の体系を継承し、**継承した要件は同じ ID を同じ意味で使う**。今回は**文書とルールだけ**を作り、Android Studio のプロジェクトは開発環境の基本設計・詳細設計の後（作業単位 1）に作る | 本リポジトリの全体 |
| UD-11 | 2026-12-06 | 保存データの保護（OQ-10）は、**MVP は CE ストレージだけ**で守り、Android Keystore の鍵によるアプリ独自の暗号化はしない。P2 でアプリのロックと合わせて再評価する（Android 12〜14 の Keystore の不具合で鍵を失い、録音を読めなくなる危険を避ける。requirements.md §11.10.2） | SEC-DAT-02・08、T-01、TST-DEV-03・10。OQ-10 を解決 |
| UD-12 | 2026-12-06 | サードパーティー製のキーボード（IME）への対策（OQ-14）は、**SEC-PLT-06 の①〜③**（IME の個人の学習の無効化・同梱でない IME の警告・残る危険の明記）とし、同梱でない IME での入力は拒まない | SEC-PLT-03・06、TST-SEC-10。OQ-14 を解決 |
| UD-13 | 2026-12-06 | EPL のライセンスの **JUnit 4・JUnit Jupiter・JaCoCo** を、テストと開発の道具に限って採用してよい（アプリに組み込まない）。使うものの最終の選択は開発環境の基本設計で行う | dependencies-and-costs.md §3.2・§3.3、test-requirements.md §1 |
| UD-14 | 2026-12-30 | 利用者の端末で **OS 標準の日本語のファイル認識が使えないと分かったら、代替エンジンを MVP に繰り上げる**。それまでは P2 のままとし、差し替えの接続点だけを用意する | FR-STT-11、OQ-05、[02-basic-design/transcription.md](02-basic-design/transcription.md) §3.5・§11 |
| UD-15 | 2026-12-30 | 認識サービスが録音のファイルを読めるかを確かめる間に、**対応しない認識サービスがマイクを短い時間開きうることを、説明と利用者の操作の後に限って認める**（SEC-PRV-02 の例外）。会議の音声は使わず、開いたことを検出したら直ちに中止し、結果を使わず、保存しない | FR-STT-01、SEC-PRV-02、TST-STT-11 |

継承しない iOS 版の UD:

- iOS 版 UD-09（SQLite を直接使う）: 技術の決定なので、Android では OQ-02 で改めて決める（2026-12-15 に、OS 同梱の SQLite を薄い自作のラッパーで使うことにした。[02-basic-design/storage.md](02-basic-design/storage.md) の BD-STO-01）。
- iOS 版 UD-10（詳細設計を実装より先にすべて作る）: 工程の決定なので、基本設計の後に改めて決める。
