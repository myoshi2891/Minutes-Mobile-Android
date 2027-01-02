# MinutesMobile Android セキュリティ・プライバシー要件

| 項目 | 内容 |
| --- | --- |
| 版 | 1.0（初版） |
| 作成日 | 2026-12-02 |
| 基準 | OWASP MASVS v2・MASTG（§11 に対応表。分類の名前は、基本設計の着手時（2026-12-06）に最新の v2.1.0 と一致することを確かめた。[requirements.md](requirements.md) §11.10.2） |
| 参照元 | iOS 版のセキュリティ要件（別リポジトリ `Minutes-Mobile` の `docs/01-requirements/security-requirements.md`、main `30002494`、2026-12-01 時点）、Minutes P1 §1・§4.4 |
| 関連文書 | [requirements.md](requirements.md)・[test-requirements.md](test-requirements.md)・[dependencies-and-costs.md](dependencies-and-costs.md) |
| ID 規約 | [../README.md](../README.md) §3 |

セキュリティとプライバシーを要件定義の段階から扱う（シフトレフト。UD-06）。各要件には、どの工程で作り込み、どの工程で検証するかを付ける（§2）。

iOS 版の SEC の ID を同じ意味で継承し（UD-10）、Android で読み替えが要るものは読み替えを書く。Android 固有の要件は各群の末尾に追番する（SEC-APP-03〜05・SEC-PLT-08・SEC-KEY-02・SEC-SUP-07）。

表の列の書き方:

- フェーズ: MVP・P2・P3（[requirements.md](requirements.md) §3.1）。
- 作り込み / 検証: 「作り込む工程 / 検証の方法（試験 ID）」。試験 ID は [test-requirements.md](test-requirements.md) に定義する。静的解析の規則の名前は §10.1。
- MASVS: OWASP MASVS v2 の分類（`MASVS-` を省き、読点で区切る）。§11 の対応表はこの列から作る。

## 1. 守る対象とリスク

### 1.1 データの分類

| 分類 | 対象 | 機密度 | 扱い |
| --- | --- | --- | --- |
| D1 | 録音の音声（Chunk・書きかけの一時ファイル・隔離したファイル・メモリ上の未保存の Chunk・書き出し用のアーカイブ） | 極秘 | 端末の外へ出さない（例外: 利用者の明示の操作による書き出し。共有シートなどで他のアプリ・他の端末へ渡すことを含む。SEC-DAT-06、FR-EXP 群）。ログ・通知・ロック中に見える表示に出さない |
| D2 | 文字起こし・AI 議事録・手動ノート | 極秘 | D1 と同じ |
| D3 | 会議のメタデータ（タイトル・日時・長さ・入力経路の種別・停止理由・欠落の記録） | 機密 | D1 と同じ。ロック中に見える表示の例外は下記の 1 つだけ |
| D4 | 設定値（確定後の自動文字起こしのオン・オフなど） | 内部 | 機微な情報を含めない（SEC-DAT-07） |
| D5 | ログ・診断情報（logcat・前回のプロセスの終了理由の記録） | 内部 | D1〜D3 を一切含めない（SEC-LOG 群） |

**ロック中に見える表示の例外は 1 つだけ**: 録音中（中断中を含む）の経過時間は、ロック中に見える表示（常駐通知・Live Updates）に出してよい（SEC-PLT-07、NFR-UX-03）。経過時間から録音の開始時刻をおおよそ推定できることは許容する。

### 1.2 脅威と対策

| ID | 脅威 | 主な対策 |
| --- | --- | --- |
| T-01 | 端末の紛失・盗難 | CE ストレージ（SEC-DAT-01・02。MVP はアプリ独自の暗号化をしない。UD-11）、アプリのロック（SEC-APP-02）、P2 での暗号化の再評価（SEC-DAT-08） |
| T-02 | クラウドのバックアップ・端末間の移行・ADB のバックアップで端末の外へ出る | SEC-DAT-03 |
| T-03 | アプリ自身の誤った通信（依存のライブラリや将来の変更によるものを含む） | INTERNET 権限を宣言しない（SEC-NET-01）、SEC-NET 群、SEC-SUP 群 |
| T-04 | OS の機能を通じた流出（クラウドの LLM、クリップボードの同期、キーボードの学習と同期、アシスタントによる画面の読み取り、Content Capture、自動入力） | SEC-NET-02、SEC-PLT 群 |
| T-05 | ログ（logcat・バグレポート）と、最近の画面のサムネイルからの流出 | SEC-LOG 群、SEC-APP-01 |
| T-06 | 同意のない録音、録音中であることが分からない | FR-CNS-01、SEC-PRV-02、NFR-UX-03 |
| T-07 | 改ざん・破損に気づかない | SEC-INT 群 |
| T-08 | 文字起こしに含まれる指示による AI の誤動作（プロンプトインジェクション） | SEC-AI 群 |
| T-09 | 入力の値によるパスの操作 | SEC-INP 群 |
| T-10 | 悪意のあるライブラリ、有償・制限付きのライセンス | SEC-SUP 群 |
| T-11 | 秘密情報（署名の鍵・将来のトークン）がソースに残る | SEC-SUP-03、SEC-KEY-01・02 |
| T-12 | 削除したはずのデータが残る | SEC-DAT-05 |
| T-13 | 同じ端末の他のアプリ（公開したコンポーネントや Intent の悪用、重ね表示によるタップジャッキング、アクセシビリティや通知へのアクセスを持つアプリによる読み取り）。Android で追加 | SEC-APP-04・05、SEC-PLT-07・08 |
| T-14 | デバッグできるビルドと ADB（`run-as` によるアプリ内のデータの読み出し）。Android で追加 | SEC-APP-03、SEC-DAT-03 |

## 2. シフトレフトの工程表

| 工程 | 必ず行う作業 | 成果物 |
| --- | --- | --- |
| 要件定義 | データの分類・脅威の洗い出し・MASVS との対応付け | 本書 |
| 基本設計 | 信頼の境界（アプリ内・OS・端末の外）を書いたデータフロー図、機能ごとの脅威の見直し、SEC の ID との対応付け。各基本設計書・詳細設計書は、この行を満たしてからレビューに出す | 各基本設計書の「セキュリティ」節 |
| 詳細設計 | 保存データの保護・Keystore・ログ・入力の検証の規則を、コードの単位で確定する | 各詳細設計書 |
| 実装 | §10.1 の禁止事項を守り、§10.2 のチェックリストを PR ごとに確かめる | PR の説明 |
| CI | 秘密情報・ライセンス・通信の禁止・静的解析・マージ後のマニフェストを検査する（[test-requirements.md](test-requirements.md) §4） | 検査の結果 |
| 実機試験 | 通信ゼロ・ロック中の録音・バックアップからの除外・実データ用のビルドがデバッグできないことを確かめる | 試験記録（`docs/04-test-records/`） |
| リリース前（実データを入れるビルドを端末へ導入する前） | すべての SEC の ID の結果を確かめる。満たしていないものは、オーナーの承認を得て記録する | 試験記録と PROGRESS.md |

## 3. 通信（NET）

| ID | 要件 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- |
| SEC-NET-01 | D1〜D5（§1.1）を、アプリ自身の通信で端末の外へ送らない。利用者の明示の操作による書き出し（SEC-DAT-06。共有シート・ストレージ アクセス フレームワークで D1〜D3 を他のアプリ・ファイルへ渡すこと）は、アプリ自身は通信しないため、この禁止の例外とする（以下の権限と通信の API の禁止は書き出しにも適用する）。マージ後のマニフェストに INTERNET 権限と、通信に関わる権限（ACCESS_NETWORK_STATE・ACCESS_WIFI_STATE など）を含めない。通信の API（`java.net` のソケットと URL 接続、`HttpURLConnection`、OkHttp・Ktor・Retrofit、`DownloadManager`、WebView）を使わない。例外は SEC-NET-03・04 だけとする | MVP | 実装 / CI（TST-SEC-01・03）、実機（TST-SEC-02、TST-DEV-07） | NETWORK、PRIVACY |
| SEC-NET-02 | 要約は端末内のモデルだけで行う。Gemini API・Firebase AI Logic・Vertex AI・クラウドへ切り替わるハイブリッド推論を使わない。使うモデルの指定は 1 か所に集め、レビューと静的解析（no_private_cloud_model）で確かめる | P2 | P2 の基本設計・実装 / 単体・レビュー（TST-SUM-05）、静的解析（TST-CI-03） | PRIVACY |
| SEC-NET-03 | 認識サービス（OS 側）による認識モデルの取得は、アプリの通信ではなく OS の通信として例外とする。利用者の明示の操作でだけ始め、始める前に説明する（FR-STT-07）。アプリから会議のデータを渡さない | MVP | 基本設計（文字起こし）・実装 / UI（説明の表示）、実機（TST-SEC-02。認識サービス側の通信として別に記録する） | PRIVACY |
| SEC-NET-04 | 代替エンジン（FR-STT-11）のモデルは、利用者が端末の外で入手したファイルを取り込む方式（ストレージ アクセス フレームワーク。INTERNET 権限は要らない）を優先し、SHA-256 を検証してから使う。アプリ自身が取得する場合は、①既定はオフ ②接続先を許可リストで限り、リダイレクト先も確かめる ③送るのはモデルの名前だけ ④ハッシュを検証してから使う ⑤通信のコードは 1 つの型に集める、をすべて満たす。INTERNET 権限を足すことはオーナーの確認を要する | P2 | P2 の基本設計・実装 / 単体（ハッシュの検証）、CI（TST-SEC-01 の許可リスト）、実機（TST-SEC-02。承認した取得の通信を別に記録する）、レビュー | NETWORK |
| SEC-NET-05 | 将来 INTERNET 権限を足したときの多層防御として、`android:usesCleartextTraffic="false"` を明示し、平文の通信や利用者が追加した CA を許す Network Security Config を置かない（iOS 版の ATS の例外の禁止の読み替え） | MVP | 実装 / CI（TST-SEC-03） | NETWORK |
| SEC-NET-06 | 解析・広告・クラッシュ報告など通信を伴う SDK（Firebase Analytics・Crashlytics など）と、診断データを送る SDK（ML Kit を含む）を、間接的な依存も含めて組み込まない。例外はオーナーの承認を要する（UD-09） | MVP | 依存の追加時（[dependencies-and-costs.md](dependencies-and-costs.md) §4） / CI（TST-CI-05 の依存の一覧） | PRIVACY、CODE |

## 4. データの保存（DAT）

| ID | 要件 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- |
| SEC-DAT-01 | 保存先は、録音中・ロック中も書き込めるアプリ専用の内部ストレージ（CE ストレージ。端末の初回のロック解除の後は、ロック中も読み書きできる）とする。端末保護ストレージ（DE）と Direct Boot は使わない | MVP | 基本設計（保存）・実装 / 実機（TST-DEV-03・10） | STORAGE |
| SEC-DAT-02 | iOS 版は確定した会議を、ロック中は読めない強い保護へ移す。Android にはファイルごとの保護クラスがない。OQ-10 の結論（UD-11）により、MVP は確定した会議も CE ストレージ（SEC-DAT-01）で守り、Android Keystore の鍵によるアプリ独自の暗号化はしない（Android 12〜14 の Keystore の不具合で鍵を失い、録音を読めなくなる危険を避ける。[requirements.md](requirements.md) §11.10.2）。端末の初回のロック解除の後は、ロック中もアプリのデータを読めることを残る危険とし、P2 で再評価する（SEC-DAT-08） | MVP | 基本設計（保存。UD-11） / 実機（TST-DEV-03・10） | STORAGE |
| SEC-DAT-03 | `android:allowBackup="false"` と `android:dataExtractionRules`（`<cloud-backup>` と `<device-transfer>` の両方ですべて除外する）で、Google のバックアップと端末間の移行から除外し、そのことを設定画面に表示する（FR-SET-03）。アンインストールと「ストレージを消去」で録音と手動ノートがすべて失われ、残すには書き出すしかないことを、初回の説明（FR-CNS-03）と設定画面で明示する。保存のルートを作る処理は 1 か所（保存ルートの型）に集める | MVP | 実装 / CI（TST-SEC-03・04）、実機（TST-DEV-08） | STORAGE、PRIVACY |
| SEC-DAT-04 | 外部ストレージ・共有ストレージ（`getExternalFilesDir()`・`Environment.getExternalStorage*`・`MediaStore`）を使わない。ContentProvider を公開しない（書き出しに使う `FileProvider` は `exported="false"` とし、一時的な URI の権限だけを渡す）。`requestLegacyExternalStorage` を使わない | MVP | 実装 / 静的解析（no_documents_directory）、CI（TST-SEC-03） | STORAGE |
| SEC-DAT-05 | 会議の削除では、Chunk・一時ファイル・隔離したファイル・文字起こし・要約・ノート・メタデータ・書き出し用の一時ファイルをすべて削除し、予約済みのジョブと通知も取り消す（FR-MTG-03） | MVP | 詳細設計・実装 / 結合（TST-SEC-05） | STORAGE |
| SEC-DAT-06 | 書き出しは利用者の明示の操作でだけ行う（FR-EXP-03 の表示を伴う）。共有の完了は確実には受け取れないため（OQ-07）、書き出し用の一時ファイルは書き出しの直後には消さず、作成から保持期間（受け取り側が開き終えるのに足りる長さ。値は基本設計で決める）を過ぎたら期限切れとして削除する。削除は起動時と書き出しのときに加えて、保持期間の満了の後に、再起動や次の書き出しを待たずに走る契機でも行う（契機の方式は基本設計で決める。OQ-07）。どの契機でも期限切れのものだけを消す（期限内のものは残す）。作成の時刻は注入した時計で記録する。会議の削除では期限によらず消す（SEC-DAT-05） | MVP | 基本設計（書き出し）・実装 / 結合、静的解析（no_share_link） | STORAGE、PLATFORM |
| SEC-DAT-07 | SharedPreferences・DataStore に D1〜D3 と秘密情報を保存しない。使えるのは、設定を扱う型の中で許可した鍵だけとする | MVP | 実装 / 静的解析（no_direct_user_defaults）、レビュー | STORAGE |
| SEC-DAT-08 | アプリ独自の暗号化は、OQ-10 の結論（UD-11。MVP はしない）を、P2 でアプリのロック（SEC-APP-02）と合わせて評価し直す。採る場合は Keystore の不具合が直った Android 15 以上に限ることを検討する（[requirements.md](requirements.md) §11.10.2） | P2 | P2 の基本設計 / P2 の基本設計で定める | CRYPTO |

## 5. ログ・診断（LOG）

| ID | 要件 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- |
| SEC-LOG-01 | ログは 1 つのログの型（型付きの事象だけを受け取る）に一本化する。`println`・`System.out`・`System.err`・`printStackTrace()`・その型の外での `android.util.Log` を使わない | MVP | 詳細設計・実装 / 静的解析（no_print_logging・no_direct_logger） | STORAGE |
| SEC-LOG-02 | D1〜D3 の値をログに埋め込まない（logcat は ADB やバグレポートで読める）。埋め込めるのは、件数・状態の名前・エラーの分類・連番だけとする | MVP | 詳細設計・実装 / 単体（TST-SEC-07）、レビュー | STORAGE、PRIVACY |
| SEC-LOG-03 | D1〜D3・ファイルの絶対パス・秘密情報をログに出さない | MVP | 実装 / 単体（TST-SEC-07。ログの出力先を差し替えて検査する） | STORAGE |
| SEC-LOG-04 | エラーを握りつぶさない（空の catch を禁止する）。エラーは分類してログと画面に出し、そのメッセージに D1〜D3 を含めない | MVP | 実装 / 静的解析（no_empty_catch）、レビュー | CODE |
| SEC-LOG-05 | クラッシュ報告の SDK を組み込まない（SEC-NET-06）。不具合の調査は、利用者自身が取る logcat・バグレポートと、端末内の前回の終了理由の記録（FR-RCV-05）で行う | MVP | 実装 / CI（TST-CI-05） | PRIVACY |

## 6. アプリ・OS の機能との連携（APP・PLT）

| ID | 要件 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- |
| SEC-APP-01 | 最近の画面（タスクの切り替え）のサムネイルに D1〜D3 が写らないようにする（`Activity.setRecentsScreenshotEnabled(false)`。API 33 以上。[requirements.md](requirements.md) §11.10.2）。すべての画面に適用する。この指定は最近の画面の撮影だけを止め、画面全体の撮影や音声のアシスタントの要求による撮影は止めない。画面全体の撮影を禁じる `FLAG_SECURE` を使うかは基本設計で決める | MVP | 基本設計（画面）・実装 / UI・実機（TST-SEC-09） | PLATFORM |
| SEC-APP-02 | アプリのロック（`BiometricPrompt`。生体認証、または画面ロックの PIN・パターン・パスワード）を任意で設定できる（FR-SET-04）。ロック中も、録音の状態の表示と停止の操作はできる | P2 | P2 の基本設計 / P2 の基本設計で定める | AUTH |
| SEC-APP-03 | 実データを入れるビルドは、`debuggable=false` のリリースビルドに限る（デバッグできるビルドは `run-as` でアプリ内のデータを読める）。デバッグビルドは applicationId を分け（接尾辞を付ける）、実データを入れない（CON-09）。Android で追加 | MVP | 詳細設計（開発環境）・実装 / CI（TST-SEC-03）、実機（TST-SEC-13） | CODE、STORAGE |
| SEC-APP-04 | 公開するコンポーネントは、ランチャーの Activity だけとする（Service・BroadcastReceiver・ContentProvider は `exported="false"`）。`PendingIntent` には `FLAG_IMMUTABLE` を付け、アプリ内のコンポーネントへの Intent は明示的なものだけを使う。暗黙の Intent は、書き出しの共有シート（`Intent.createChooser(`。書き出しの型の中だけ。SEC-DAT-06）と、ストレージ アクセス フレームワークのファイルの選択（`ACTION_CREATE_DOCUMENT`・`ACTION_OPEN_DOCUMENT`。SEC-NET-04）に限る。`sharedUserId` を使わない。Android で追加 | MVP | 実装 / CI（TST-SEC-03・12） | PLATFORM |
| SEC-APP-05 | 同意の確認・権限の説明・削除と例外確定の確認など、重要な操作の画面で、他のアプリの重ね表示によるタップジャッキングを防ぐ。タッチの位置が覆われる場合に加えて、確認の文が隠れ、操作のボタンだけが見えている部分的な重なりも防ぐ（`Window.setHideOverlayWindows()`、`filterTouchesWhenObscured`、`MotionEvent.FLAG_WINDOW_IS_PARTIALLY_OBSCURED` の判定など。`filterTouchesWhenObscured` は触れた位置が覆われたタッチだけを捨てるため、それだけでは部分的な重なりを防げない。[requirements.md](requirements.md) §11.10.2。方式は基本設計で決める）。Android で追加 | MVP | 基本設計（画面）・実装 / UI（TST-SEC-14） | PLATFORM |
| SEC-PLT-01 | 文字起こし・ノート・タイトルのコピーは 1 つの型（コピーの型）を通し、表示からのコピーは専用の操作に限る。コピーした内容には機微の印（`ClipDescription.EXTRA_IS_SENSITIVE`。API 33 以上。表示の手がかりで、保護を足すものではない。[requirements.md](requirements.md) §11.10.2）を付けてプレビューを隠し、一定の時間の後にアプリ自身が消す（クリップボードの内容がまだ自分のコピーである場合だけ。iOS 版の有効期限の読み替え）。入力欄で OS の編集メニューからコピーした内容、キーボードのクリップボードの履歴、メーカーの端末間のクリップボードの同期は制御できず、残る危険とする（Zero External Data Egress の例外。[requirements.md](requirements.md) §1.1） | MVP | 詳細設計・実装 / 単体（TST-SEC-08）、静的解析（no_direct_pasteboard・no_text_selection） | PLATFORM、PRIVACY |
| SEC-PLT-02 | 本文と会議のタイトルを、OS の検索・提案・アシスタントに渡さない。AppSearch・ショートカット・App Actions・AppFunctions を使わない。Content Capture と自動入力（Autofill）の対象から外す | MVP | 実装 / 静的解析（no_spotlight_user_activity）、レビュー | PLATFORM、PRIVACY |
| SEC-PLT-03 | P2 で足すノートの編集と検索の入力欄にも、SEC-PLT-06 を適用する | P2 | P2 の実装 / UI・実機（TST-SEC-10） | PLATFORM |
| SEC-PLT-04 | ディープリンク・App Links・共有の受け取り（ランチャー以外の intent-filter）を MVP では提供しない。足す場合は、受け取る値をすべて外部の入力として検証する | MVP | 実装 / CI（TST-SEC-03） | PLATFORM |
| SEC-PLT-05 | WebView を使わない。必要になった場合は、ローカルの内容だけを表示し、JavaScript とファイルへのアクセスを無効にする | MVP | 実装 / 静的解析（no_webkit） | PLATFORM |
| SEC-PLT-06 | iOS 版はすべての入力欄でサードパーティー製のキーボードを拒否する（解除できない）。Android はアプリから IME を拒否できないため、①すべての入力欄で IME の個人の学習を無効にする（`EditorInfo.IME_FLAG_NO_PERSONALIZED_LEARNING`。従う保証はない。[requirements.md](requirements.md) §11.10.2）。②既定の IME が端末に同梱されたものでなければ、入力欄に警告を出す。③それでも残る危険（入力した内容がキーボードのアプリに渡る。①に従わない IME もある）を設定画面に明記する。OQ-14 の結論（UD-12）により、対策は①〜③とし、同梱でない IME での入力は拒まない | MVP | 基本設計（画面。UD-12）・実装 / UI・実機（TST-SEC-10） | PLATFORM |
| SEC-PLT-07 | ロック中に他人が見られる表示（フォアグラウンドサービスの常駐通知・Live Updates・ローカル通知・バックグラウンドの処理の進み具合の表示）に D1〜D3 を出さない。出すのは、状態（録音中・中断中など。停止理由は含めない）・録音中の経過時間（§1.1 の唯一の例外）・進み具合だけとする。通知には `setLocalOnly(true)` を付け、他の端末（Wear OS など）への転送を抑える。ただしこの指定は転送する側への指示にすぎず、すべての橋渡しのアプリ（通知へのアクセスを許可されたメーカー・サードパーティー製のもの）が守る保証はない。このため通知の内容は、転送されても D1〜D3 を含まないものに限ることで守り、状態・録音中の経過時間・進み具合が他の端末へ転送されうることは残る危険として受け入れる（§1.1 の例外の範囲） | MVP | 基本設計（画面）・実装 / 単体、実機（TST-DEV-12） | PLATFORM、PRIVACY |
| SEC-PLT-08 | D1〜D3 を表示する画面の要素を「アクセシビリティ上の機微なデータ」に指定し（`View.setAccessibilityDataSensitive()`。API 34 以上。[requirements.md](requirements.md) §11.10.2。Compose での指定の方法は基本設計で決める）、支援技術として宣言していないアクセシビリティサービスに読ませない。TalkBack での利用（NFR-UX-01）は妨げない。Android で追加 | MVP | 基本設計（画面）・実装 / UI（TST-SEC-14） | PLATFORM、PRIVACY |

## 7. プライバシーと同意（PRV）

| ID | 要件 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- |
| SEC-PRV-01 | マイクの権限（RECORD_AUDIO）を求める前に、アプリ内で用途を具体的に説明する。例文:「会議を録音し、この端末の中だけで文字起こしするためにマイクを使用します。音声は端末の外へ送信されません。」通知の権限（FR-INT-07）も同様に説明する | MVP | 基本設計（画面）・実装 / UI（TST-INT-06・10）、レビュー | PRIVACY |
| SEC-PRV-02 | 録音は同意の確認（FR-CNS-01）の後にだけ始める。録音していない間はマイクを開かない。例外は、認識サービスがファイル入力に対応するかの確認（[transcription.md](../02-basic-design/transcription.md) §3.4）の間に、対応しない認識サービスが短い時間マイクを開く場合だけとする（UD-15。マイクが開きうることを説明し、利用者の操作でだけ始める。会議の音声を使わず、開いたことを検出したら直ちに取り消し、結果を使わず、保存しない）。録音中であることを画面で常に示す。アプリの外での表示は NFR-UX-03（常駐通知と OS のマイクのインジケータ）による。**残る危険**: 認識サービスがマイクを開いたことは、OS の録音の構成の変化の知らせと問い合わせで検出するが、知らせの遅れに OS の保証はない。認識の終わりから待つ時間（1 秒。初期値。実測で見直す）より遅れて届いた知らせは、検出できないことがある。このとき、保存した「対応する」と会議の結果は変わらず、確認のやり直しも求めないので、その認識サービスに会議の音声を渡し続けうる（同 §3.4・§14） | MVP | 基本設計（録音・文字起こし・画面）・実装 / UI、単体（TST-STT-11）、実機（TST-DEV-12） | PRIVACY |
| SEC-PRV-03 | 宣言する権限を許可リストで管理し、マージ後のマニフェストと CI で照合する（iOS 版のプライバシーマニフェストの読み替え）。候補は RECORD_AUDIO・FOREGROUND_SERVICE・FOREGROUND_SERVICE_MICROPHONE・POST_NOTIFICATIONS と、文字起こし用の FOREGROUND_SERVICE_MEDIA_PROCESSING・FOREGROUND_SERVICE_DATA_SYNC（後者は `maxSdkVersion="34"`。OQ-03 の結論。[transcription.md](../02-basic-design/transcription.md) §9）。OQ の結論に応じて POST_PROMOTED_NOTIFICATIONS（OQ-04）・HIDE_OVERLAY_WINDOWS（SEC-APP-05）などを足す。確定は詳細設計で行う。Google Play のデータ セーフティの申告は、配布しないため対象外とする（UD-02） | MVP | 詳細設計・実装 / CI（TST-SEC-03） | PRIVACY |
| SEC-PRV-04 | 初回の説明（FR-CNS-03）で、端末内で処理すること・保存の場所・バックアップから除外していること・書き出したファイルは利用者の責任で扱うことを説明する | MVP | 基本設計（画面）・実装 / UI、レビュー | PRIVACY |

## 8. 入力の検証・完全性・AI・鍵（INP・INT・AI・KEY）

| ID | 要件 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- |
| SEC-INP-01 | タイトルなどの入力は、長さと文字を検証する。入力の値をファイルのパスに使わない（パスは `meetingId`（UUID）と連番だけで作る） | MVP | 実装 / 単体（TST-SEC-06） | CODE |
| SEC-INP-02 | 書き出しのファイル名にタイトルを使う場合は、パスの区切り・制御文字・先頭のドット・予約された名前を除き、長さを制限する | MVP | 実装 / 単体（TST-SEC-06） | CODE |
| SEC-INP-03 | 永続化したメタデータと `meeting.json` は外部の入力として、型と範囲を検証して読む（壊れたデータでクラッシュしない）。`!!` と安全でないキャストで読まない | MVP | 実装 / 単体（TST-RCV-04）、静的解析（force_unwrapping・force_cast） | CODE |
| SEC-INT-01 | Chunk の SHA-256（`MessageDigest`）を保存のときに記録し、確定のとき・文字起こしで認識に渡す直前（FR-STT-01）・書き出しのときに検証する。一致しなければ改ざん・破損として記録し、黙って上書きしない。想定する脅威は、記憶域の破損・書き込みの中断・不具合・サンドボックスの外からの変更とする（root 化や OS の侵害は対象外。広げる場合は、Keystore の鍵による HMAC を SEC-SUP-06 と合わせて検討する） | MVP | 詳細設計・実装 / 単体（TST-FIN-02）、結合（TST-STT-01） | CODE、CRYPTO |
| SEC-INT-02 | WAV のヘッダは読むときに検証し、不正なファイルは文字起こしに渡さず、`INVALID_AUDIO` として記録する（削除しない） | MVP | 実装 / 単体（TST-AUD-01）、結合（TST-RCV-02） | CODE |
| SEC-INT-03 | 確定文字起こしの版のファイル（`transcript/v{版}.json`）の SHA-256 を保存のときに記録し、読み込みのときと書き出しの前に照合する。一致しない版と記録のない版は、表示・書き出し・統合・再試行・要約に使わない。表示には照合に通る版のうち最も新しい版を使い、それより新しい版が使えなければ、その版番号と理由（ハッシュ不一致・記録なし）を併せて示す。照合に通る版がなければ本文を表示せず、理由と、再文字起こしで回復できることを示す（再文字起こしの間も同じ。FR-STT-05）。ファイルとハッシュを、上書き・削除・再計算で書き換えない（再文字起こしで新しい版を作って回復する）。例外は、利用者が確認した会議の削除（SEC-DAT-05、FR-MTG-03）で会議ごと消す場合だけとする。ハッシュはメタデータの DB の外の記録にも残し、DB を作り直したときに復元する | MVP | 詳細設計・実装 / 単体（TST-SEC-11） | CODE、CRYPTO |
| SEC-AI-01 | LLM に道具（Tool calling）を持たせず、データを変える経路を与えない | P2 | P2 の基本設計・実装 / 単体（TST-SUM-04） | CODE |
| SEC-AI-02 | 文字起こしはデータとして区切りを明示してプロンプトに入れる。出力はスキーマで検証し、`sourceSegmentIds` が実在することを確かめる。検証を通らない項目は `rejected` に入れる（FR-SUM-03） | P2 | P2 の基本設計・実装 / 単体（TST-SUM-01・04） | CODE |
| SEC-AI-03 | AI の出力はプレーンテキストとして表示し、リンクやマークアップを解釈しない | P2 | P2 の実装 / UI、レビュー | PLATFORM |
| SEC-KEY-01 | 将来の秘密情報（PC 版との連携のトークンなど）は Android Keystore（取り出せない鍵。使えれば StrongBox）で守る。ソース・マニフェスト・設定・ログに置かない | P3 | P3 の設計 / レビュー | STORAGE、CRYPTO |
| SEC-KEY-02 | リリースの署名の鍵は、リポジトリの外で利用者が保管し、バックアップする。鍵と鍵の設定（`*.jks`・`*.keystore`・`keystore.properties`）をリポジトリとログに置かない（`.gitignore` と、追跡しているファイルの検査）。鍵を失うと上書きで更新できず、データを失う（CON-09）ことを開発環境の文書に明記する。Android で追加 | MVP | 詳細設計（開発環境）・実装 / CI（TST-CI-04） | CODE |

## 9. サプライチェーン・開発環境（SUP）

| ID | 要件 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- |
| SEC-SUP-01 | 依存の版を固定し、更新は PR で差分を見る。Gradle のバージョンカタログ（`gradle/libs.versions.toml`）に確定した版を書き（`+`・SNAPSHOT は禁止）、依存のロック（`gradle.lockfile`）と依存の検証（`gradle/verification-metadata.xml` の SHA-256）をコミットし、Gradle wrapper の `distributionSha256Sum` を設定する。開発ツールは版・取得元・SHA-256 を [dependencies-and-costs.md](dependencies-and-costs.md) §3 と `tools/versions` に記録し、導入のスクリプトで再現・照合する | MVP | 詳細設計（開発環境）・実装 / CI（TST-CI-05） | CODE |
| SEC-SUP-02 | 依存を足す前に、ライセンス（許可するのは MIT・Apache-2.0・BSD 系。ほかはオーナーの確認）・有償の要素・通信の有無・保守の状況を確かめ、台帳に記録する（[dependencies-and-costs.md](dependencies-and-costs.md) §4） | MVP | 依存の追加時 / CI（TST-CI-05）、レビュー | CODE |
| SEC-SUP-03 | gitleaks を pre-commit と CI で実行する | MVP | 実装（作業単位 1） / CI（TST-CI-04） | CODE |
| SEC-SUP-04 | `.gitignore` で、録音データ・ビルドの成果物・`local.properties`・鍵・`.env` を除外し、それらが追跡されていないことも検査する | MVP | 実装 / CI（TST-CI-04） | CODE |
| SEC-SUP-05 | 実機で録音した試験データをリポジトリに入れない。試験の記録は様式の項目だけとし、音声と書き起こしの本文は残さない（[test-requirements.md](test-requirements.md) §3.8） | MVP | 試験 / CI（TST-CI-04）、レビュー | PRIVACY |
| SEC-SUP-06 | 改ざんや root 化の検知は、個人の利用（UD-02）では対象外とする（Play Integrity は通信を伴う）。配布の範囲を広げるときに評価し直す | P3 | 配布の範囲を広げるとき / 対象外 | RESILIENCE |
| SEC-SUP-07 | 依存の取得元は `google()` と `mavenCentral()` に限り、モジュールの側でリポジトリを足すことを禁じる（設定の方法は開発環境の基本設計で決める）。ビルドの情報を外部へ送るもの（Gradle のビルドスキャン・Develocity・テレメトリのプラグイン）を使わない（COST-07）。Android で追加 | MVP | 詳細設計（開発環境）・実装 / CI（TST-CI-05）、レビュー | CODE |

## 10. 実装時のガードレール

### 10.1 静的解析で禁止するもの

本番のコードで次のものを禁止する。道具は候補（detekt の ForbiddenImport・ForbiddenMethodCall・組み込みの規則・独自の規則、Android Lint、マージ後のマニフェストを読む検査のスクリプト）で、確定は開発環境の基本設計で行う。

- 規則の名前は、iOS 版との対応を追えるよう iOS 版と同じ名前を使う。意味は「禁止するもの」の列による。Android で追加した規則はその旨を書く。
- 各規則は `tools/lint-fixtures/<規則名>/` の違反例（`// expect: <規則名>` の印を付ける）・正常例・例外の場所の例で試験する（[test-requirements.md](test-requirements.md) TST-CI-03）。規則を足す・変えるときは、例も同じ作業で直す。
- 「例外の場所」は、その規則の対象を使ってよい唯一のファイル（またはテストのコード）である。例外の場所を足すときは理由を PR に書く。

| 規則 | 禁止するもの | 例外の場所 | 対応する要件 |
| --- | --- | --- | --- |
| no_print_logging | `println(`・`print(`・`System.out`・`System.err`・`printStackTrace(` | なし | SEC-LOG-01 |
| no_direct_logger | `android.util.Log`・Timber などのログのライブラリ | ログの型（1 ファイル） | SEC-LOG-01・03 |
| no_network_api・no_network_import・no_url_content_loading・no_bsd_socket | `java.net` のソケット（`Socket`・`ServerSocket`・`DatagramSocket`）、`URL.openConnection()`・`URL.openStream()`・`URL.readText()`・`URL.readBytes()`、`HttpURLConnection`、`javax.net.*`、`okhttp3`、`io.ktor.client`、`retrofit2`、`android.app.DownloadManager`、`android.net.ConnectivityManager` | なし。例外は、SEC-NET-04 でオーナーが INTERNET 権限を承認した場合の P2 のモデルの取得の型（1 ファイル）だけとし、承認の前は置かない。ほかのファイル・ほかの通信のクライアントには禁止を保つ | SEC-NET-01・04 |
| no_legacy_speech_recognizer | `SpeechRecognizer.createSpeechRecognizer(`・`RecognizerIntent.ACTION_WEB_SEARCH`・例外の場所の外での `RecognizerIntent.ACTION_RECOGNIZE_SPEECH`。認識の Activity の起動（`ACTION_RECOGNIZE_SPEECH` の Intent を `startActivity`・`startActivityForResult`・Activity Result API に渡すこと）は例外の場所でも禁止する | 認識のエンジンの型（1 ファイル）。`createOnDeviceSpeechRecognizer()` で作った認識の `startListening()` に渡す Intent の action としてだけ `ACTION_RECOGNIZE_SPEECH` を使ってよい | SEC-NET-01、FR-STT-01 |
| no_private_cloud_model | `com.google.firebase.ai`・`com.google.firebase.vertexai`・`com.google.ai.client.generativeai`・`com.google.genai` | なし | SEC-NET-02 |
| no_empty_catch | 空の catch、結果を捨てる `runCatching` | なし | SEC-LOG-04 |
| force_unwrapping・force_cast | `!!`、安全でない `as`（`as?` は使ってよい）。iOS 版の force_try に当たる構文は Kotlin にないため置かない | テストのコードだけ | SEC-INP-03 |
| no_direct_user_defaults | `SharedPreferences`・`getSharedPreferences(`・`PreferenceManager`・DataStore | 設定の型（1 ファイル） | SEC-DAT-07 |
| no_documents_directory | `getExternalFilesDir(`・`getExternalCacheDir(`・`Environment.getExternalStorage*`・`MediaStore` | なし | SEC-DAT-04 |
| no_direct_directory_access | `filesDir`・`cacheDir`・`noBackupFilesDir`・`getDir(`・`File.createTempFile(`・`mkdir(`・`mkdirs(`・`Files.createDirectories(`・`Files.createTempFile(` | 保存ルートの型、テスト支援の一時ディレクトリ | SEC-DAT-01・03 |
| no_direct_pasteboard | `ClipboardManager`、Compose のクリップボード（`LocalClipboard` など） | コピーの型（1 ファイル） | SEC-PLT-01 |
| no_text_selection | Compose の `SelectionContainer`、View の `textIsSelectable` | なし | SEC-PLT-01 |
| no_share_link | `Intent.ACTION_SEND`・`Intent.createChooser(` の直接の使用 | 書き出しの型（1 ファイル） | SEC-DAT-06 |
| no_webkit | `android.webkit.WebView`・`androidx.webkit` | なし | SEC-PLT-05 |
| no_spotlight_user_activity | `ShortcutManager`・`ShortcutManagerCompat`・`androidx.appsearch`・`android.app.appsearch`・AppFunctions・Slice | なし | SEC-PLT-02 |
| no_direct_clock | `System.currentTimeMillis()`・`System.nanoTime()`・`SystemClock.*`・`Instant.now()`・`LocalDateTime.now()`・`Date()`・`Clock.system*`・`TimeSource.Monotonic` | 注入する本番の実装（SystemDependencies） | FR-REC-04、TST-GEN-01・07 |
| no_direct_uuid | `UUID.randomUUID()`・Kotlin の `Uuid.random()` | SystemDependencies、テスト支援 | TST-GEN-04・07 |
| no_direct_sleep_timer | `Thread.sleep(`・`Handler.postDelayed(`・`java.util.Timer`・`ScheduledExecutorService`・`CountDownTimer`・`AlarmManager`。コルーチンの `delay` は、注入したディスパッチャーの上なら仮想時間で試験できるので使ってよい | SystemDependencies | TST-GEN-01 |
| no_direct_random | `kotlin.random.Random` の既定の乱数・`java.util.Random`・`Math.random()`・`SecureRandom`・引数のない `shuffled()`・`random()` | SystemDependencies | TST-GEN-07 |
| no_global_scope（Android で追加） | `GlobalScope` | なし | NFR-MNT-01 |
| no_direct_dispatchers（Android で追加） | `Dispatchers.*` の直接の参照（ディスパッチャーは注入する） | SystemDependencies、テストのコード | NFR-MNT-02、TST-GEN-01 |
| no_run_blocking（Android で追加） | 本番のコードの `runBlocking` | テストのコード | NFR-MNT-01、TST-GEN-01 |
| マニフェストの検査（Android で追加） | 許可リストにない権限（INTERNET など）、`allowBackup="true"`、`dataExtractionRules` の欠落、`usesCleartextTraffic="true"`、リリースビルドの `debuggable="true"`、ランチャー以外の `exported="true"` と intent-filter、`requestLegacyExternalStorage`、`sharedUserId`、公開した ContentProvider | — | SEC-NET-01・05、SEC-DAT-03・04、SEC-APP-03・04、SEC-PLT-04、SEC-PRV-03 |

### 10.2 PR のセキュリティチェックリスト

PR ごとに次を確かめ、PR の説明に結果を書く（[test-requirements.md](test-requirements.md) §6 の DoD ⑥）。

1. 新しい通信・依存・OS の機能（共有・検索・アシスタント・クリップボード・通知など）を足したか。足したなら、該当する SEC を満たすか。
2. 新しいファイルやディレクトリは、保存ルートの型を通して作っているか。
3. ログに D1〜D3 を出していないか。
4. 外部の入力（永続化したデータ・ファイル・利用者の入力・OS からの通知の値・Intent）を、検証してから使っているか。
5. エラーを握りつぶしていないか。エラーの表示で「録音は無事か」が伝わるか（NFR-UX-04）。
6. 会議の削除で、新しく足したデータも消えるか（SEC-DAT-05）。
7. 費用が発生する要素を足していないか（[dependencies-and-costs.md](dependencies-and-costs.md) §1）。
8. 新しい権限・コンポーネントを足したか。足したなら、許可リストと文書を更新し、`exported="false"` にし、`PendingIntent` に `FLAG_IMMUTABLE` を付けたか（SEC-PRV-03、SEC-APP-04）。Android で追加。
9. 実データを入れるビルドの設定（debuggable・applicationId・署名）を変えていないか（CON-09、SEC-APP-03）。Android で追加。

## 11. OWASP MASVS v2 対応表

§3〜§9 の各行の MASVS の列から作る。行の MASVS の列とこの表は一致させる（行を変えたら同じ作業でこの表も直す）。

| MASVS 分類 | 本書の要件 | 備考 |
| --- | --- | --- |
| STORAGE | SEC-DAT-01〜07、SEC-LOG-01〜03、SEC-APP-03、SEC-KEY-01 | ロック中の録音と、保存データの保護の両立（OQ-10 は UD-11 で解決。MVP は CE ストレージだけ） |
| CRYPTO | SEC-DAT-08、SEC-INT-01・03、SEC-KEY-01 | アプリ独自の暗号化は MVP ではしない（UD-11）。P2 で再評価する |
| AUTH | SEC-APP-02 | アカウントはない。アプリのロックだけ |
| NETWORK | SEC-NET-01・04・05 | INTERNET 権限を持たないことが基本 |
| PLATFORM | SEC-DAT-06、SEC-APP-01・04・05、SEC-PLT-01〜08、SEC-AI-03 | OS の機能・他のアプリを通じた流出の防止 |
| CODE | SEC-NET-06、SEC-LOG-04、SEC-APP-03、SEC-INP-01〜03、SEC-INT-01〜03、SEC-AI-01・02、SEC-KEY-02、SEC-SUP-01〜04・07 | 依存の管理と入力の検証 |
| RESILIENCE | SEC-SUP-06 | 個人の利用では対象外 |
| PRIVACY | SEC-NET-01〜03・06、SEC-DAT-03、SEC-LOG-02・05、SEC-PLT-01・02・07・08、SEC-PRV-01〜04、SEC-SUP-05 | 同意の確認と端末内での処理 |
