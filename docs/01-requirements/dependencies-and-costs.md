# MinutesMobile Android 依存・ライセンス・費用の台帳

| 項目 | 内容 |
| --- | --- |
| 版 | 1.0（初版） |
| 作成日 | 2026-12-02 |
| 参照元 | iOS 版の台帳（別リポジトリ `Minutes-Mobile` の `docs/01-requirements/dependencies-and-costs.md`、main `30002494`、2026-12-01 時点） |
| 関連文書 | [requirements.md](requirements.md)・[security-requirements.md](security-requirements.md)・[test-requirements.md](test-requirements.md) |
| ID 規約 | [../README.md](../README.md) §3 |

**運用ルール（UD-05）**: 最新の安定版を使う。サードパーティー製品は無償のものに限る。**費用が発生するものは、オーナーの確認を得るまで採用しない。**

## 1. 費用が発生しうる項目（COST）

費用は調査時点の目安であり、採用の前に公式の情報で確かめる。オーナーが承認したら、状態を「承認（日付・範囲）」にし、[../README.md](../README.md) §5 に UD として記録する。

| ID | 項目 | 費用（調査時点の目安。要確認） | いつ必要か | 状態 |
| --- | --- | --- | --- | --- |
| COST-01 | Google Play Console の開発者アカウントの登録 | 25 米ドル（1 回。[requirements.md](requirements.md) §11.7） | Google Play で配布するとき | 不要（UD-02。ADB で自分の端末へ導入する）。限定配布のアカウントは無料（最大 50 台。2026-12-06 に確認。<https://support.google.com/android-developer-console/answer/16561738?hl=en>）だが、当面は使わない |
| COST-02 | GitHub Actions | 公開リポジトリの標準のランナーは無償。非公開のリポジトリでも、プランに含まれる毎月の利用の枠（GitHub Free は計算の利用 12 米ドル分・成果物の保存 500 MB・キャッシュはリポジトリごとに 10 GB）があり、課金されるのは枠を超えた分だけ（支払い方法がなければ、枠を使い切った時点で利用が止まる）。大きなランナーは公開リポジトリでも課金（2026-12-07 に確認。<https://docs.github.com/en/billing/concepts/product-billing/github-actions>） | CI をクラウドで動かすとき | 要確認（使うかは開発環境の基本設計で決める） |
| COST-03 | クラウドの端末での試験（Firebase Test Lab など） | 無料の枠を超えると課金 | 実機の試験を外部の端末で行うとき | 使用しない（要確認。会議のデータに当たる試験データを外へ出さない） |
| COST-04 | 有償の SDK・有償版（商用の音声認識の SDK など） | 製品による | — | 使用しない |
| COST-05 | 利用の条件が付いたモデルの重み（商用の制限・申請制・独自の利用規約） | 製品による | 代替エンジン（FR-STT-11）や端末内 LLM（FR-SUM-01）のモデルを選ぶとき | 要確認（採用の前に個別に確かめる） |
| COST-06 | 実機の試験に使う追加の端末・周辺機器（端末内 LLM に対応した機種・Bluetooth のヘッドセット（接続と切断の試験。TST-DEV-04）など） | 機器による | OQ-05・06・13 の確認と TST-DEV 群の試験 | 要確認 |
| COST-07 | Gradle の有償のサービス（Develocity・ビルドスキャン。ビルドの情報の外部への送信も伴う） | 製品による | — | 使用しない（SEC-SUP-07）。Android で追加 |

## 2. OS 標準の API（追加の依存なし）

Android のフレームワークと Java の標準 API は、アプリに追加の依存を足さずに使える。採否と使い方は基本設計で決める。

| API | 用途 | フェーズ | 注意点 |
| --- | --- | --- | --- |
| `AudioRecord`・`AudioManager`・`AudioDeviceCallback` | 録音・入力経路・無音化の検出 | MVP | 無音化の検出の API は確認した（[requirements.md](requirements.md) §11.10）。検出の方式は [recording.md](../02-basic-design/recording.md) の BD-REC-07（OQ-11 の結論） |
| `android.speech.SpeechRecognizer` | 端末内の音声認識 | MVP | 認識モデルは認識サービスが取得する（SEC-NET-03）。端末内で完結しない認識は使わない（SEC-NET-01） |
| `java.security.MessageDigest` | SHA-256 | MVP | — |
| `android.database.sqlite` | OS 同梱の SQLite | MVP | 薄い自作のラッパーで使う（OQ-02 の結論。[storage.md](../02-basic-design/storage.md) の BD-STO-01）。ジャーナルと同期の強さと、壊れた DB の扱いを開くときに指定する（BD-STO-12） |
| `java.util.zip` | ZIP と CRC-32 | MVP | 書き出し（FR-EXP-01） |
| `org.json` | フレームワーク同梱の JSON | MVP | 依存を足さずに `meeting.json`・ハッシュの記録・未保存の記録を読み書きできる候補（採否は storage.md の詳細設計） |
| `Service`・`NotificationManager` | フォアグラウンドサービス・常駐通知・Live Updates | MVP | OQ-04 |
| `PowerManager`・`ActivityManager.isBackgroundRestricted()` | 温度の状態・省電力モード・バッテリー最適化と背面の制限の状態 | MVP | FR-STT-13、FR-INT-08（[recording.md](../02-basic-design/recording.md) の BD-REC-14） |
| `StorageManager`・`StatFs` | 空き容量 | MVP | 開始の前は `getAllocatableBytes()`、録音中は `StatFs`（OQ-08 の結論。storage.md の BD-STO-06） |
| `android.system.Os`・`OsConstants` | ファイルの同期・rename・リンクと、失敗の errno | MVP | 小さなファイルと Chunk の原子的な書き込み（storage.md の BD-STO-09）。ファイルの port の実装の中だけで使う |
| `ClipboardManager` | コピー | MVP | コピーの型の中だけで使う（SEC-PLT-01） |
| `android.app.ApplicationExitInfo` | 前回のプロセスの終了理由 | MVP | FR-RCV-05 |
| フォアグラウンドサービス（`mediaProcessing`・`dataSync`） | 文字起こしの背面の実行 | MVP | OQ-03 の結論（[transcription.md](../02-basic-design/transcription.md) の BD-STT-10）。`JobScheduler` は使わない |
| `android.hardware.biometrics.BiometricPrompt` | アプリのロック | P2 | SEC-APP-02 |
| `android.speech.tts.TextToSpeech` | 試験用の合成音声 | MVP（試験） | TST-GEN-08 |

Android SDK と Android Studio は無償だが、独自の利用条件（SDK の利用許諾。Android Software Development Kit License Agreement）に同意して使う。SDK の利用許諾は、§3.1 で使用料のない（royalty-free）利用を許し、§3.2 で用途を Android の互換の実装に向けたアプリの開発に限る。Android Studio の取得のページも、取得の前に同じ利用許諾への同意を求める（取得のページの利用許諾は 2026-04-28 付けで、利用許諾のページの 2021-07-27 付けのものとは文言が一部異なる）。2026-12-12 に確認した（<https://developer.android.com/studio/terms>、<https://developer.android.com/studio>）。開発の前提であり、アプリに組み込む依存ではない。

## 3. ライブラリと開発ツールの台帳

- 版は、2026-12-02 に公式のリリース（GitHub の Releases の最新の安定版）で確認した。Android Gradle Plugin と AndroidX は、2026-12-06 に Google の Maven（`maven-metadata.xml` の、接尾辞のない最新の版）で確認した。確認できなかったものは「要確認」とし、開発環境の基本設計の着手時に確かめる。3 か月以上経ったら確かめ直す。
- ライセンスは、リポジトリの LICENSE と GitHub のライセンスの判定で確認した。
- 状態は「候補」（採否は基本設計）・「採用」・「不採用」・「オーナー確認待ち」のいずれかとする。
- 「費用」「通信」「保守の状況」の列には、§4 の手順 2・4・6 で確かめた結果と確認日を書く（SEC-SUP-02）。行を足すときは 3 つとも書く。「費用」は、無償で COST を起票しないものも「無償（確認日）」と書き、費用が発生しうるものは COST の ID を書く。「未確認」の行は、確かめて記録するまで状態を「採用」にしない（2026-12-06 の時点の行はすべて未確認で、採用の前に確かめる）。
- §3.1〜3.3 の依存は、アプリに組み込むものに限らず、テストだけで使うもの・開発ツールも、採用するときに許可リスト（`tools/dependency-allowlist.json`）に記録する（§4 の手順 7）。モデルも、採用するときに §3 に行を足し、許可リストに記録する。

### 3.1 アプリに組み込む公式の言語・ライブラリ

アプリに組み込む依存として、この台帳と許可リスト（`tools/dependency-allowlist.json`。作業単位 1 で作る）で管理し、最小限にする。

| 製品 | 用途 | ライセンス | 調査時点の版（確認日） | 組み込み方 | フェーズ | 費用（§4 の手順 2） | 通信（§4 の手順 4） | 保守の状況（§4 の手順 6） | 状態 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Kotlin の標準ライブラリ | 言語の標準ライブラリ | Apache-2.0 | 2.4.21（2026-12-02） | Gradle の依存 | MVP | 未確認 | 未確認 | 未確認 | 候補（CON-04） |
| kotlinx-coroutines | 非同期の処理 | Apache-2.0 | 1.11.0（2026-12-02） | Gradle の依存 | MVP | 未確認 | 未確認 | 未確認 | 候補 |
| AndroidX（core・activity・lifecycle・Compose の UI と Material 3 など） | 画面・ライフサイクル | Apache-2.0 | core-ktx 1.19.1、activity-compose 1.13.0、lifecycle 2.11.1、Compose BOM 2026.12.00（ui 1.13.1・material3 1.5.0）、work-runtime-ktx 2.12.0、room-runtime 2.8.5（2026-12-06。WorkManager と Room は採用しない。§3.5）。ui 1.13.1 は compileSdk 37.1 以上を求める（AAR の `aar-metadata.properties` の `minCompileSdk=37`・`minCompileMinorSdk=1`。material3 1.5.0 は 37 以上。2026-12-12 に確認） | Gradle の依存 | MVP | 未確認 | 未確認 | 未確認 | 候補（採否は基本設計。Room は OQ-02、WorkManager は OQ-03 で不採用。Compose BOM 2026.12.00 の ui 1.13.1 は compileSdk 37.1 以上を求め、CON-01 と [CLAUDE.md](../../CLAUDE.md) §4 の compileSdk 37 と食い違う（開発機の SDK Platform も 37.0。[requirements.md](requirements.md) §11.10.1）。採用の前に基本設計で解消する） |
| AndroidX biometric | アプリのロック | Apache-2.0 | 1.4.0（2026-12-06） | Gradle の依存 | P2 | 未確認 | 未確認 | 未確認 | 候補 |

### 3.2 開発ツール（アプリに組み込まない）

| 製品 | 用途 | ライセンス | 調査時点の版（確認日） | 組み込み方 | フェーズ | 費用（§4 の手順 2） | 通信（§4 の手順 4） | 保守の状況（§4 の手順 6） | 状態 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Gradle | ビルド | Apache-2.0 | 9.9.3（2026-12-02） | Gradle wrapper（`distributionSha256Sum` を設定する。SEC-SUP-01） | MVP | 未確認 | 未確認 | 未確認 | 候補 |
| Android Gradle Plugin | Android のビルド | Apache-2.0 | 9.5.3（2026-12-06。Gradle 9.6.0 以上・JDK 17 以上、API 37 まで対応。[requirements.md](requirements.md) §11.10.1） | Gradle のプラグイン | MVP | 未確認 | 未確認 | 未確認 | 候補 |
| Kotlin のコンパイラーと Gradle のプラグイン | コンパイル | Apache-2.0 | 2.4.21（2026-12-02） | Gradle のプラグイン | MVP | 未確認 | 未確認 | 未確認 | 候補 |
| Android Lint | 静的解析 | Apache-2.0 | Android Gradle Plugin に同梱 | Android Gradle Plugin | MVP | 未確認 | 未確認 | 未確認 | 候補 |
| detekt | 静的解析（[security-requirements.md](security-requirements.md) §10.1） | Apache-2.0 | 1.23.8（2026-12-02。Kotlin 2.4 への対応は要確認） | Gradle のプラグインか単体のバイナリ | MVP | 未確認 | 未確認 | 未確認 | 候補 |
| ktlint | 整形 | MIT | 1.8.0（2026-12-02） | 単体のバイナリか Gradle のプラグイン | MVP | 未確認 | 未確認 | 未確認 | 候補（ktfmt と比べて決める） |
| ktfmt | 整形 | Apache-2.0 | 0.65.1（2026-12-02） | 単体のバイナリか Gradle のプラグイン | MVP | 未確認 | 未確認 | 未確認 | 候補（ktlint と比べて決める） |
| gitleaks | 秘密情報の検出（SEC-SUP-03） | MIT | 8.30.1（2026-12-02） | 単体のバイナリ（`tools/versions` で版と SHA-256 を管理）。GitHub Action（v2 以降）は独自の利用条件のため使わない | MVP | 未確認 | 未確認 | 未確認 | 候補 |
| Kover | カバレッジ（TST-CI-07） | Apache-2.0 | 0.9.11（2026-12-02） | Gradle のプラグイン | MVP | 未確認 | 未確認 | 未確認 | 候補（JaCoCo と比べて決める） |
| JaCoCo | カバレッジ（TST-CI-07） | EPL-2.0 | 0.8.16（2026-12-02） | Gradle のプラグイン | MVP | 未確認 | 未確認 | 未確認 | 候補（EPL はオーナー承認済み。UD-13。Kover と比べて決める） |

### 3.3 テストだけで使う依存（アプリに組み込まない）

| 製品 | 用途 | ライセンス | 調査時点の版（確認日） | 組み込み方 | フェーズ | 費用（§4 の手順 2） | 通信（§4 の手順 4） | 保守の状況（§4 の手順 6） | 状態 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| JUnit 4 | 単体テスト。端末上のテスト（AndroidX Test）で事実上必要 | EPL-1.0 | 4.13.2（2026-12-02） | テストの依存 | MVP | 未確認 | 未確認 | 未確認 | 候補（EPL はオーナー承認済み。UD-13） |
| JUnit Jupiter（JUnit 5 以降。現在の系列は JUnit 6） | JVM の単体テスト | EPL-2.0 | 6.1.3（2026-12-02） | テストの依存 | MVP | 未確認 | 未確認 | 未確認 | 候補（EPL はオーナー承認済み。UD-13。JUnit 4 との使い分けは開発環境の基本設計） |
| kotlinx-coroutines-test | 仮想時間での試験（TST-GEN-01） | Apache-2.0 | 1.11.0（2026-12-02。kotlinx-coroutines と同じ版） | テストの依存 | MVP | 未確認 | 未確認 | 未確認 | 候補 |
| Robolectric | JVM 上での Android の API の試験 | MIT。一部のファイル（主に Android のソースを写したもの）は Apache-2.0（LICENSE による。Maven の POM には MIT だけが書かれている。2026-12-12 に確認。<https://github.com/robolectric/robolectric/blob/master/LICENSE>）。採用の前に、手順 3 で Apache-2.0 のファイルの NOTICE と帰属の表示の要否を確かめる | 4.18.1（2026-12-02） | テストの依存 | MVP | 未確認 | 未確認 | 未確認 | 候補 |
| AndroidX Test・Compose UI Test・UI Automator・Jetpack Benchmark | 端末上のテスト・画面の試験・性能の計測 | Apache-2.0 | AndroidX Test の runner・core・rules 1.7.0、ext-junit 1.3.0、Compose UI Test 1.13.1、UI Automator 2.4.1、Benchmark 1.5.0（2026-12-06） | テストの依存 | MVP | 未確認 | 未確認 | 未確認 | 候補 |

### 3.4 候補（P2 以降。採用の前に §4 を通す）

| 製品 | 用途 | ライセンス | 調査時点の版（確認日） | 組み込み方 | フェーズ | 費用（§4 の手順 2） | 通信（§4 の手順 4） | 保守の状況（§4 の手順 6） | 状態 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| whisper.cpp | 文字起こしの代替エンジン（FR-STT-11） | MIT。Whisper のモデルの重みも MIT（2026-12-30 に確認。§3.6） | 1.9.6（2026-12-02） | ネイティブのライブラリ（NDK） | P2（OS 標準の認識が使えなければ MVP。UD-14） | 未確認 | 未確認 | 未確認 | 候補 |
| sherpa-onnx | 文字起こしの代替エンジン（FR-STT-11） | Apache-2.0。日本語のモデルの例の ReazonSpeech-k2-v2 も Apache-2.0。SenseVoiceSmall は独自のライセンスなので、オーナーの確認なしには使わない（COST-05。2026-12-30 に確認。§3.6） | 2.0.3（2026-12-02） | ネイティブのライブラリ（NDK）と Kotlin の API | P2（OS 標準の認識が使えなければ MVP。UD-14） | 未確認 | 未確認 | 未確認 | 候補 |
| llama.cpp | 端末内 LLM のランタイム（FR-SUM-01） | MIT（モデルのライセンスは別に確かめる。COST-05） | 1.1.0（2026-12-02） | ネイティブのライブラリ（NDK） | P2 | 未確認 | 未確認 | 未確認 | 候補（OQ-06） |

### 3.5 採用しないもの

| 製品 | 理由 |
| --- | --- |
| ML Kit（GenAI の音声認識・要約を含む） | 診断と利用の分析のデータを Google へ送る。独自のライセンス。音声認識は alpha（UD-09、SEC-NET-06、[requirements.md](requirements.md) §11.3）。P2 の要約での扱いは OQ-06 でオーナーが判断する |
| Firebase の解析・クラッシュ報告（Analytics・Crashlytics など） | 通信を伴う（SEC-NET-06、SEC-LOG-05） |
| クラウドの音声認識・LLM の API（Gemini API・Firebase AI Logic・Vertex AI など） | 会議のデータを端末の外へ送る（SEC-NET-01・02） |
| Gradle のビルドスキャン・Develocity | 費用とビルドの情報の外部への送信（COST-07、SEC-SUP-07） |
| 通信のライブラリ（OkHttp・Ktor の client・Retrofit） | INTERNET 権限を持たない（SEC-NET-01） |
| AndroidX WorkManager | ライブラリのマニフェストが、SEC-NET-01 で禁じた ACCESS_NETWORK_STATE を加える。長い実行には結局フォアグラウンドサービスが要る（OQ-03。[transcription.md](../02-basic-design/transcription.md) の BD-STT-10） |
| AndroidX Room・androidx.sqlite のドライバ | OQ-02 で、OS 同梱の SQLite を薄い自作のラッパーで使うことにした（2026-12-15 にオーナーが選んだ。[storage.md](../02-basic-design/storage.md) の BD-STO-01）。Room はコードの生成（KSP）と依存の追加が要る |

### 3.6 版の出典

次は 2026-12-02 に確認した。

- Kotlin: <https://github.com/JetBrains/kotlin/releases>
- kotlinx-coroutines: <https://github.com/Kotlin/kotlinx.coroutines/releases>
- Gradle: <https://github.com/gradle/gradle/releases>
- detekt: <https://github.com/detekt/detekt/releases>
- ktlint: <https://github.com/ktlint/ktlint/releases>
- ktfmt: <https://github.com/Kotlin/ktfmt/releases>
- gitleaks: <https://github.com/gitleaks/gitleaks/releases>
- Kover: <https://github.com/Kotlin/kotlinx-kover/releases>
- JaCoCo: <https://github.com/jacoco/jacoco/releases>
- JUnit 4: <https://github.com/junit-team/junit4/releases>
- JUnit Jupiter: <https://github.com/junit-team/junit-framework/releases>
- Robolectric: <https://github.com/robolectric/robolectric/releases>
- whisper.cpp: <https://github.com/ggml-org/whisper.cpp/releases>
- sherpa-onnx: <https://github.com/k2-fsa/sherpa-onnx/releases>
- llama.cpp: <https://github.com/ggml-org/llama.cpp/releases>

次は 2026-12-30 に確認した（代替エンジンのモデルのライセンスと、WorkManager のマニフェスト）。

- Whisper（コードとモデルの重み）: <https://github.com/openai/whisper>
- whisper.cpp のモデルの大きさと入手元: <https://github.com/ggml-org/whisper.cpp/blob/master/models/README.md>
- ReazonSpeech-k2-v2: <https://huggingface.co/reazon-research/reazonspeech-k2-v2>
- SenseVoiceSmall: <https://huggingface.co/FunAudioLLM/SenseVoiceSmall>
- WorkManager のマニフェスト: <https://github.com/androidx/androidx/blob/androidx-main/work/work-runtime/src/main/AndroidManifest.xml>

次は 2026-12-06 に確認した。

- Android Gradle Plugin: <https://dl.google.com/android/maven2/com/android/tools/build/gradle/maven-metadata.xml>、<https://developer.android.com/build/releases/gradle-plugin>
- AndroidX: Google の Maven の各ライブラリの `maven-metadata.xml`
  - core-ktx: <https://dl.google.com/android/maven2/androidx/core/core-ktx/maven-metadata.xml>
  - activity-compose: <https://dl.google.com/android/maven2/androidx/activity/activity-compose/maven-metadata.xml>
  - lifecycle（lifecycle-runtime-ktx）: <https://dl.google.com/android/maven2/androidx/lifecycle/lifecycle-runtime-ktx/maven-metadata.xml>
  - Compose BOM: <https://dl.google.com/android/maven2/androidx/compose/compose-bom/maven-metadata.xml>
  - Compose の ui: <https://dl.google.com/android/maven2/androidx/compose/ui/ui/maven-metadata.xml>
  - Material 3: <https://dl.google.com/android/maven2/androidx/compose/material3/material3/maven-metadata.xml>
  - work-runtime-ktx: <https://dl.google.com/android/maven2/androidx/work/work-runtime-ktx/maven-metadata.xml>
  - room-runtime: <https://dl.google.com/android/maven2/androidx/room/room-runtime/maven-metadata.xml>
  - biometric: <https://dl.google.com/android/maven2/androidx/biometric/biometric/maven-metadata.xml>
  - AndroidX Test の runner・core・rules: <https://dl.google.com/android/maven2/androidx/test/runner/maven-metadata.xml>、<https://dl.google.com/android/maven2/androidx/test/core/maven-metadata.xml>、<https://dl.google.com/android/maven2/androidx/test/rules/maven-metadata.xml>
  - AndroidX Test の ext-junit: <https://dl.google.com/android/maven2/androidx/test/ext/junit/maven-metadata.xml>
  - Compose UI Test（ui-test-junit4）: <https://dl.google.com/android/maven2/androidx/compose/ui/ui-test-junit4/maven-metadata.xml>
  - UI Automator: <https://dl.google.com/android/maven2/androidx/test/uiautomator/uiautomator/maven-metadata.xml>
  - Benchmark（benchmark-junit4・benchmark-macro-junit4）: <https://dl.google.com/android/maven2/androidx/benchmark/benchmark-junit4/maven-metadata.xml>、<https://dl.google.com/android/maven2/androidx/benchmark/benchmark-macro-junit4/maven-metadata.xml>

次は 2026-12-12 に確認した（AAR の中の `META-INF/com/android/build/gradle/aar-metadata.properties`）。

- Compose の ui 1.13.1 の compileSdk の下限: <https://dl.google.com/android/maven2/androidx/compose/ui/ui-android/1.13.1/ui-android-1.13.1.aar>
- Material 3 1.5.0 の compileSdk の下限: <https://dl.google.com/android/maven2/androidx/compose/material3/material3-android/1.5.0/material3-android-1.5.0.aar>

## 4. 依存を追加するときの手順

依存（アプリに組み込むもの・開発ツール・テストだけで使うもの・モデル）を足すときは、次の 7 つの手順をすべて踏む。**1 つでも満たさなければ採用しない（またはオーナーに確認する）。** 版を上げるときも同じ手順をとり、無償から有償へ、または独自のライセンスへの変更がないかを確かめる。

1. **必要性**: OS 標準の API（§2）で代わりにならないか（NFR-MNT-03）。
2. **費用**: 無償か。有償版・課金・利用者数の上限がないか。あれば §1 に COST を起票し、オーナーに確認する。
3. **ライセンス**: MIT・Apache-2.0・BSD 系か。ほか（GPL 系・EPL・独自のライセンス・モデルの利用規約）はオーナーに確認する。LICENSE を直接読み、同梱のコードと**間接的な依存（ロックファイルに現れるすべて）**も同じ基準で確かめる。Apache-2.0 の NOTICE と、アプリ内での帰属の表示の要否を記録する。
4. **通信**: 解析・テレメトリ・自動の更新・モデルの自動の取得を含め、外部へ通信しないか。手順 3 と同じく、同梱のコードと**間接的な依存（ロックファイルに現れるすべて）**も確かめる。解析・広告・クラッシュ報告など通信を伴う SDK と、診断データを送る SDK（ML Kit を含む）は、間接的な依存として入るものも含めて採用せず、例外はオーナーの承認を要する（SEC-NET-06）。通信する場合は SEC-NET-04 に従い、INTERNET 権限を足すことはオーナーに確認する。
5. **最新の安定版と版の固定**: 公式のリリースで最新の安定版を確かめ、確認日を記録する。Gradle で取得する依存は、アプリに組み込むものもテストだけで使うもの（JUnit 4 など）も、バージョンカタログ・ロックファイル・依存の検証メタデータをコミットする（SEC-SUP-01）。開発ツールは、版・取得元・SHA-256 を §3 と `tools/versions` に記録し、導入のスクリプトは一致したときだけ展開し、検査は版を照合する。採用した開発ツールの版を変えるときは、台帳と `tools/versions` を同じ PR で直す。モデルは、版・取得元・SHA-256 を記録し、ハッシュを検証してから使う。
6. **保守の状況**: 直近の更新・未対応の脆弱性・最新の Android と Kotlin への対応を確かめる。
7. **記録**: §3 に 1 行足し（手順 2 の費用・手順 4 の通信・手順 6 の保守の状況の結果と確認日を、それぞれの列に必ず書く。費用は、無償で COST を起票しないものも書く）、PR の説明にも書く。依存（アプリに組み込むもの・テストだけで使うもの・開発ツール・モデル）は、同じ PR で許可リスト（`tools/dependency-allowlist.json`。項目: 識別子・取得元・版・ライセンス・承認日・台帳の行。モデルは手順 5 の SHA-256 も）に足す。承認日には、手順 2〜4 でオーナーの確認が要ったもの（費用・MIT・Apache-2.0・BSD 系の外のライセンス・通信）について、オーナーが承認した日（UD の日付）を書く。確認が要らなかったもの（無償・MIT・Apache-2.0・BSD 系・通信なし）は承認日を省き、手順 1〜6 を確かめた日は台帳の各列の確認日に書く。**採用した依存（モデルを含む）に関わる変更（採用・版の変更・ライセンスや承認の変更・廃止）は、台帳と許可リストを同じ PR で直し、一方だけを直した PR は統合しない。** 許可リストに項目のない採用の前の候補（状態が「候補」「オーナー確認待ち」のもの）は、調査の結果（版・ライセンス・確認日など）を直すだけなら、台帳だけを直す PR でよい。
