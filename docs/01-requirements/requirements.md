# MinutesMobile Android 要件定義書

| 項目 | 内容 |
| --- | --- |
| 版 | 1.0（初版） |
| 作成日 | 2026-12-02 |
| 対象 | Android スマートフォン向けネイティブアプリ（Kotlin・Jetpack Compose） |
| 参照元 | Minutes P1・P2（別リポジトリ `Meeting-Minutes-App` の `docs/design-local-phase1.md`・`docs/design-local-phase2.md`、main `9babaa7b`、2026-12-01 時点）、iOS 版の要件定義（別リポジトリ `Minutes-Mobile` の `docs/01-requirements/`、main `30002494`、2026-12-01 時点） |
| 関連文書 | [security-requirements.md](security-requirements.md)・[test-requirements.md](test-requirements.md)・[dependencies-and-costs.md](dependencies-and-costs.md) |
| ID 規約 | [../README.md](../README.md) §3 |

## 1. 目的・背景

### 1.1 目的

会議の音声を Android スマートフォンで録音し、**アプリ自身は端末の外へデータを送信せずに**、確定した文字起こし（Phase 2 で AI 議事録・手動ノート）まで作る。

利用者が OS 標準の機能で行う操作（入力欄でのコピー、キーボード（IME）の学習や同期など）によって端末の外へ出うる例外は、アプリから制御できない残る危険として [security-requirements.md](security-requirements.md) の SEC-PLT-01・06 に記載する。

### 1.2 背景

- PC/Web 版 Minutes は、ブラウザ録音 → IndexedDB → `127.0.0.1` の常駐サーバー → faster-whisper → Ollama の構成で、すべての処理を利用者のマシン上で行う。
- iOS 版 MinutesMobile は、その原則と障害耐性の設計を iPhone 1 台へ移植している（要件定義・基本設計・詳細設計まで作成済み、アプリは未実装）。
- 本書は、同じ原則と設計を Android スマートフォン 1 台へ移植するための要件を定める（UD-01）。iOS 版の要件 ID を同じ意味で継承し（UD-10）、Android で読み替えが要るものは読み替えを書く。

### 1.3 最重要原則

**Recording is Source of Truth.**（P1 §1）

録音ファイルは、端末内で作るすべての成果物の原本である。どの段階で失敗しても、録音が残っていれば成果物を作り直せる。依存の順序（P2 §4）は次のとおり。

```text
録音 Chunk（WAV、原音）
      ↓ 文字起こし（端末内 STT）
文字起こしセグメント（Chunk 単位）
      ↓ 統合（Overlap 重複排除・時系列整列）
確定文字起こし（版番号付き）
      ↓ 端末内 LLM（Phase 2）
AI 議事録（版管理。上書きしない）

手動ノート（Phase 2。独立した原本。利用者所有。AI は書き込まない）
  ← AI 議事録・文字起こしからの反映は利用者操作のみ（FR-NOT-02・04）。録音からは再生成できない
```

手動ノートは録音から再生成できない独立した原本であり、この原則の例外として扱う（FR-NOT-05）。

## 2. 設計方針

| 方針 | 意味 | Minutes での対応 |
| --- | --- | --- |
| Local-First / Zero External Data Egress | 会議のデータを端末の外へ送らない。例外は SEC-NET 群に定めたものだけ | P1 §1・§4.4（`assertLocalHost()`） |
| Recording-First | 文字起こし・画面・保存の不調で録音を止めない | P1 §1（Backend-Optional Recording） |
| Fault-Tolerant | 割り込み・強制終了・OS によるプロセスの終了・容量不足・クラッシュでも、保存済みの録音を失わない。失いうる範囲の上限を明示する | P1 §3.4・§3.5 |
| At-Least-Once + 冪等 | 処理は少なくとも 1 回行い、重複して届いても結果は 1 つにする | P1 §11、P2 §10.5 |
| Device-Aware Degradation | 端末内音声認識の可否・日本語モデルの有無・端末内 LLM の可否・温度・空き容量・省電力の状態に応じて機能を縮退する。録音は止めない | P2 §7 の読み替え |
| 断定しない | 実機で測るまで性能・品質・継続性を保証しない。保証できない事項は §10 に列挙する | P1 §5、P2 §6 |

## 3. スコープとフェーズ

### 3.1 フェーズ

| フェーズ | 範囲 |
| --- | --- |
| MVP | 同意確認・録音・Chunk 保存・割り込み対応・確定・起動時の復旧・確定後の文字起こし・文字起こしの表示・会議一覧・書き出し・削除・設定（UD-04） |
| P2 | AI 要約（端末内 LLM）・Hallucination の除外と確認の画面・手動ノート・会議の検索・文字起こしの代替エンジン |
| P3 | 録音中の文字起こし（Live STT）・話者分離・圧縮保存・PC 版との連携（拡張点の記述のみ） |

### 3.2 対象外

| 項目 | 理由 |
| --- | --- |
| タブレット・大画面の折りたたみ端末・Wear OS・TV・Android Auto・ChromeOS・iOS | UD-03 |
| 他アプリの音声の直接取得 | 会議アプリの音声は通話用途で再生されることが多く、他アプリの再生音を取得する仕組み（AudioPlaybackCapture）では、通話の用途の再生音を取得できない（取得できるのは用途がメディア・ゲーム・不明の再生音だけ。§11.10）。スピーカーから出た音をマイクで録音する前提とする |
| クラウド同期・クラウドの音声認識・クラウドの LLM | UD-01、SEC-NET-01・02 |
| 複数の利用者・アカウント・ログイン | P1 §3.1、CON-06 |
| Google Play・限定配布アカウントでの配布 | UD-02。配布範囲を広げるときに COST-01 と SEC-SUP-06 を再確認する |

## 4. 利用者・利用シーン

| 項目 | 内容 |
| --- | --- |
| 利用者 | 端末の所有者 1 名（CON-06） |
| 端末 | 利用者個人の Android スマートフォン（Android 14 以上。CON-01） |
| 利用シーン | 対面の会議を机に置いた端末で録音する。オンライン会議をスピーカーから出た音で録音する。録音中に画面をロックする・他アプリへ切り替える |
| 会議の長さ | 標準 60 分、最大 120 分 |
| 想定する中断 | 着信・通話、アシスタント（Google アシスタント・Gemini）、アラーム、他アプリの録音（音声入力など）、有線・Bluetooth・USB の機器の接続と切断、画面オフ・ロック・Doze、省電力モード、端末の高温、メーカー独自の省電力機能やメモリ上限によるプロセスの終了、マイクのプライバシー設定（クイック設定でのマイクの無効化）、利用者による強制停止・最近の画面からの削除、画面の回転などの構成の変更 |

## 5. 機能要件（FR）

フェーズの列は UD-04 に従う。出典の書き方は [../README.md](../README.md) §3 に従う。

### 5.1 CNS（録音の同意確認）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-CNS-01 | 録音開始の操作のたびに「この会議の参加者に録音の同意を得ましたか」を表示し、利用者が確認したときだけ録音を開始する。確認を省略する設定は提供しない | MVP | P1 §3.9、iOS 版 FR-CNS-01 |
| FR-CNS-02 | 同意を確認した日時を会議のメタデータ（`consentConfirmedAt`）に記録する | MVP | P1 §3.9、iOS 版 FR-CNS-02 |
| FR-CNS-03 | 初回起動時に、リスク（端末の紛失・盗難、バックアップ、書き出したファイルの扱い、法域ごとの録音の同意）を説明する。録音は Google のバックアップと端末間の移行に含まれないこと、アプリのアンインストールと「ストレージを消去」で録音がすべて消えること、残すには書き出すしかないこと、省電力機能で録音が止められうること（FR-INT-08）を説明する。P2 で手動ノートも同様であること（Markdown で書き出せる。FR-NOT-05 ③）を加える（SEC-DAT-03、SEC-PRV-04） | MVP | P1 §3.9、iOS 版 FR-CNS-03 の読み替え |

### 5.2 REC（録音）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-REC-01 | マイクの音声を 16 kHz・16 bit PCM・モノラルに変換し、30 秒（480,000 サンプル）ごとに単独で再生できる WAV（Standalone WAV）の Chunk として保存する。停止時の末尾の Chunk は 30 秒未満でよい。割り込み（FR-INT-01）で入力が止まったら、それまでの音声を 30 秒未満の Chunk として保存し、再開後は新しい Chunk から 30 秒ごとに区切る。入力の取りこぼし（録音中のリングバッファのあふれなど。§13 の欠落区間）でサンプル番号が進むときも、その位置までの音声を 30 秒未満の Chunk として閉じ、取りこぼしの後は新しい Chunk から 30 秒ごとに区切る（1 つの Chunk の中でサンプル番号を飛ばさない）。割り込みと取りこぼしのない録音では、末尾以外の Chunk はちょうど 30 秒にする | MVP | P1 §14〜§16、iOS 版 FR-REC-01（取りこぼしの区切りは新規（Android 固有。2026-12-15）） |
| FR-REC-02 | 入力のネイティブなサンプルレート（44.1 kHz・48 kHz など。入力経路で変わりうる）から 16 kHz への変換は、折り返し雑音を抑える方式で行う（単純な間引きは禁止）。品質の基準は TST-AUD-02 | MVP | P1 §3.3、iOS 版 FR-REC-02 |
| FR-REC-03 | 各 Chunk に、連番（`sequenceNo`。0 始まり・欠番なし）・開始と終了のオフセット（録音開始からのサンプル数）・サンプル数・バイト数・SHA-256・簡易 VAD スコアを記録する | MVP | P1 §7・§8・§3.2、iOS 版 FR-REC-03 |
| FR-REC-04 | 時刻の正は「録音開始からの累積サンプル数」とする。壁時計（`System.currentTimeMillis()`・`Instant.now()` など）や、タイマー（`Handler`・`AlarmManager`・コルーチンの `delay` など）の発火時刻に依存しない。Chunk のオフセットと音声の時間軸は累積サンプル数だけで数え、割り込み（FR-INT-01）で入力が止まっている間は時間軸に含めない（進めない）。空白区間の開始と終了は、その時点の累積サンプル数（時間軸の上の位置）と、注入した単調時計（スリープ中も進むもの。`SystemClock.elapsedRealtime()`。§11.10）の値の組で記録し、空白区間の長さは単調時計の差で測る。録音中の経過時間の表示（FR-REC-06・NFR-UX-03）も同じ単調時計で測る | MVP | P1 §8、iOS 版 FR-REC-04 の読み替え |
| FR-REC-05 | 画面オフ・ロック中・Doze 中・他アプリの使用中も録音を続ける。手段はマイク種別のフォアグラウンドサービス（§11.4）とし、録音の開始は前面での利用者の操作からだけ行う（バックグラウンドからは開始できない） | MVP | Invariant 8 の読み替え、iOS 版 FR-REC-05 の読み替え、Web 確認（§11.4） |
| FR-REC-06 | 録音中は、経過時間・入力レベル・保存済みの Chunk 数・空き容量の目安を表示する。入力が OS に無音化されている間（FR-INT-01）は、そのことも表示する | MVP | P1 §3.6、P2 §18、iOS 版 FR-REC-06 の読み替え |
| FR-REC-07 | 録音中の会議は同時に 1 件だけとする | MVP | P1 の meeting-lock の読み替え、iOS 版 FR-REC-07 |
| FR-REC-08 | 入力経路の種別（内蔵マイク・有線ヘッドセット・Bluetooth・USB など。`AudioDeviceInfo` の種別）と、その変更の履歴を会議のメタデータに記録する。機器の名前は記録しない（利用者の名前を含みうる） | MVP | iOS 版 FR-REC-08 の読み替え |
| FR-REC-09 | 画面の回転・テーマ・フォントサイズなどの構成の変更、Activity の再作成・破棄で、録音が途切れず、録音の状態を失わない（録音は画面と独立したサービスで動かす）。API 37 を対象とするアプリは大画面で向きの固定が無視される（§11.1） | MVP | 新規（Android 固有。Web 確認（§11.1）） |

### 5.3 INT（割り込み・中断）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-INT-01 | OS が録音の入力を止めるか無音化したら（通話・アシスタント・優先される他アプリの録音・マイクのプライバシー設定など）、それを検出し、それまでの音声を Chunk として保存し、停止・無音化の開始と終了の時刻を空白区間として記録する。検出の方法と、無音化中に届く無音のサンプルの扱い（空白区間の境界の決め方）は基本設計で決める（OQ-11） | MVP | P1 §19 の読み替え、iOS 版 FR-INT-01 の読み替え |
| FR-INT-02 | 割り込みが終わり OS が許せば、同じ会議の続きとして自動で録音を再開する（入力の作り直しを含む）。再開できなければ、通知と画面で録音が止まったことを明示する。**例外**: 通知の権限（FR-INT-07）がない場合は、①録音開始時に「通知が許可されていないため、背面で録音が止まっても知らせられない」と表示し（開始は妨げない）、②前面に戻ったときに画面で明示する。背面で即時に知らせられないことは残る危険とする。通知の権限がないとフォアグラウンドサービスの通知も通知欄に出ない（タスク マネージャーにだけ出る。§11.10）ことも同じ例外で扱う | MVP | UD-08、iOS 版 FR-INT-02 の読み替え |
| FR-INT-03 | 入力経路が変わったら、OS が選んだ次の入力で録音を続け、変更を記録する（FR-REC-08）。どの入力も使えなくなったら、保存済みの音声を確定できる状態にしてから停止し、理由（`no_input`）を記録する。停止を知らせる（画面では停止と理由を示す。背面ではローカル通知で停止したことだけを知らせ、ロック画面に出るため理由は通知に含めない（SEC-PLT-07）。通知の権限がない場合は FR-INT-02 の例外と同じ）。Bluetooth 機器のマイクは通信用の経路で使われる。通信用の経路は他のアプリ（通話のアプリなど）も選べ、その選択が自分の録音の入力に及ばないことは文書に書かれていないので、自分のアプリが選ばなくても、録音の入力が Bluetooth 機器のマイクにならないとは言えない（§11.10.2）。MVP では Bluetooth 機器のマイクの音声を録音に使わない。Bluetooth 機器の入力がある間は Bluetooth でない入力（内蔵マイクなど）を録音の入力に指定し、指定の後も入力の経路が Bluetooth 機器のままの間は、そのことを検出した後の音声を Chunk に入れずに空白区間として記録する（OQ-12 の結論。基本設計 recording.md）。**残る制約**: 経路の変化は後から通知され、OS はフレームごとの入力元を示さない（§11.10.2）ので、経路が切り替わってから検出するまでの短い間と、Bluetooth でない経路に戻った前後の短い間は、Bluetooth 機器のマイクの音声が録音に残りうる。まったく入らないことは保証しない（§10） | MVP | P1 の `mic_ended` の読み替え、iOS 版 FR-INT-03 の読み替え |
| FR-INT-04 | 音声入力が使えなくなったとき（`AudioRecord.read()` が、オブジェクトが無効になり作り直しが要ることを示す `ERROR_DEAD_OBJECT` を返すなど。§11.10。どの事象で起きるかは実機で記録する）は、録音の処理を作り直して再開を試みる。失敗したら FR-INT-02 と同じく停止を明示する | MVP | iOS 版 FR-INT-04 の読み替え |
| FR-INT-05 | 停止の理由（`manual`・`interruption_unresumed`・`no_input`・`disk_full`・`write_failed`・`terminated` など）と検出した時刻を記録する。`terminated` の内訳は FR-RCV-05 | MVP | Minutes README の `stopReason` の読み替え、iOS 版 FR-INT-05 |
| FR-INT-06 | マイクの権限（RECORD_AUDIO）は録音開始の操作で確認する。①未決定なら、同意確認（FR-CNS-01）の後に OS の許可を求め、許可されたときだけ開始する。②拒否されていれば（再表示されない拒否を含む）、開始せずに「アプリ情報」画面への導線を示す | MVP | P1 の Browser DoD の読み替え、iOS 版 FR-INT-06 の読み替え |
| FR-INT-07 | 通知の権限（POST_NOTIFICATIONS）を、録音開始の操作でマイクの権限の後に一度だけ求める。拒否されても録音は開始でき、FR-INT-02 の例外の表示を出す | MVP | 新規（Android 固有。FR-INT-02 から派生） |
| FR-INT-08 | バッテリー最適化・メーカー独自の省電力機能で録音中のプロセスが止められうることを、初回説明（FR-CNS-03）と設定画面（FR-SET-05）で示し、OS の設定画面（バッテリー最適化の一覧・アプリ情報）への導線を出す。アプリから除外を直接は求めない（OQ-13 の結論。基本設計 recording.md）。止められた場合は停止理由 `terminated` として扱い、次回起動時に復旧する（FR-RCV-01） | MVP | 新規（Android 固有。NFR-REL-04 から派生） |

### 5.4 SAV（Chunk の保存）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-SAV-01 | Chunk は「一時ファイルへ書き込む → ディスクへ同期する → 正式な名前へ rename する」の手順で原子的に保存する。書きかけのファイルを正式な Chunk として扱わない | MVP | P1 §12.1・§13、iOS 版 FR-SAV-01 |
| FR-SAV-02 | 保存の配置は `{AppData}/recordings/{meetingId}/mic/{sequenceNo を 6 桁}.wav` とし、会議ごとのメタデータ（`meeting.json`）を同じ会議のディレクトリに置く。`{AppData}` はアプリ専用の内部ストレージ（認証後に使える CE ストレージ）とし、外部ストレージ・共有ストレージは使わない（SEC-DAT-01・04） | MVP | P1 §13、iOS 版 FR-SAV-02 の読み替え |
| FR-SAV-03 | 同じ `meetingId`・`sequenceNo` の Chunk を二重に保存しても結果は 1 つにする。ハッシュが同じなら冪等に成功とし、異なれば競合として記録する | MVP | P1 §11、iOS 版 FR-SAV-03 |
| FR-SAV-04 | 空き容量を監視し、3 段階で縮退する。①想定する録音時間に足りなければ警告する。②さらに少なければ最上位の警告を出し、新しい録音の開始に確認を求める。③書き込みに失敗したら Chunk をメモリに保持して再試行し、利用者が止めるまで録音を止めない。**例外**: メモリの保持が上限（基本設計で決める）に達し、書き込み先がなく未保存の Chunk も保持できなくなったら、NFR-REL-05 の例外として停止する。停止理由は、妨げた原因がすべて空き容量の不足と判定できるときだけ `disk_full` とし、それ以外（権限・破損などの失敗、遅れ、原因の混在、判定できない場合）は `write_failed` とする。停止を知らせる（FR-INT-03 と同じ経路。理由は画面だけに示す）。閾値と空き容量の取り方（`StorageManager.getAllocatableBytes()`・`StatFs` など。§11.10）は基本設計で決める（OQ-08） | MVP | P1 §3.4・§21 の読み替え、iOS 版 FR-SAV-04 の読み替え |
| FR-SAV-05 | メモリ上の未保存の Chunk（書き込みに失敗して保持しているもの、および書き込み待ちが基本設計で決める時間を超えたもの。NFR-REL-04）の件数を表示し、アプリが終了するとそれらが失われることを明示する | MVP | P1 §3.4 の段階 3、iOS 版 FR-SAV-05 |

### 5.5 FIN（停止・確定）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-FIN-01 | 停止の操作で末尾の Chunk を保存して確定する。自動の確定は、Finalization Barrier の条件をすべて満たすときだけ行う。①連番が 0 から欠番なく続く。②すべての Chunk のファイルが存在し、記録した SHA-256 と一致する。③メモリ上の未保存の Chunk が 0 件で、かつ永続化した「未保存の記録」（完成して書き込み待ちの Chunk と、書き込みに失敗してメモリに保持した Chunk の連番・範囲・SHA-256。Chunk が完成した時点で、書き込みを待たずに記録し、正式な名前での保存に成功したら消す）も 0 件である。未保存の記録は再起動後も残る。復旧（FR-RCV-01）では、記録が残る連番ごとに正式な名前のファイルを探し、あれば記録の SHA-256 と照合し、一致したとき（保存の成功の後、記録を消す前に終了した場合）だけ記録を消す。ファイルがない・一致しない Chunk の記録は残し、失われた Chunk として Barrier 不成立の理由になり、例外確定の `lossRecord` に含める。書きかけの一時ファイルから救済した Chunk と記録との照合、部分的に復元した Chunk の扱いと、その記録を消してよい時点は FR-RCV-02 による。Barrier を満たさない会議は FR-FIN-02 の例外確定でだけ確定できる。**未保存の記録そのものを永続化できなかった場合**: ④そのまま終了すると、喪失を再起動後に検出できず、自動の確定を止められない。これは許容し、残る危険とする。⑤記録を永続化できない間は、書き込み待ちの時間によらず FR-SAV-05 の表示を出し、その表示に「未保存の記録も残せていないため、アプリが終了すると、失われたことも後から分からない」を加え、永続化を再試行する。再試行は、その Chunk の記録の永続化に成功するか、Chunk が正式な名前で保存されるか、例外確定（FR-FIN-02）で破棄されるまで、新しい Chunk が完成しない間（割り込みの間、停止の操作の後の確定待ち）も続け、書き込み先が回復した後は利用者の操作を待たずに再試行されるようにする。再試行の契機（一定の間隔、Chunk の保存の再試行に合わせるなど）は基本設計で決める。記録を永続化できない Chunk がなくなったら、⑤で加えた表示（書き込み待ちの時間によらない表示と、加えた文）を外し、FR-SAV-05 の通常の条件の表示に戻す。⑥検出できない喪失は `lossRecord` に記録しない（会議には停止理由 `terminated` などだけが残る） | MVP | P1 §22、iOS 版 FR-FIN-01 |
| FR-FIN-02 | 確定の条件を満たさない会議は「確定待ち」（`stop_requested`）とし、理由（欠番・ハッシュ不一致・未保存の件数）を表示する。利用者は再試行するか、欠落を承知のうえで**例外確定**できる。①例外確定は Barrier の通過として扱わない。状態は `finalized` とし、確定方式（`finalizationMode`。`barrier` か `acknowledged_loss`）を記録する。②欠落の内容（欠番・ハッシュ不一致・ファイル欠損の連番、確定時に破棄したメモリ上の未保存の Chunk の件数と、それぞれの連番・開始サンプル・サンプル数、部分的に復元した Chunk（FR-RCV-02）の連番・未保存の記録の範囲・救済したサンプル数）と承認の日時を `lossRecord` に記録する（未保存の範囲は破棄の前に取る）。③欠番・ファイル欠損・破棄した未保存の Chunk の区間と、部分的に復元した Chunk の救済できなかった末尾（FR-RCV-02）は、空白区間とは別の**欠落区間**とする（録音開始からのサンプル数の中にある）。文字起こしの上で空白区間と区別して表示し（FR-TRV-03）、連結した書き出しでは同じサンプル数の無音で補う（空白区間は補わない）。ハッシュ不一致の Chunk（部分的に復元した Chunk の救済した範囲を含む）は欠落区間に含めず、削除せずに残し、文字起こしの対象から外す（SEC-INT-01）。④一覧と詳細の画面で、例外確定した会議であることを表示する | MVP | P1 §22、Minutes README の「確定を中止」、iOS 版 FR-FIN-02 |
| FR-FIN-03 | 会議の状態は次の状態遷移図に従い、状態と遷移の時刻を永続化する | MVP | P1 §22、P2 §9.6、iOS 版 FR-FIN-03 |

```mermaid
stateDiagram-v2
    [*] --> recording: 同意確認 → 録音開始
    recording --> recording: 割り込み（入力の停止・無音化）→ 空白区間を記録して自動で再開（FR-INT-01・02・04。中断中も recording のまま）
    recording --> stop_requested: 停止操作 / 再開できない割り込み（interruption_unresumed）/ 入力の喪失（no_input）/ 保持の上限（容量不足・書き込み失敗）
    recording --> stop_requested: 強制終了後の起動時復旧
    stop_requested --> finalizing: 末尾 Chunk の保存の試行が終了（成功・失敗とも。保存できなければ Barrier で止まる）
    finalizing --> finalized: Finalization Barrier 通過
    finalizing --> stop_requested: Barrier 不成立（確定待ち）
    stop_requested --> finalized: 欠落を承知した例外確定（FR-FIN-02。lossRecord を記録）
    finalized --> transcribing: 文字起こしジョブ開始
    transcribing --> transcribed: finalized・transcribed から始めた処理（最初の文字起こし・再文字起こし・失敗区間の再試行）で、全 Chunk 処理済み（succeeded・skipped・終端の failed。FR-STT-02）+ 統合完了。失敗区間は transcribed で再試行を待つ
    transcribing --> completed: completed から始めた再文字起こし・失敗区間の再試行の完了（P2。全 Chunk 処理済み（終端の failed を含む）+ 統合完了。失敗区間は completed で再試行を待つ。AI 議事録は保持。FR-STT-02・05）
    transcribed --> transcribing: 失敗区間の再試行（FR-TRV-02。エンジンが使えなければ transcribed のまま待つ。FR-STT-06）
    transcribed --> transcribing: 再文字起こし（新しい版を作る。以前の版は保持。FR-STT-05）
    completed --> transcribing: 再文字起こし・失敗区間の再試行（P2。AI 議事録は保持。エンジンが使えなければ completed のまま待つ。FR-STT-05・06、FR-TRV-02）
    transcribed --> summarizing: AI 要約（P2）
    completed --> summarizing: AI 議事録の再生成（P2。照合に通る最も新しい版の文字起こしを使う。通る版がなければ始めない。FR-SUM-05）
    summarizing --> completed: 要約保存（P2。再生成では新しい版を追加）
    summarizing --> transcribed: 初回の要約の失敗（文字起こしは保持）
    summarizing --> completed: 再生成の失敗（既存の AI 議事録を保持。再試行できる）
    transcribed --> [*]
    completed --> [*]
```

### 5.6 RCV（起動時の復旧）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-RCV-01 | 起動時に、`recording`・`stop_requested`・`finalizing` のまま残った会議を検出し、保存済みの Chunk を検証して確定の処理を再開する。Android では OS によるプロセスの終了（メモリ不足・メモリ上限・省電力機能）が起きやすい前提で扱う（§11.1） | MVP | P1 §23、iOS 版 FR-RCV-01 の読み替え |
| FR-RCV-02 | 書きかけの一時ファイルは、ヘッダを検証・修復し、救済できる範囲を Chunk として復元する。救済できないファイルは削除せずに隔離し、件数を表示する。未保存の記録（FR-FIN-01 の③）が残る連番の一時ファイルは、救済した内容を記録と次のように照合する。①救済した内容の開始サンプルが記録と同じで、SHA-256 も記録と一致すれば、その Chunk を正式な名前で保存し、保存に成功した後に記録を消す（開始サンプルが違えば、SHA-256 が一致しても③とする）。②一致せず、救済した範囲が記録の範囲の先頭の部分（開始サンプルが記録と同じで、サンプル数が記録より少ない）なら、その Chunk を**部分的に復元した Chunk** とし、Chunk の SHA-256 には記録の値（Chunk の全体のもの）を引き継ぐ（救済した内容から計算し直さない）。記録の SHA-256 では救済した範囲を検証できないため、ハッシュ不一致の Chunk として扱う（削除せずに残し、文字起こしの対象から外す。FR-FIN-02 の③、FR-STT-01、SEC-INT-01）。救済できなかった末尾（救済した範囲の終わりから記録の範囲の終わりまで）は欠落区間とする（FR-FIN-02 の③）。記録は消さずに残し、Barrier 不成立の理由とする。記録を消してよいのは、例外確定でその内容（連番・記録の範囲・救済したサンプル数）を `lossRecord` に永続化した後（FR-FIN-02 の②）と、会議の削除（SEC-DAT-05）のときだけとする。③①・②に当たらないもの（開始サンプルが記録と違う・サンプル数が記録より多いなど）は、記録と対応付けずに隔離し（削除しない）、記録は残す（FR-FIN-01 の失われた Chunk として扱う） | MVP | P1 §23、P2 §23、iOS 版 FR-RCV-02 |
| FR-RCV-03 | メタデータのストアが壊れても、`meeting.json` と WAV のヘッダから会議と Chunk の一覧を作り直せる | P2 | P2 §23（`doctor --rebuild`）、iOS 版 FR-RCV-03 |
| FR-RCV-04 | 処理中だった文字起こしのジョブは、起動時に未完了として回収し、再実行する | MVP | P2 §9.3（Sweeper）、iOS 版 FR-RCV-04 |
| FR-RCV-05 | 起動時に前回のプロセスの終了理由（`ApplicationExitInfo`。§11.10）を取得できれば、録音中だった会議の停止理由 `terminated` の内訳として記録する。記録は端末の外へ出さない（D5） | MVP | 新規（Android 固有。FR-INT-05 から派生） |

### 5.7 STT（文字起こし）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-STT-01 | 確定済みの会議を、端末内の音声認識で日本語の文字起こしにする。録音は読むだけで、変更・削除しない。第一候補は OS 標準の端末内認識（`SpeechRecognizer.createOnDeviceSpeechRecognizer()` と、ファイルの音声を渡す `RecognizerIntent.EXTRA_AUDIO_SOURCE`。§11.2）とする。端末内で完結することが保証されない認識（`SpeechRecognizer.createSpeechRecognizer()`、`RecognizerIntent.ACTION_RECOGNIZE_SPEECH` を使って認識の Activity を起動すること、`RecognizerIntent.ACTION_WEB_SEARCH` など）は使わない（SEC-NET-01）。`ACTION_RECOGNIZE_SPEECH` は、端末内の認識の `startListening()` に渡す Intent の action としてだけ使ってよい（静的解析 no_legacy_speech_recognizer。security-requirements.md §10.1）。認識サービスの提供元と対応言語は端末ごとに違うため、実行時に確かめる。保存した Chunk の認識は、認識サービスがファイルの音声入力（`EXTRA_AUDIO_SOURCE`）を受け付けることを確かめてから始める。確かめられなければ、ジョブは開始せずに待つか失敗とし（FR-STT-06）、マイクからの取り込みを始めない。確かめる方法は [transcription.md](../02-basic-design/transcription.md) の BD-STT-05 と §3.4 による（合成した音を渡して確かめる。確認の間に認識サービスがマイクを短い時間開きうることは、説明の後の利用者の操作で始めることを条件とする SEC-PRV-02 の例外とする。UD-15。`checkRecognitionSupport()` の結果はファイル入力への対応を示す値を持たないため、根拠にしない。対応しない認識サービスは、指定を無視してマイクを開くとリファレンスにある。§11.10）。確定のときの検証（FR-FIN-01 の②）に加えて、各 Chunk の音声を認識サービスに渡す直前に、そのファイルの SHA-256 を記録と照合し、一致したときだけその Chunk の認識を始める。一致しなければ認識に渡さず、改ざん・破損として記録し、ハッシュ不一致の Chunk として文字起こしの対象から外す（FR-FIN-02 の③、SEC-INT-01）。部分的に復元した Chunk（FR-RCV-02）は、記録の SHA-256 が Chunk の全体のもので一致しないため、同じく認識に渡さず、文字起こしの対象から外す。録音のファイルとハッシュは変更・削除しない | MVP | P2 §10.1、UD-01、UD-09、iOS 版 FR-STT-01 の読み替え、Web 確認（§11.2） |
| FR-STT-02 | 文字起こしは Chunk 単位のジョブで実行し、ジョブの状態（`pending`・`processing`・`succeeded`・`failed`・`skipped`）・試行回数・エラーの分類を永続化する。中断しても未完了の Chunk から再開する。終端の `failed`（自動の再試行を終えた失敗。上限と分類は基本設計で決める）は処理済みとして数え、会議は処理を始めた状態に応じて進み（`finalized`・`transcribed` から始めた処理は `transcribed`、`completed` から始めた処理（P2）は `completed`。FR-FIN-03 の図）、その区間は失敗区間として利用者の再試行を待つ（FR-TRV-02） | MVP | P2 §9、iOS 版 FR-STT-02 |
| FR-STT-03 | 前の Chunk の末尾（既定 3 秒）を重ねて認識し（Overlap）、重複を統合のときに除く。判定は記録し、画面で確認できる。①Overlap は、直前の連番の Chunk が使え（欠番・ファイル欠損・ハッシュ不一致でない）、間に空白区間がなく、直前の WAV の実際の終わり（開始サンプル + サンプル数）が後続の開始サンプルと一致するときだけ行う（サンプル番号の連続だけでは判定しない。空白区間があれば理由は `gap`、終わりと開始が合わなければ `discontinuous`）。エンジンが単語の時刻を返さない場合も、重ねた部分の結果を除けないので行わない（理由は `no_word_timing`）。②条件を満たさなければ Overlap なしで、後続の Chunk を先頭から通常どおり認識する（後続の先頭を空白・欠落として扱わない）。③境界ごとに判定を記録し、Overlap なしの理由（`missing`・`file_missing`・`hash_mismatch`・`gap`・`discontinuous`・`first_chunk`・`no_word_timing`）も記録する | MVP | P1 §3.10、P2 §10.3・§11.3、iOS 版 FR-STT-03 |
| FR-STT-04 | セグメントは `(版番号, chunk, segmentIndex)` で一意とする。同じ版の中では `(chunk, segmentIndex)` で一意。版をまたぐ参照は版番号と組にする | MVP | P2 §10.5、iOS 版 FR-STT-04 |
| FR-STT-05 | 確定文字起こしは版番号付きで保存し、再実行すると新しい版を作り、以前の版を残す。再文字起こしは `transcribed`・`completed`（P2）から `transcribing` へ遷移し、新しい版ができるまで以前の版を表示する（表示するのは SEC-INT-03 の照合に通る版のうち最も新しい版で、それより新しい版が使えなければ、その版番号と理由を併せて示す。通る版がなければ本文を表示せず、理由を示す）。完了したら元の状態（`transcribed` または `completed`）へ戻る。`completed` から再実行しても既存の AI 議事録は削除しない。各 AI 議事録はもとにした文字起こしの版番号を記録し、もとにした版が表示中の版より古ければそのことを表示する。AI 議事録の作り直しは FR-SUM-05 | MVP | P2 §11、iOS 版 FR-STT-05 |
| FR-STT-06 | 音声認識が使えない状態（認識サービスがない・日本語のモデルが未取得・ファイル入力に非対応・一時的な失敗）では、会議を開始前の状態のまま待たせ、理由を表示する（最初の文字起こしは `finalized`、再文字起こしは `transcribed`（P2 は `completed` も）、失敗区間の再試行は `transcribed`（P2 は `completed` も）のまま。状態は変えない）。録音と確定には影響させない | MVP | P2 §5.3、Invariant 3、iOS 版 FR-STT-06 の読み替え |
| FR-STT-07 | 日本語のモデルが端末にない場合は、OS 標準の取得の手順（`SpeechRecognizer.triggerModelDownload()`。§11.2）を利用者の明示の操作で始める。始める前に「OS の音声認識サービスが音声認識モデルをダウンロードします。会議のデータは送信されません」と説明する（SEC-NET-03） | MVP | P2 §7.4 の読み替え、iOS 版 FR-STT-07 の読み替え |
| FR-STT-08 | セグメントごとの信頼度を取得できれば保存し、信頼度の低いセグメントを区別して表示する（単語ごとの信頼度の要求は API 34 から。§11.2） | MVP | P1 §3.8、P2 §18、iOS 版 FR-STT-08 |
| FR-STT-09 | 使ったエンジン（認識サービスのパッケージ名と版。端末内の認識に使われるサービスを 1 つに決められなければ、推測せずに、導入されている認識サービスの一覧を一覧として記録する。[transcription.md](../02-basic-design/transcription.md) §3.1）・言語・OS の版とセキュリティパッチを文字起こしの版ごとに記録し、表示中の版の情報を常に表示する | MVP | P1 §3.8、P2 §18、iOS 版 FR-STT-09 の読み替え |
| FR-STT-10 | VAD スコアの低い Chunk はスキップの候補とし、`skipped` として記録する。原音は消さない。利用者は手動で文字起こしできる | P2 | P1 §3.2、P2 §13、Invariant 7、iOS 版 FR-STT-10 |
| FR-STT-11 | OS 標準の端末内認識が使えない端末のための代替エンジン（候補: whisper.cpp・sherpa-onnx。モデルのライセンスも確認する）。候補の比較は [transcription.md](../02-basic-design/transcription.md) §3.5 による（UD-09）。利用者の端末で OS 標準の日本語の端末内認識（ファイル入力）が使えないと分かったら、MVP に繰り上げる（UD-14。判定は OQ-05）。ML Kit GenAI は既定では採用しない（UD-09、SEC-NET-06） | P2 | P2 §7.2、UD-09、iOS 版 FR-STT-11 の読み替え |
| FR-STT-12 | 文字起こしの開始は設定（FR-SET-02）で切り替える。自動開始（既定で有効）なら確定の直後に始め、無効なら利用者の指示で始める。自動開始のときに別の会議を録音中なら、すぐには始めずに待ち行列に入れ、その録音が終わってから始める（NFR-PWR-02） | MVP | 新規、iOS 版 FR-STT-12 |
| FR-STT-13 | 端末が高温のとき（`PowerManager.getCurrentThermalStatus()` が `THERMAL_STATUS_SEVERE` 以上。§11.10）や省電力モードのときは、文字起こしの開始を延期し、そのことを表示する。利用者が明示すれば実行できる | MVP | P2 §5.2 の読み替え、iOS 版 FR-STT-13 の読み替え |

### 5.8 TRV（文字起こしの表示）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-TRV-01 | 文字起こしを時刻付きで表示し、セグメントをタップするとその時刻から原音を再生する | MVP | P2 §18、iOS 版 FR-TRV-01 |
| FR-TRV-02 | 失敗した区間を表示し、区間ごとに再試行できる | MVP | P2 §18、iOS 版 FR-TRV-02 |
| FR-TRV-03 | 空白区間（FR-INT-01）と欠落区間（FR-FIN-02）を区別して表示する | MVP | FR-INT-01・FR-FIN-02 から派生、iOS 版 FR-TRV-03 |

### 5.9 SUM（AI 議事録）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-SUM-01 | 確定文字起こしから、端末内の LLM で要約・論点・決定事項・アクションアイテムを作る。候補は Gemini Nano（AICore 経由。ML Kit GenAI）と、OSS の推論ランタイム（llama.cpp など）と公開モデルの組み合わせ。ML Kit は Google へ診断データを送るため、採否はオーナーが判断する（OQ-06）。端末の外のモデル（Gemini API・Firebase AI Logic・クラウドへ切り替わるハイブリッド推論を含む）は使わない（SEC-NET-02） | P2 | P2 §12、UD-01、iOS 版 FR-SUM-01 の読み替え |
| FR-SUM-02 | LLM のコンテキスト長を実行時に取得し、超える場合は分割して要約し、統合する（Map-Reduce） | P2 | P2 §12.3、iOS 版 FR-SUM-02 |
| FR-SUM-03 | 出力は構造化したスキーマで検証する。各項目は根拠のセグメント ID（`sourceSegmentIds`）を持ち、実在しない ID を含む項目は除外して `rejected` に保持し、件数を警告する。除外した項目は利用者が確認して手動で採用できる | P2 | P1 §3.8、P2 §12.5、iOS 版 FR-SUM-03 |
| FR-SUM-04 | 担当者と期限は、文字起こしに出てくる表現だけから採る。AI に人名を推定させない | P2 | P2 §12.5、Invariant 9、iOS 版 FR-SUM-04 |
| FR-SUM-05 | AI 議事録は版で管理し、再生成は新しい版の追加とする。以前の版との差分を表示する。再生成は、その時点で SEC-INT-03 の照合に通る確定文字起こしの版のうち最も新しい版（表示中の版。FR-STT-05）を使い、`completed` から `summarizing` へ遷移する。それより新しい版が照合に通らなければ、その版番号と理由（ハッシュ不一致・記録なし）を併せて示す。照合に通る版がなければ再生成を始めず（`completed` のまま）、理由と、再文字起こしで回復できることを示す。各版はもとにした文字起こしの版番号を記録する（もとにした版が表示中の版より古ければ、そのことを表示する。FR-STT-05）。失敗したら既存の版を残して `completed` に戻り、再試行できる | P2 | P2 §12.7、iOS 版 FR-SUM-05 |
| FR-SUM-06 | 使ったモデルと、既知の弱点の注記を常に表示する | P2 | P1 §3.8、P2 §12.6、iOS 版 FR-SUM-06 |
| FR-SUM-07 | 端末内の LLM が使えない端末（Gemini Nano・AICore に非対応、ブートローダーのアンロックなど）では要約を無効にし、理由を表示する。文字起こしまでは影響を受けない | P2 | Invariant 2、iOS 版 FR-SUM-07 の読み替え、Web 確認（§11.6） |

### 5.10 NOT（手動ノート）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-NOT-01 | 会議ごとに利用者が編集できるノートを持つ。AI とバックグラウンドの処理はノートに書き込まない | P2 | P2 §19、Invariant 6、iOS 版 FR-NOT-01 |
| FR-NOT-02 | AI 議事録からノートへの反映は、「先頭に追加」「差分を見る」「破棄」の操作だけで行う。新しい AI 議事録ができてもノートは変えず、通知だけする | P2 | P2 §19、iOS 版 FR-NOT-02 |
| FR-NOT-03 | 編集のたびに自動で保存する（debounce 1〜2 秒）。編集が続いても、最後の保存から最大保存間隔 5 秒を超える前に保存する。正常な終了とバックグラウンドへの遷移（Lifecycle の `ON_STOP`）では待たずに直ちに保存する（flush）。強制終了で失いうるのは最後の保存より後の編集で、上限は 5 秒分。**この上限は保存が成功している間だけの保証**とする。保存が遅れて完了を待っている間は保証せず、期限も定めない（その間に終了すると、最後に完了した保存より後を失いうる）。完了待ちの間の編集が残れば、成功の後も保証を止めたままにし、すべて保存できたら保証に戻る。完了待ちは失敗ではないので、失敗の表示は出さない。**失敗したとき**: ①未保存の編集をメモリに保持し、編集を続けられる。②直ちに表示する（最後に保存できた時刻・未保存の編集があり終了すると失われること・利用者がすべきこと（空き容量の確保など）。NFR-UX-04）。③最大保存間隔ごとの自動の再試行、表示の「再試行」、バックグラウンドへの遷移で再試行する。④失敗している間は上限を保証しない。利用者は未保存の内容をコピー（SEC-PLT-01 の型を通す）して退避できる。⑤成功したら「最後に保存できた時刻」を更新し、未保存が残れば表示と保証の停止を続け、すべて保存できたら表示を消して 5 秒の保証に戻る | P2 | P2 §19、iOS 版 FR-NOT-03 の読み替え |
| FR-NOT-04 | 文字起こしのセグメントを選び、ノートへ引用できる | P2 | P2 §19 の読み替え、iOS 版 FR-NOT-04 |
| FR-NOT-05 | ノートは録音から作り直せない独立した原本として扱う。①会議のディレクトリにノート単独のファイルとして保存し、ストアが壊れても復元できる（FR-RCV-03）。②再生成・再確定でノートのファイルを変更・削除しない（削除は FR-MTG-03 だけ）。③明示の操作で Markdown として書き出せる（FR-EXP-03 の表示を伴う） | P2 | 新規（§1.3 の例外）、iOS 版 FR-NOT-05 |

### 5.11 MTG（会議の一覧と管理）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-MTG-01 | 会議を新しい順に一覧し、タイトル・日時・長さ・状態（録音中・確定待ち・文字起こし中・完了など）を表示する | MVP | P2 §18、iOS 版 FR-MTG-01 |
| FR-MTG-02 | タイトルは録音の前にも後にも編集できる。未入力なら日時から既定の名前を付ける | MVP | Minutes の UI、iOS 版 FR-MTG-02 |
| FR-MTG-03 | 確認のうえで会議を削除し、録音・文字起こし・要約・ノート・一時ファイルをすべて消す（SEC-DAT-05） | MVP | 新規、iOS 版 FR-MTG-03 |
| FR-MTG-04 | タイトルと本文で会議を検索する | P2 | 新規、iOS 版 FR-MTG-04 |

### 5.12 EXP（書き出し）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-EXP-01 | 明示の操作で録音（Chunk の WAV 一式、または連結した 1 ファイル）を書き出す。複数のファイルは 1 つのアーカイブ（ZIP）にまとめる。方式（共有シートか、ストレージ アクセス フレームワークで保存先を選ぶか）は基本設計で決める（OQ-07） | MVP | Minutes README の ZIP 書き出し、iOS 版 FR-EXP-01 の読み替え |
| FR-EXP-02 | 文字起こしをテキスト（タイムスタンプ付き）または Markdown で書き出す | MVP | 新規、iOS 版 FR-EXP-02 |
| FR-EXP-03 | 書き出しの前に「書き出したファイルは本アプリの保護の外に出ます」と表示する（SEC-DAT-06） | MVP | P1 §3.9、iOS 版 FR-EXP-03 |
| FR-EXP-04 | メモリにしかない未保存の Chunk を、緊急の書き出しで保存できる | MVP | P1 §3.4（`exportMemoryBacklog()`）、iOS 版 FR-EXP-04 |

### 5.13 SET（設定）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| FR-SET-01 | 端末の対応状況を表示する: 端末内の音声認識の可否と提供元・日本語のモデルの有無・端末内 LLM の可否（P2）・空き容量・録音データの使用量・通知の権限・バッテリー最適化の状態 | MVP | P2 §7.1 の読み替え、iOS 版 FR-SET-01 の読み替え |
| FR-SET-02 | 確定後の自動文字起こし（FR-STT-12）のオンとオフを切り替える | MVP | FR-STT-12 から派生、iOS 版 FR-SET-02 |
| FR-SET-03 | 失いうる音声の上限（NFR-REL-04）、保存の場所、Google のバックアップと端末間の移行から除外していること、アンインストールと「ストレージを消去」で録音が消えることを明記する。P2 で手動ノートも同様であること（Markdown の書き出しが要る）を加える | MVP | P1 §3.5・§20、iOS 版 FR-SET-03 の読み替え |
| FR-SET-04 | アプリのロック（生体認証、または画面ロックの PIN・パターン・パスワード）を任意で設定できる（SEC-APP-02） | P2 | SEC-APP-02 から派生、iOS 版 FR-SET-04 の読み替え |
| FR-SET-05 | 省電力の状態（バッテリー最適化・省電力モード）と、録音が止められる危険と対処を表示する（FR-INT-08） | MVP | 新規（Android 固有。FR-INT-08 から派生） |

## 6. 非機能要件（NFR）

### 6.1 REL（信頼性）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| NFR-REL-01 | 60 分の連続録音（画面オフ・ロック・バックグラウンド・Doze を含む）で、連番が欠けず、各 Chunk が単独で再生でき、SHA-256 が一致する | MVP | P1 §24.2、iOS 版 NFR-REL-01 の読み替え |
| NFR-REL-02 | 120 分の録音から文字起こしの完了まで、手動の再試行なしに完走する | P2 | P2 §29 Step 2-i、iOS 版 NFR-REL-02 |
| NFR-REL-03 | 文字起こし中に強制終了しても、再起動後に未完了のジョブから再開し、セグメントが重複しない | MVP | P2 §26.4、iOS 版 NFR-REL-03 |
| NFR-REL-04 | 録音中の強制終了・クラッシュ・OS によるプロセスの終了で失う音声は、直近の未保存の区間で、上限は 1 Chunk（30 秒）とする。短くする策（書きかけのファイルへの逐次の追記など）は基本設計で検討する（OQ-09）。**この上限は、完成した Chunk の書き込みが滞りなく終わっている間（書き込み待ち・保持中の Chunk がない間）の保証**とする。完成した Chunk が書き込み待ちのまま残っている間（書き込みの遅れ）と、書き込みに失敗してメモリに保持している間は、録音中の区間に加えて、書き込み待ち・保持中の分（件数の上限は基本設計）を追加で失いうる。その間は 1 Chunk の上限を保証せず、FR-SAV-05 で明示する（書き込み待ちは基本設計で決める時間を超えたら表示する）。表示は、書き込み待ち・保持中の Chunk がすべて保存されるまで消さない。すべて保存されたら保証に戻る | MVP | P1 §3.5、iOS 版 NFR-REL-04 の読み替え |
| NFR-REL-05 | どの縮退の状態でも、利用者の操作なしに録音を止めない。例外は、入力がない・書き込み先がないなど、物理的に続けられない場合だけとする | MVP | P1 §3.4、iOS 版 NFR-REL-05 |

### 6.2 PRF（性能）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| NFR-PRF-01 | 音声入力の処理（`AudioRecord` から読み出す専用のスレッド）では、メモリの確保・ロックの待ち・ファイルの入出力・メインスレッドとの同期の待ちをしない | MVP | P1 §14.2、iOS 版 NFR-PRF-01 の読み替え |
| NFR-PRF-02 | 録音開始（同意確認の後）から取り込みの開始までの時間を実測する。目標は 1 秒以内（保証しない） | MVP | P1 §5 の流儀、iOS 版 NFR-PRF-02 |
| NFR-PRF-03 | 文字起こしの実時間比を端末・エンジンごとに記録する（保証しない） | MVP | P2 §6・§27、iOS 版 NFR-PRF-03 |
| NFR-PRF-04 | 60 分の会議でも一覧と文字起こしの表示が滑らかに動く（長いリストは遅延して読み込む。Compose の Lazy 系の部品） | MVP | 新規、iOS 版 NFR-PRF-04 の読み替え |

### 6.3 CAP（容量）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| NFR-CAP-01 | 1 時間あたり約 110 MiB（16 kHz × 16 bit × モノラル）を前提に、警告の閾値を計算する | MVP | P1 §26、iOS 版 NFR-CAP-01 |
| NFR-CAP-02 | 会議ごとと全体の使用量を設定画面に表示する | MVP | 新規、iOS 版 NFR-CAP-02 |
| NFR-CAP-03 | 可逆圧縮での保存（WAV の SHA-256 は残す）を検討する | P3 | P2 §22、iOS 版 NFR-CAP-03 |

### 6.4 PWR（電力・熱）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| NFR-PWR-01 | 60 分の録音での電池の消費と温度の状態の推移を実測する（保証しない） | MVP | P1 §5 の流儀、iOS 版 NFR-PWR-01 |
| NFR-PWR-02 | 録音中は重い処理（文字起こし・要約）をしない。例外は、録音の開始時に中止を指示したが止める手段のない実行の残りだけとする（録音の開始を待たせず、新しい処理を始めず、結果を使わず、発生を記録する） | MVP | P2 §20、iOS 版 NFR-PWR-02 |
| NFR-PWR-03 | 長い文字起こしは OS のバックグラウンド処理の仕組み（フォアグラウンドサービス）を使い、端末の状態（温度・電池・省電力・Doze）に従う。①API 34 では `dataSync` を使い、実行時間の上限はない。②API 35 以上では `mediaProcessing` を使い、背面で動けるのは 24 時間に合計 6 時間までとなる（§11.10.2）。背面で認識を拒まれたり OS に打ち切られたりしたら止まり、前面に戻ったら未完了の Chunk から自動で続ける（OQ-03、[transcription.md](../02-basic-design/transcription.md) の BD-STT-10） | MVP | 新規、iOS 版 NFR-PWR-03 の読み替え |

### 6.5 UX（使い勝手）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| NFR-UX-01 | フォントサイズの拡大（sp）・TalkBack・ダークテーマに対応する。録音の開始と停止のボタンは TalkBack で一意に読み上げられる | MVP | 新規、iOS 版 NFR-UX-01 の読み替え |
| NFR-UX-02 | 録音の状態は色だけに頼らず、文字とアイコンでも示す | MVP | 新規、iOS 版 NFR-UX-02 |
| NFR-UX-03 | アプリの外でも録音中であることを確かめられる。①録音中はフォアグラウンドサービスの常駐通知で、ロック画面に状態（録音中・中断中）と経過時間だけを出す（公開用の通知。タイトル・停止理由などほかの会議のデータは出さない。D3 のうち表示してよいのは、security-requirements.md §1.1 の例外の経過時間だけ）。②Live Updates（API 36.1 以上。§11.8）を使うかは基本設計で決める（OQ-04）。③通知の権限がないと通知が出ないため、アプリ内の表示と OS のマイクのインジケータで確かめられることを条件とし、そのことを設定画面に明記する。経過時間は D3 の例外として表示してよい（SEC-PLT-07） | MVP | 新規、iOS 版 NFR-UX-03 の読み替え、Web 確認（§11.8） |
| NFR-UX-04 | エラーの表示には「何が起きたか」「録音は無事か」「利用者がすべきこと」を含める | MVP | P1 §3.6、iOS 版 NFR-UX-04 |

### 6.6 L10N（言語）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| NFR-L10N-01 | 画面は日本語を基本とし、文字列は文字列リソース（`res/values/strings.xml`。既定の言語を日本語にする）で管理する | MVP | 新規、iOS 版 NFR-L10N-01 の読み替え |
| NFR-L10N-02 | 文字起こしは日本語を既定とし、ほかの言語は P2 以降で扱う | MVP | 新規、iOS 版 NFR-L10N-02 |

### 6.7 MNT（保守性）

| ID | 要件 | フェーズ | 出典 |
| --- | --- | --- | --- |
| NFR-MNT-01 | Kotlin のコンパイラーの警告をゼロに保つ（警告をエラーとして扱う）。Android Lint の警告もゼロにする。コルーチンは構造化された並行性に従う（`GlobalScope` を使わない） | MVP | 新規、iOS 版 NFR-MNT-01 の読み替え |
| NFR-MNT-02 | 録音・保存・文字起こし・要約の各層は interface で境界を切り、テストで差し替えられるようにする（TST-GEN-04） | MVP | Minutes CLAUDE.md「タイマーは依存注入する」、iOS 版 NFR-MNT-02 |
| NFR-MNT-03 | 外部の依存は最小限にし、OS 標準を優先する。追加は [dependencies-and-costs.md](dependencies-and-costs.md) §4 の手順に従う | MVP | UD-05、iOS 版 NFR-MNT-03 |
| NFR-MNT-04 | 設計書と実装を同期させる（コード片を変えたら、同じ作業で実装と本文も直す） | MVP | Minutes CLAUDE.md §3、iOS 版 NFR-MNT-04 |
| NFR-MNT-05 | メタデータのスキーマは版で管理し、更新のときは既存のデータを失わずに移行する | MVP | P2 §8.2、iOS 版 NFR-MNT-05 |

## 7. 不変条件（INV）

Minutes P2 §25 の Invariant 1〜10 を変えずに継承する。

| ID | Minutes の Invariant | Android 版での意味 | 主な担保要件 | 出典 |
| --- | --- | --- | --- | --- |
| INV-01 | Live STT failure ≠ Recording failure | 録音中の文字起こし（P3）が失敗しても録音は止まらない。録音の経路は文字起こしの状態を参照しない | FR-REC-05、NFR-PWR-02 | P2 §25 Invariant 1、iOS 版 INV-01 |
| INV-02 | AI failure ≠ Transcript loss | AI 議事録の失敗で文字起こしを失わない | FR-SUM-03・07 | P2 §25 Invariant 2、iOS 版 INV-02 |
| INV-03 | STT failure ≠ Recording loss | 文字起こしは録音を読むだけで、失敗しても録音を失わない | FR-STT-01・06 | P2 §25 Invariant 3、iOS 版 INV-03 |
| INV-04 | Queue failure ≠ Job metadata loss | ジョブの状態は永続化した表だけが記録であり、実行のきっかけ（フォアグラウンドサービスなど）が失われてもジョブは失われない | FR-STT-02、FR-RCV-04 | P2 §25 Invariant 4、iOS 版 INV-04 の読み替え |
| INV-05 | Duplicate delivery ≠ Duplicate transcript | 同じ処理が重複して届いてもセグメントは重複しない | FR-STT-04、FR-SAV-03 | P2 §25 Invariant 5、iOS 版 INV-05 |
| INV-06 | AI regeneration ≠ Manual note overwrite | AI 議事録を作り直しても手動ノートは上書きされない | FR-NOT-01・02 | P2 §25 Invariant 6、iOS 版 INV-06 |
| INV-07 | VAD false negative ≠ Original audio loss | VAD が誤って無音と判定しても原音は消えない | FR-STT-10 | P2 §25 Invariant 7、iOS 版 INV-07 |
| INV-08 | Browser tab hidden ≠ timer-based recording failure | 画面オフ・ロック・バックグラウンド・Doze で録音が壊れない。時刻はサンプル数で数え、タイマーに依存しない | FR-REC-04・05 | P2 §25 Invariant 8 の読み替え、iOS 版 INV-08 の読み替え |
| INV-09 | Speaker source ≠ Speaker identity | 入力経路は話者ではない。話者分離（P3）の ID はラベルであり、名前は利用者が付ける | FR-SUM-04、FR-REC-08 | P2 §25 Invariant 9、iOS 版 INV-09 |
| INV-10 | Queue ≠ Source of Truth | ジョブの表が消えても録音から作り直せる | FR-RCV-03 | P2 §25 Invariant 10、iOS 版 INV-10 |

## 8. Minutes・iOS 版・Android の対応表

Android の列は候補であり、決定は基本設計の `BD-xxx-nn` で行う。

| 領域 | Minutes（Web） | iOS 版（基本設計の決定） | Android の候補 | 注意点 |
| --- | --- | --- | --- | --- |
| 音声の取得 | AudioWorklet + pcm-chunker | AVAudioEngine の入力 tap（ネイティブ形式）とロックなしのリングバッファ | `AudioRecord`（ネイティブのサンプルレート。専用のスレッドで読み出す）とリングバッファ。AAudio・Oboe も候補 | NFR-PRF-01 |
| リサンプリング | 自作の FIR（Blackman 窓）と分数位相の補間 | AVAudioConverter。不合格なら自作の FIR | 自作の FIR（Minutes の移植）、または 16 kHz で入力を開いて OS の変換に任せる（TST-AUD-02 で検証） | 入力経路でサンプルレートが変わる |
| 一時保存・恒久保存 | IndexedDB → 常駐サーバーと SQLite | アプリ内のファイルと OS 同梱の SQLite（薄い自作のラッパー） | 内部ストレージ（CE）のファイルとメタデータ（OS 同梱の SQLite と薄いラッパー、または Room。OQ-02） | 原本はファイルで、DB は作り直せる索引とする。OQ-02 は OS 同梱の SQLite と薄い自作のラッパーに決めた（[storage.md](../02-basic-design/storage.md) の BD-STO-01） |
| 録音の継続 | タブが非表示でも Worklet が動く | Background Modes の `audio` | マイク種別のフォアグラウンドサービス（前面から開始） | FR-REC-05。メーカーの省電力機能（OQ-13） |
| 入力の中断 | `MediaStreamTrack` の `ended` | オーディオの割り込み・経路の変更・メディアサービスのリセット | 入力の停止・無音化の通知（`AudioManager.AudioRecordingCallback`）、経路の変更（`AudioDeviceCallback`）、`ERROR_DEAD_OBJECT` | 無音化では入力が止まらず無音が届く（OQ-11） |
| ページ・画面の離脱 | `beforeunload`・`pagehide` | scenePhase。強制終了は検知できない前提 | Lifecycle（`ON_STOP`）。プロセスの終了は検知できない前提で、`ApplicationExitInfo` で事後に理由を取る | FR-RCV-05 |
| 容量の逼迫 | IndexedDB のクォータで 3 段階 | 重要な用途向けの空き容量 | `StorageManager.getAllocatableBytes()`・`StatFs`（§11.10） | OQ-08。開始の前は `getAllocatableBytes()`、録音中は `StatFs` に決めた（storage.md の BD-STO-06） |
| 異常終了後の復旧 | IndexedDB を走査 | 起動時に会議のディレクトリとメタデータを照合 | 同じ（照合の関数を DB の作り直しと共用する） | FR-RCV 群 |
| 文字起こし | faster-whisper（サーバー） | SpeechAnalyzer・SpeechTranscriber。代替は WhisperKit（P2） | `SpeechRecognizer` の端末内認識（ファイル入力）。代替は whisper.cpp・sherpa-onnx（P2 または繰り上げ） | 言語のモデルは認識サービスが取得する（SEC-NET-03） |
| VAD | RMS の簡易判定と Silero | RMS の簡易判定 | RMS の簡易判定（録音時） | — |
| ジョブの基盤 | SQLite の `processing_jobs`（lease・retry・sweeper） | 永続化したメタデータ上のジョブ表と起動時の回収、継続処理のタスク | 永続化したメタデータ上のジョブ表と起動時の回収、フォアグラウンドサービス（背面の実行） | ジョブ表が正（INV-04）。OQ-03 |
| 要約（P2） | Ollama | Foundation Models（端末内だけ） | Gemini Nano（AICore）、または OSS のランタイム | OQ-06 |
| 手動ノート（P2） | BlockNote | SwiftUI のテキスト編集 | Compose のテキスト編集 | AI は書き込まない |
| 外部通信の遮断 | CSP・`assertLocalHost()`・`redirect: "error"` | 通信のコードを持たないことと静的解析 | INTERNET 権限を宣言しない（マージ後のマニフェストを検査）ことと静的解析 | SEC-NET 群 |
| ロック画面の表示 | — | Live Activity | フォアグラウンドサービスの常駐通知。API 36.1 以上は Live Updates | OQ-04 |
| 認証トークン | 起動ごとのトークン（0600） | 不要。将来は Keychain | 不要。将来は Android Keystore | SEC-KEY-01 |
| System Audio | `getDisplayMedia` | 対象外 | 対象外（§3.2） | — |
| 配布 | ブラウザで開く | 無料の Personal Team | ADB で自分の端末へ導入（署名の期限切れなし） | CON-02 |

## 9. 制約・前提（CON）

| ID | 内容 | 出典 |
| --- | --- | --- |
| CON-01 | minSdk は 34（Android 14）、targetSdk と compileSdk は 37（Android 17）とする。minSdk を下げる場合は、端末内の音声認識の API（ファイル入力は API 33、単語の時刻は API 34。§11.2）の提供条件を再確認する | UD-03 |
| CON-02 | 配布は ADB による自分の端末への導入だけとする。ADB での導入が開発者認証の対象外であることは公式のヘルプで確認した（§11.7）。署名の期限切れはない。Google Play・限定配布アカウントは使わない。2027 年の全世界への拡大の後も ADB による導入が使えるかは OQ-15 で見張る | UD-02、Web 確認（§11.7） |
| CON-03 | 対象はスマートフォンだけとする。マニフェストの機種の宣言（`<uses-feature>`・`<supports-screens>`・`<compatible-screens>`）はストアでの絞り込みに使われ、OS は導入の前に照合しない（§11.10）。ADB で導入する場合は機種を制限できないため、対象外の機種では動作を保証しない | UD-03 |
| CON-04 | 言語は Kotlin、画面は Jetpack Compose（View 系の UI 部品は保守モード。§11.1）、ビルドは Gradle と Android Gradle Plugin とする。版は開発環境の基本設計で確認して記録する | 新規、Web 確認（§11.1） |
| CON-05 | P2 の要約は、端末内の LLM が使える端末に限る | Web 確認（§11.6）、iOS 版 CON-05 の読み替え |
| CON-06 | 利用者は 1 名とする。アカウントとログインはない。Android のマルチユーザー・仕事用プロファイルは特別には扱わない | P1 §3.1、iOS 版 CON-06 の読み替え |
| CON-07 | サードパーティー製品は無償のものに限る。費用が発生するものは、オーナーの確認を得てから採用する | UD-05 |
| CON-08 | 開発環境は Android Studio（安定版）・Android SDK・JDK とする。版は基本設計の着手時に確認して記録する。2026-12-06 に、開発機（Intel Mac）に Android Studio 2026.2・Android SDK（Platform 37）・JDK 21 が入っていることを確かめた（版の一覧は §11.10） | UD-05 |
| CON-09 | **最初の実録音の前に、applicationId とリリースの署名の鍵を確定する**。applicationId が変わるとアプリのデータ領域が別のものになり、署名の鍵が変わると上書きで更新できず、アンインストール（＝録音の消失）が要る。確定した後は変えない。デバッグビルドは別の applicationId（接尾辞を付ける）にして実データを入れない（SEC-APP-03） | CON-02・SEC-DAT-03 から派生 |

## 10. 断定しない事項

| 事項 | 断定しない理由 | 担保の方法 |
| --- | --- | --- |
| 画面オフ・ロック・Doze の間も録音が途切れない | OS の資源管理・メーカー独自の省電力機能・メモリ上限に左右される | 60 分の実機試験（TST-DEV-01・13）。途切れた区間は空白区間として記録する |
| 入力の無音化を検出できる時刻の精度 | OS の通知が遅れうる | 実機で検出の遅れを記録する（TST-INT-08） |
| Bluetooth 機器のマイクの音声が録音にまったく入らない | 入力の指定が守られる保証がなく、経路の変化は後から通知され、OS はフレームごとの入力元を示さない（§11.10.2） | 検出した後の音声を捨てて空白区間にする（FR-INT-03）。残った長さを実機で記録する（TST-DEV-04） |
| 割り込みの後に自動で再開できる | 割り込みの種類と OS の判断に左右される | 再開できなかった回数と理由を記録する（FR-INT-02・05） |
| 端末内の音声認識の日本語の精度・速度・ファイル入力への対応 | 端末と認識サービスの提供元で違う | エンジンと端末ごとに実時間比と信頼度を記録する（NFR-PRF-03、TST-STT-07）。使えなければ代替エンジンを MVP に繰り上げる（UD-14、OQ-05） |
| 端末内の LLM が常にスキーマに従う（P2） | モデルの出力は確率的である | スキーマの検証と `rejected`（FR-SUM-03） |
| 長い文字起こしがバックグラウンドで完了する | Doze・実行時間の上限・省電力に左右される | Chunk 単位で再開する（FR-STT-02）。TST-DEV-11 |
| リサンプリングの品質 | OS の変換器と自作の実装で違う | TST-AUD-02 の基準で判定する |
| 電池の消費と発熱 | 端末と使い方に左右される | 実測して記録する（NFR-PWR-01） |
| ロック画面の常駐通知・Live Updates の見え方 | 機種と OS の版で違う | 実機で確かめる（TST-DEV-12） |

## 11. 確認済みの技術情報

確認日は、§11.1〜11.8 が 2026-12-02（§11.7・11.8 の訂正は 2026-12-06）、§11.10 が 2026-12-06（行に別の確認日を書いたものを除く）。3 か月以上経ったら、設計の着手時に再確認する（[../README.md](../README.md) §4）。

### 11.1 Android 17

- API レベルは 37。2026 年 6 月に安定版になった。
- 端末の RAM に応じたアプリごとのメモリの上限を厳格に適用し、上限を超えたプロセスは終了される（FR-RCV-01、NFR-REL-04）。
- API 37 を対象とするアプリは、大画面（最小幅 600dp 以上）で画面の向きとサイズ変更の制限が無視される（FR-REC-09）。
- View 系の UI 部品は保守モードになった（CON-04）。
- 出典: <https://developer.android.com/blog/posts/android-17-is-here>、<https://android-developers.googleblog.com/2026/06/Android-17.html>

### 11.2 音声認識（SpeechRecognizer・RecognizerIntent）

| API | 追加された API レベル | 本書での使い方 |
| --- | --- | --- |
| `SpeechRecognizer.createOnDeviceSpeechRecognizer()`・`isOnDeviceRecognitionAvailable()` | 31 | 端末内の認識（FR-STT-01） |
| `SpeechRecognizer.checkRecognitionSupport()`・`triggerModelDownload(Intent)` | 33 | 対応言語の確認とモデルの取得（FR-STT-06・07） |
| `SpeechRecognizer.triggerModelDownload(Intent, Executor, ModelDownloadListener)` | 34 | モデルの取得の進み具合の受け取り（FR-STT-07） |
| `RecognizerIntent.EXTRA_AUDIO_SOURCE`（開いた音声源の `ParcelFileDescriptor`）と `EXTRA_AUDIO_SOURCE_SAMPLING_RATE`・`EXTRA_AUDIO_SOURCE_CHANNEL_COUNT`・`EXTRA_AUDIO_SOURCE_ENCODING`、`EXTRA_SEGMENTED_SESSION` | 33 | 保存した Chunk の認識（FR-STT-01） |
| `RecognizerIntent.EXTRA_REQUEST_WORD_TIMING`・`EXTRA_REQUEST_WORD_CONFIDENCE` | 34 | 時刻と信頼度（FR-STT-08） |

- `SpeechRecognizer` のリファレンスには、（通常の）実装は音声をリモートのサーバーへ送って認識する可能性が高い、とある。このため、端末内の認識だけを使い（FR-STT-01）、端末内で完結しない認識は使わない（SEC-NET-01）。
- 2026-12-30 の時点で、公開のリファレンスは `createOnDeviceSpeechRecognizer()` と `isOnDeviceRecognitionAvailable()` を API レベル 10000（開発中の版を表す番号）で非推奨とし、`EXTRA_PREFER_OFFLINE` を付けた通常の認識を勧めている。`EXTRA_PREFER_OFFLINE` は認識サービスによっては効果がないので、これには替えない（SEC-NET-01）。API 37 の SDK では非推奨ではない。targetSdk を上げる前に確かめる（[transcription.md](../02-basic-design/transcription.md) の BD-STT-02）。
- `RecognizerIntent` の各定数の追加の API レベルは、リファレンスの各定数の「Added in API level」の記載で確認した。
- 出典: <https://developer.android.com/reference/android/speech/SpeechRecognizer>、<https://developer.android.com/reference/android/speech/RecognizerIntent>

### 11.3 ML Kit GenAI の音声認識と、ML Kit のデータ送信

- 版は alpha（`com.google.mlkit:genai-speech-recognition:1.0.0-alpha2`）。SDK の minSdk は 26。
- basic モードは API 31 以上の多くの端末で動く。advanced モード（AICore 経由）は Pixel 10・11 と、Gemini Nano に対応したチップセットの端末（Galaxy S26 など）。
- 日本語（ja-JP）は両方のモードに対応する（basic モードでは beta）。
- `AudioSource.fromFile()`・`fromUri()` で WAV などのファイルを認識できる。生の PCM を渡す場合は 16 bit・16 kHz・モノラル。単語の時刻はストリーミングの入力でだけ得られる。
- ブートローダーをアンロックした端末では動かない。
- ML Kit の SDK は、端末の情報・アプリの情報・性能の指標などを、診断と利用の分析のために Google へ送る。Firebase Installations と Firebase Remote Config を使う（データ送信の開示ページの最終更新は 2025-05-14）。
- 以上から、既定では採用しない（UD-09、SEC-NET-06）。
- 出典: <https://developers.google.com/ml-kit/genai/speech-recognition/android>、<https://developers.google.com/ml-kit/android-data-disclosure>

### 11.4 マイクのフォアグラウンドサービス

- Android 14 以上では、フォアグラウンドサービスごとに種別の宣言が要る。マイクを使う場合は `foregroundServiceType="microphone"`、`FOREGROUND_SERVICE_MICROPHONE` 権限、RECORD_AUDIO の許可が前提になる。
- Android 12 以上を対象とするアプリは、バックグラウンドからマイクのフォアグラウンドサービスを開始できない（例外の条件は基本設計で確認する）。
- 出典: <https://developer.android.com/develop/background-work/services/fgs/service-types>、<https://developer.android.com/about/versions/14/changes/fgs-types-required>、<https://developer.android.com/about/versions/12/foreground-services>

### 11.5 バックアップと端末間の移行

- Android 12 以上では、`android:allowBackup="false"` でも端末間の移行（D2D）は止まらない。
- `android:dataExtractionRules` の `<cloud-backup>` と `<device-transfer>` の両方で除外する（SEC-DAT-03）。
- minSdk が 34 なので、API 30 以下向けの `android:fullBackupContent` は要らない。
- 出典: <https://developer.android.com/identity/data/autobackup>、<https://developer.android.com/privacy-and-security/risks/backup-best-practices>

### 11.6 端末内の LLM（ML Kit GenAI の要約）

- 版は beta（`genai-summarization:1.0.0-beta1`）。英語・日本語・韓国語に対応する。
- Gemini Nano（AICore）で動き、端末ごとの可否は実行時に確かめる。
- ML Kit のデータ送信（§11.3）があるため、P2 の基本設計でオーナーが判断する（OQ-06）。
- 出典: <https://developers.google.com/ml-kit/genai/summarization/android>

### 11.7 開発者認証と ADB

- 開発者認証は 2026-09-30 からインドネシア・シンガポール・タイで始まり、2027 年に全世界へ広がる。
- 公式のヘルプには「開発者と上級の利用者は、引き続き ADB で自分の端末に、改変したアプリや認証されていないアプリをビルド・試験・導入できる。これは開発作業の標準的な方法であり続ける」（要旨）とある。
- 限定配布のアカウントは無料・身分証明書が不要で、最大 50 台に配布できる（2026-12-06 の再確認で、20 台から変わっていた）。正式なアカウントの登録は 25 米ドル（COST-01）。
- 2026 年 9 月から、検証の要件は携帯電話とタブレットの形の端末に適用される。上級の利用者が危険を承知して一度の設定をすれば、認証されていない開発者のアプリを導入できる手順（advanced flow）も導入するとある（2026-12-06 に確認。ADB についての上の記述も残っている。OQ-15）。
- 出典: <https://support.google.com/android-developer-console/answer/16561738?hl=en>、<https://android-developers.googleblog.com/2026/03/android-developer-verification.html>

### 11.8 Live Updates

- Android 16 で加わった。SDK の `api-versions.xml` では、`Notification.Builder.setRequestPromotedOngoing()` と `POST_PROMOTED_NOTIFICATIONS` 権限は API 36.1、短い重要な文字列（`setShortCriticalText()`）は API 36 で追加された（2026-12-06 の確認で、「Android 16 以上」から訂正。公式の文書には最低の版の記載がない）。AndroidX の `NotificationCompat.Builder#setRequestPromotedOngoing` もある。
- 昇格の条件: 標準・`BigTextStyle`・`CallStyle`・`ProgressStyle`・`MetricStyle` のいずれかの書式、`POST_PROMOTED_NOTIFICATIONS` 権限（実行時の許可は要らない）、昇格の要求、ongoing、`contentTitle` がある、独自のビュー（`RemoteViews`）がない、グループの要約でない、`setColorized(true)` でない、チャネルが `IMPORTANCE_MIN` でない。メーカーが独自の条件を足しうる。
- 進行中で、利用者が始めた、時間が重要な活動のためのもので、ロック画面とステータスバーのチップに表示される（NFR-UX-03、OQ-04）。
- 出典: <https://developer.android.com/develop/ui/views/notifications/live-update>、<https://developer.android.com/about/versions/16/features/progress-centric-notifications>、SDK の `platforms/android-37.0/data/api-versions.xml`

### 11.9 未確認の事項（基本設計の着手時に公式文書で確認する）

2026-12-06 に確認した。結果は §11.10 に書く。「状態」が確認済みでないものは、括弧の中の時期に確かめる。

| 事項 | 関係する要件 | 状態 |
| --- | --- | --- |
| `AudioManager.registerAudioRecordingCallback()` と `AudioRecordingConfiguration.isClientSilenced()`（API 29）で無音化を検出できること | FR-INT-01、OQ-11 | 確認済み（API と通知の契機。検出の遅れは実機で記録する。TST-INT-08） |
| `AudioRecord.read()` が `ERROR_DEAD_OBJECT` を返す条件と、作り直しの手順 | FR-INT-04 | 確認済み（リファレンスの範囲。どの事象で起きるかは実機で記録する） |
| `ApplicationExitInfo`（API 30）で前回の終了理由を取れること | FR-RCV-05 | 確認済み |
| `PowerManager.getCurrentThermalStatus()`（API 29）と `THERMAL_STATUS_SEVERE` の意味 | FR-STT-13 | 確認済み |
| `StorageManager.getAllocatableBytes()`（API 26）と `StatFs` の使い分け | FR-SAV-04、OQ-08 | 確認済み（使い分けは [storage.md](../02-basic-design/storage.md) の BD-STO-06。OQ-08 を解決） |
| `ClipDescription.EXTRA_IS_SENSITIVE`（API 33） | SEC-PLT-01 | 確認済み |
| `Activity.setRecentsScreenshotEnabled()`（API 33） | SEC-APP-01 | 確認済み |
| `View.setAccessibilityDataSensitive()`（API 34） | SEC-PLT-08 | 確認済み（Compose での指定の方法は ui.md の着手時に確かめる） |
| `EditorInfo.IME_FLAG_NO_PERSONALIZED_LEARNING`（API 26） | SEC-PLT-06、OQ-14 | 確認済み |
| `Window.setHideOverlayWindows()`（API 31）と `HIDE_OVERLAY_WINDOWS` 権限 | SEC-APP-05 | 確認済み（権限の保護レベルは ui.md の着手時に確かめる） |
| `AudioManager.setCommunicationDevice()`（API 31）と、Bluetooth 機器のマイクの経路 | FR-INT-03、OQ-12 | 確認済み（API の意味は 2026-12-06、Bluetooth のマイクを録音に使う手順と BLUETOOTH_CONNECT の要否は 2026-12-13、`AudioRecord.setPreferredDevice()` による入力の指定は 2026-12-16。§11.10.2。指定が守られることは実機で確かめる。TST-DEV-04） |
| AudioPlaybackCapture（API 29）が通話用途の音声を取得できないこと | §3.2 | 確認済み |
| 認識サービスがファイルの音声入力（`EXTRA_AUDIO_SOURCE`）を受け付けることを、認識の開始前に確かめる方法（`checkRecognitionSupport()` の結果がファイル入力への対応を示すか） | FR-STT-01・06 | 確認済み（示さない。確かめる方法は [transcription.md](../02-basic-design/transcription.md) §3.4） |
| フォアグラウンドサービスの `dataSync` の実行時間の上限と `mediaProcessing` の種別（Android 15）、WorkManager の長時間の実行 | NFR-PWR-03、OQ-03 | 確認済み |
| 通知の権限がないときのフォアグラウンドサービスの通知の見え方 | FR-INT-02、NFR-UX-03 | 確認済み |
| ADB で導入したアプリにマニフェストの機種の制限（画面サイズの宣言など）が効かないこと | CON-03 | 確認済み（ADB について直接の記述はなく、OS が照合しないことの確認） |
| Android Gradle Plugin と AndroidX のライブラリの最新の安定版（Kotlin・Gradle・detekt・ktlint・ktfmt・gitleaks は 2026-12-02 に確認した。[dependencies-and-costs.md](dependencies-and-costs.md) §3） | CON-04・08 | 確認済み（[dependencies-and-costs.md](dependencies-and-costs.md) §3） |
| 稼働中の DB で、行の削除の後の `VACUUM` と `PRAGMA wal_checkpoint(TRUNCATE)` によって、消した会議の内容が DB のファイルと WAL のバイト列に残らないこと（Android の同梱の SQLite の版とコンパイルの設定、`SQLiteDatabase` が開くときの接続の設定（自動のチェックポイント・`journal_size_limit` など）のもとで） | SEC-DAT-05 | 未確認（公式の文書の記述は 2026-12-19 に確認した。§11.10.2。接続の設定は storage.md の詳細設計の着手時に SDK のソースで確かめ、残らないことはエミュレータと実機で確かめる。TST-SEC-05、[storage.md](../02-basic-design/storage.md) §10 の手順 5） |
| 実行中の `VACUUM` を `rawQuery()` の `CancellationSignal` で中止できること（中止が効くまでの時間と、DB の内容が変わらないことを含む） | SEC-DAT-05、NFR-PRF-02 | 未確認（合図が接続へ渡ることは 2026-12-29 に SDK のソースで確認した。§11.10.2。エミュレータと実機で確かめる。[storage.md](../02-basic-design/storage.md) §12・§14 の NT-S-14） |
| whisper.cpp・sherpa-onnx で使うモデルのライセンス（本体のライセンスと版は 2026-12-02 に確認した。[dependencies-and-costs.md](dependencies-and-costs.md) §3.4） | FR-STT-11、COST-05 | 確認済み（2026-12-30。[dependencies-and-costs.md](dependencies-and-costs.md) §3.4。使うモデルを決めたら、採用の前に §4 の手順で改めて確かめる） |
| 端末内の認識サービスが、アプリが背面にある間・ロック中も、ファイル入力の認識を続けること | NFR-PWR-03、OQ-03 | 未確認（共通の枠組みは、認識の開始のたびに、使用中だけの権限である RECORD_AUDIO を確かめる。§11.10.2。実機で確かめる。[transcription.md](../02-basic-design/transcription.md) §11 の P-5、TST-DEV-10・11） |

### 11.10 基本設計の着手時に確認した事項

確認日は、行に別に書いたものを除き 2026-12-06。一次情報は、開発機の Android SDK（Platform 37 rev 2）の `platforms/android-37.0/data/api-versions.xml`（API の追加の版）と `sources/android-37.0`（Javadoc）、および公式の文書である。SDK のファイルは開発機のもので、公開の URL はない。

#### 11.10.1 開発環境（CON-08）

| 項目 | 版 | 確かめ方 |
| --- | --- | --- |
| Android Studio | 2026.2（ビルド AI-262.10968.63.2622.17032966） | アプリの `Info.plist` |
| Android SDK Platform | 37（rev 2） | SDK の `platforms/android-37.0/source.properties` |
| SDK Build-Tools | 36.0.0 | SDK の `build-tools/36.0.0/source.properties` |
| SDK Platform-Tools | 37.0.3 | SDK の `platform-tools/source.properties` |
| Android Emulator | 37.3.10 | SDK の `emulator/source.properties` |
| システムイメージ | android-37.0（google_apis_playstore） | SDK の `system-images/` |
| SDK のソース | android-37.0 | SDK の `sources/` |
| JDK | 21.0.7（Temurin） | `java -version` |
| Android Gradle Plugin | 最新の安定版は 9.5.3。9.5 の系列は Gradle 9.6.0 以上・JDK 17 以上・SDK Build-Tools 36.0.0 以上（既定も 36.0.0）を求め、対応する API レベルの上限は 37 | Google の Maven の `maven-metadata.xml`、AGP のリリースノート |

#### 11.10.2 API と挙動

| 事項 | 確認の結果 | 出典 |
| --- | --- | --- |
| 入力の無音化の検出（FR-INT-01、OQ-11） | `AudioManager.registerAudioRecordingCallback()` は API 24、`AudioRecordingConfiguration.isClientSilenced()` は API 29。`AudioRecord` 自身も `AudioRecordingMonitor`（API 29）の `registerAudioRecordingCallback(Executor, …)` を持ち、入力の経路の構成（前処理・形式・サンプルレートなど）の変化と、システムによる無音化とその解除で呼ばれる。リファレンスは無音化の例として「同時の録音の方針により、録音しているアプリが前面のプロセスやサービスを持たなくなった」場合を挙げる。通知（`onRecordingConfigChanged()`）には、システムのサービスが送った時点の構成が渡され、指定した `Executor` で呼ばれる。`getActiveRecordingConfiguration()` は、呼んだ時点の構成をサービスに問い合わせて返す（2026-12-29 に確認） | SDK（`AudioRecordingConfiguration`・`AudioRecordingMonitor`・`AudioRecordingMonitorImpl`・`AudioManager`） |
| `ERROR_DEAD_OBJECT`（FR-INT-04） | API 24。`AudioRecord.read()` は、オブジェクトが無効になり作り直しが要るときにこれを返す。一部のデータを読めた呼び出しでは返さず、次の `read()` で返す。どの事象で起きるかはリファレンスに書かれていない。ほかのエラーの値は `ERROR_INVALID_OPERATION`（オブジェクトが正しく初期化されていない）・`ERROR_BAD_VALUE`（引数が正しくない）・`ERROR`（その他）で、読み直しで直るかは書かれていない（2026-12-29 に確認） | SDK（`AudioRecord.read()`） |
| 前回の終了理由（FR-RCV-05） | `ActivityManager.getHistoricalProcessExitReasons()` と `ApplicationExitInfo` は API 30。システムはリングバッファに保持し、直近のものだけを新しい順に返す。理由は `REASON_LOW_MEMORY`・`REASON_CRASH`・`REASON_ANR`・`REASON_USER_REQUESTED`・`REASON_USER_STOPPED`・`REASON_EXCESSIVE_RESOURCE_USAGE`・`REASON_FREEZER` など 17 種（0〜16）。`REASON_LOW_MEMORY` を報告しない端末があり、`ActivityManager.isLowMemoryKillReportSupported()`（API 30）で確かめる | SDK（`ActivityManager`・`ApplicationExitInfo`） |
| 温度の状態（FR-STT-13） | `PowerManager.getCurrentThermalStatus()` と `THERMAL_STATUS_SEVERE` は API 29。段階は NONE・LIGHT・MODERATE・SEVERE・CRITICAL・EMERGENCY・SHUTDOWN で、SEVERE は「操作感に大きく影響する強い制限」 | SDK（`PowerManager`） |
| 空き容量（FR-SAV-04、OQ-08） | `StorageManager.getAllocatableBytes(UUID)` は API 26。システムが消せるキャッシュを含めるため、`File.getUsableSpace()` より大きい値を返しうる。事前の確認に向き、録音のように際限なく割り当てる場合は 30 秒に 1 回より多く呼ばない。`StatFs.getAvailableBytes()` は API 18。`StorageManager.getUuidForPath()` は API 26。足りなければ、`StorageManager.ACTION_MANAGE_STORAGE`（API 25）に `EXTRA_UUID`・`EXTRA_REQUESTED_BYTES`（API 26）を付けて、利用者に空き容量を作ってもらう画面を開ける（2026-12-15 に確認） | SDK（`StorageManager`・`StatFs`） |
| 保存ルートとバックアップ（SEC-DAT-01・03） | `Context.getNoBackupFilesDir()` は `getFilesDir()` と同じ内部の領域で、自動のバックアップ（リモートの保存先へのバックアップ）の対象から外れる。返すパスは、アプリが adopted storage へ移されると変わりうるので、相対パスだけを永続化する（Javadoc）。公式の文書は、`getNoBackupFilesDir()` の下のファイルを自動バックアップが常に除外し（include の規則でも含められない）、`<device-transfer>` の規則がない場合も no-backup と cache のディレクトリを除いて移行の対象にするとする。既定でバックアップの対象になるのは、SharedPreferences・`getFilesDir()`・`getDir()`・`getDatabasePath()`・`getExternalFilesDir()` のファイル。`dataExtractionRules` の `<exclude>` の `domain` は `root`・`file`・`database`・`sharedpref`・`external`・`device_root`・`device_file`・`device_database`・`device_sharedpref`。`ComponentInfo.directBootAware` は、利用者が資格情報を入れる前に動いてよいコンポーネントを示し、既定は偽（2026-12-15 に確認） | SDK（`Context`・`ComponentInfo`）、公式の文書（autobackup） |
| ファイルの原子的な書き込み（FR-SAV-01） | `android.system.Os` の `open`・`fsync`・`fdatasync`・`ftruncate`・`rename`・`link` と、`OsConstants` の `EEXIST`・`ENOSPC`・`EDQUOT` は API 21（`O_DIRECTORY` は公開されていない）。`java.nio.file.Files` は API 26。`android.util.AtomicFile`（API 17）の `finishWrite()` は、同期の失敗をログに出すだけで呼び手に返さず、ディレクトリを同期しない。`startWrite()` は親のディレクトリがなければ作る（2026-12-15 に確認） | SDK（`Os`・`OsConstants`・`AtomicFile`） |
| SQLite（OQ-02） | `SQLiteDatabase.openDatabase(File, OpenParams)` と `OpenParams.Builder` は API 27、`setJournalMode()`・`setSynchronousMode()` は API 28（定数 `JOURNAL_MODE_WAL`・`SYNC_MODE_FULL` は API 33）。どちらも、指定しなければメーカーが決めた既定の値になり、端末ごとに違う（Javadoc）。`setErrorHandler()` は API 27 で、既定の `DefaultDatabaseErrorHandler` は、壊れた DB のファイルを削除し、ログに DB のパスを出す。端末の SQLite の版は、API 34 が 3.39 か 3.42、API 35 が 3.44、API 36.1・37 が 3.50（公式の表。同じ API の中でも更新されうる）。`VACUUM INTO` は SQLite 3.27.0（2019-02-07）で追加され、出力は元の DB の一貫した写しで、出力のファイルは存在しないか空でなければならず、電源断で中断すると出力は不完全になりうる。`VACUUM` は接続に開いた取引があると失敗する（2026-12-15 に確認）。`VACUUM` は消した内容の痕跡を DB から除く。`PRAGMA secure_delete` は通常の表の消した内容だけを 0 で上書きし、既定はコンパイルの設定による。WAL の通常のチェックポイントは WAL のファイルを切り詰めず、先頭から上書きして使い回す（`journal_size_limit` の既定は −1 で制限なし）。`PRAGMA wal_checkpoint(TRUNCATE)`（3.8.8 で追加）は、新しい書き込みを止め、読み出しがすべて DB のファイルだけを読むようになるまで待ってすべてのフレームを戻し、成功したときに WAL のファイルを 0 バイトに切り詰める。結果の 1 列目は `SQLITE_BUSY` に当たるときに 1 になる（2026-12-19 に確認）。`VACUUM`（`INTO` なし）は書き込みの操作で、ほかの接続が書き込みを妨げるロックを持つと失敗する。`rawQuery(String, String[], CancellationSignal)`（API 16）は実行中の文の接続へ中止の合図を渡し、`execSQL()` は渡さない（2026-12-29 に確認） | SDK（`SQLiteDatabase`・`DefaultDatabaseErrorHandler`）、公式の文書（android.database.sqlite、SQLite の VACUUM と 3.27.0 のリリースノート、SQLite の PRAGMA・WAL・`sqlite3_wal_checkpoint_v2`・3.8.8 のリリースノート。URL は [storage.md](../02-basic-design/storage.md) §16） |
| 単調時計（FR-REC-04） | `SystemClock.elapsedRealtime()`・`elapsedRealtimeNanos()` は起動からの時間で、深いスリープの間も進む（`uptimeMillis()` は進まない） | SDK（`SystemClock`） |
| 端末の起動の回数（SEC-DAT-06） | `Settings.Global.BOOT_COUNT` は API 24。端末が API 24 で動き始めてからの起動の回数（int）で、アプリから読める（`@Readable`）。2026-12-12 に確認 | SDK（`Settings.Global`） |
| クリップボードの機微の印（SEC-PLT-01） | `ClipDescription.EXTRA_IS_SENSITIVE` は API 33。貼り付けるまで内容を隠すよう求める表示の手がかりにすぎず、クリップボードの挙動を変えず、保護も足さない | SDK（`ClipDescription`） |
| 最近の画面のサムネイル（SEC-APP-01） | `Activity.setRecentsScreenshotEnabled()` は API 33。最近の画面に使う撮影だけを止める。画面全体の撮影や、音声のアシスタント（`VoiceInteractionService`）の要求による撮影は止めない（`FLAG_SECURE` との違い） | SDK（`Activity`） |
| アクセシビリティの機微の指定（SEC-PLT-08） | `View.setAccessibilityDataSensitive()` は API 34。支援技術として宣言した（`isAccessibilityTool`）アクセシビリティサービスにだけ、そのビューとのやり取りを許す | SDK（`View`） |
| IME の個人の学習（SEC-PLT-06） | `EditorInfo.IME_FLAG_NO_PERSONALIZED_LEARNING` は API 26。入力の履歴や個人の言語モデルを更新しないよう IME に求める。保証ではなく、従わない IME がある | SDK（`EditorInfo`） |
| 重ね表示（SEC-APP-05） | `Window.setHideOverlayWindows()` は API 31 で、`HIDE_OVERLAY_WINDOWS` 権限が要り、システムのもの以外の重ね表示を出させない。`View.setFilterTouchesWhenObscured()` は触れた位置が覆われているタッチだけを捨てる。`MotionEvent.FLAG_WINDOW_IS_PARTIALLY_OBSCURED`（API 29）は、触れた位置以外が覆われているときに立つ | SDK（`Window`・`View`・`MotionEvent`） |
| 通信用の経路（FR-INT-03、OQ-12） | `AudioManager.setCommunicationDevice()` は API 31。通話などの通信の用途の機器を選ぶもので、指定できるのは出力の機器だけ（対応する入力は自動で選ばれる）。選択は、プロセスが生きている間か、解除・切断まで続く。複数のアプリが選んだ場合は、音声のモード（`MODE_IN_COMMUNICATION`。`MODE_IN_CALL` は電話のアプリだけ）を最後に選んだアプリが優先される。置き換えられた旧 API の `startBluetoothSco()` の Javadoc は、SCO の入力をモノラル・8 kHz とし、MODIFY_AUDIO_SETTINGS を求める。BLUETOOTH_CONNECT は「ペア済みの Bluetooth 機器と通信する」アプリに要るとされ、音声の経路の指定については記述がない（2026-12-13 に確認）。`setCommunicationDevice()` の Javadoc は、あるアプリの選択が他のアプリの録音の入力に及ぶかを書いていない。`AudioRecord.setPreferredDevice()`（API 23）はその `AudioRecord` の入力の機器を指定し（null で既定の経路に戻す。入力の機器でなければ false を返す）、`getRoutedDevice()` は録音中の実際の経路を返す。指定が常に守られることと、権限の要否は Javadoc に書かれていない（2026-12-16 に確認）。`getPreferredDevice()` の Javadoc は、指定した機器が録音に実際に使われている機器と一致するとは保証しないとする。`getRoutedDevice()` が返すのは呼んだ時点の経路だけで、`read()` と `getTimestamp()`（フレームの位置と時刻だけ）はフレームの入力元を示さない（2026-12-29 に確認） | SDK（`AudioManager`・`AudioRecord`）、公式の文書（bt-permissions） |
| 同時の録音（FR-INT-01、OQ-11） | 通常のアプリ 2 つは同時に録音できない。privacy-sensitive の音源で録音するアプリが優先され、他方は前面にあっても無音を受け取る。アシスタントは、privacy-sensitive の録音が進行中なら録音できない。通話（音声のモードが `MODE_IN_CALL`・`MODE_IN_COMMUNICATION`）は常に音声を受け取る。無音化の検出は、`AudioRecord.registerAudioRecordingCallback()` を録音の開始の前に登録し、`AudioRecordingConfiguration.isClientSilenced()` で確かめる。無音化された録音が受け取る値（厳密な 0 か）と `read()` の挙動は書かれていない。`AudioRecord.Builder.setPrivacySensitive()` は API 30 で、音源が MIC・CAMCORDER・VOICE_RECOGNITION・VOICE_COMMUNICATION・UNPROCESSED・VOICE_PERFORMANCE のときだけ使え、既定で privacy-sensitive なのは VOICE_COMMUNICATION と CAMCORDER だけ（2026-12-13 に確認） | 公式の文書（sharing-audio-input）、SDK（`AudioRecord.Builder`） |
| `AudioRecord` の形式と時刻（FR-REC-01・02・04） | `getSampleRate()` は、作成の後は変わらない。`AudioFormat.SAMPLE_RATE_UNSPECIFIED`（API 24）で作ると、経路に応じた既定の値になる。`getTimestamp(AudioTimestamp, int)`（API 24）は、取り込みの最も早い点のフレームの位置と時刻を返し、`AudioTimestamp.TIMEBASE_BOOTTIME` の時刻は `elapsedRealtimeNanos()` と同じ基準で、取れないときは `ERROR_INVALID_OPERATION` を返す。`READ_BLOCKING` の `read()` は要求した量を読むまで待つ。`stop()` が待ちの `read()` を戻すかは書かれていない。音源の `MediaRecorder.AudioSource.UNPROCESSED`（API 24）は、対応しなければ DEFAULT と同じに振る舞い、`VOICE_RECOGNITION` は音声認識向けに調整された音源（2026-12-13 に確認） | SDK（`AudioRecord`・`AudioTimestamp`・`MediaRecorder.AudioSource`） |
| バッテリー最適化と背面の制限（FR-INT-08、OQ-13） | `PowerManager.isIgnoringBatteryOptimizations()`、`Settings.ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS`（最適化の一覧の画面）、`Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`（直接の除外の要求。REQUEST_IGNORE_BATTERY_OPTIMIZATIONS 権限が要る）は API 23。公式の文書は、Google Play のポリシーが、アプリの中核の機能が損なわれる場合を除き直接の除外の要求を禁じるとし、許容する例に録音のアプリはない。`ActivityManager.isBackgroundRestricted()`（API 28）は、利用者が背面の制限を有効にしたかを返し、真なら背面の処理は強く制限され、少なくともジョブとアラームは動かず、アプリの Activity が前面にないとフォアグラウンドサービスを開始できない（充電中も同じ）。実行中のフォアグラウンドサービスへの影響は書かれていない（2026-12-13 に確認） | 公式の文書（doze-standby）、SDK（`PowerManager`・`ActivityManager`） |
| AudioPlaybackCapture（§3.2） | API 29。取得できるのは、用途が `USAGE_MEDIA`・`USAGE_GAME`・`USAGE_UNKNOWN` の再生音だけで、ほかの用途（通話の用途を含む）は取得できない。`MediaProjection` も要る | SDK（`AudioPlaybackCaptureConfiguration`） |
| 認識の対応の確認（FR-STT-01・06） | `SpeechRecognizer.checkRecognitionSupport()` は API 33。結果の `RecognitionSupport` は、端末内の導入済み・対応・取得中の言語と、オンラインの言語の一覧だけを持ち、ファイルの音声入力への対応を示す値を持たない。`RecognizerIntent.EXTRA_AUDIO_SOURCE` のリファレンスは「この指定がないか、認識サービスがこの機能に対応しなければ、認識サービスはマイクを開く」とする。`SpeechRecognizer` のメソッドはメインスレッドから呼び、使うには RECORD_AUDIO の権限が要る | SDK（`SpeechRecognizer`・`RecognitionSupport`・`RecognizerIntent`） |
| 認識の権限と結果の形（FR-STT-01・03・08・09、OQ-03・05。2026-12-30 に確認） | 認識サービスの共通の枠組み（`RecognitionService`）は、`EXTRA_AUDIO_SOURCE` があっても、認識の開始のたびに呼び出し元の RECORD_AUDIO を確かめ、得られなければ `ERROR_INSUFFICIENT_PERMISSIONS` を返して取り消す。RECORD_AUDIO は使用中だけの権限なので、背面では拒まれうる。`RecognitionPart` は開始の時刻と 5 段階の信頼度を持ち、終わりの時刻を持たない。`EXTRA_MASK_OFFENSIVE_WORDS` の既定は true。`cancel()`・`destroy()` に完了の知らせはない。端末内の認識に使われるサービスを直接知る公開の API は見当たらない | SDK（`RecognitionService`・`RecognitionPart`・`RecognizerIntent`・`SpeechRecognizer`）、公式の文書（fgs の service-types） |
| 時間の上限のあるフォアグラウンドサービス（NFR-PWR-03、OQ-03） | Android 15 以上を対象とするアプリでは、`dataSync` と `mediaProcessing`（API 35 で追加）は、背面で 24 時間に合計 6 時間まで動ける（種別ごとに数え、利用者がアプリを前面に出すと戻る）。API 34 の端末の `dataSync` に、この上限はない。上限で `Service.onTimeout(int, int)`（API 35）が呼ばれ、数秒のうちに止めないとクラッシュする。使い切った後の開始は `ForegroundServiceStartNotAllowedException` になる。`shortService` は約 3 分。`microphone` の種別に上限は書かれていない | SDK（`ServiceInfo`・`Service`）、公式の文書（fgs の timeout・service-types） |
| 背面からのフォアグラウンドサービスの開始（FR-REC-05） | Android 12 以上を対象とするアプリは、例外を除き背面から開始できない。マイク・カメラ・位置の種別は、使用中だけの権限のため、背面では例外に当たっても作れず `SecurityException` になる。システムによるサービスの再起動（`START_STICKY`）が例外に当たるかは文書にない。`startForegroundService()` で始めたサービスは、ANR の間隔と同程度の時間のうちに `startForeground()` を呼ばないと、システムがプロセスを落とす（`Context` の Javadoc。2026-12-13 に確認） | 公式の文書（fgs の restrictions-bg-start）、SDK（`Context`） |
| WorkManager の長時間の実行（NFR-PWR-03、OQ-03） | API 34 以上を対象とするアプリは、長時間の Worker すべてにフォアグラウンドサービスの種別を指定する（WorkManager の `SystemForegroundService` にマニフェストで宣言する）。10 分を超えて動ける。Android 16 からは、フォアグラウンドサービスを使う長時間の Worker もジョブの割り当てを使い切りうる。ライブラリのマニフェストは、WAKE_LOCK・ACCESS_NETWORK_STATE・RECEIVE_BOOT_COMPLETED・FOREGROUND_SERVICE の権限を加える（2026-12-30 に確認。ACCESS_NETWORK_STATE は SEC-NET-01 が禁じる） | 公式の文書（long-running）、WorkManager のマニフェスト |
| 通知の権限がないとき（FR-INT-02、NFR-UX-03） | フォアグラウンドサービスの開始に POST_NOTIFICATIONS は要らないが、通知は要る。権限が拒否されていると、フォアグラウンドサービスの通知は通知欄に出ず、タスク マネージャーにだけ出る。メディアセッションの通知は例外 | 公式の文書（notification-permission） |
| マニフェストの機種の宣言（CON-03） | `<uses-feature>` は情報のためだけのもので、OS は導入の前に照合しない。`<compatible-screens>` は OS が読まない。`<supports-screens>` の `requiresSmallestWidthDp` も OS は見ない。いずれも Google Play などのストアでの絞り込みに使われる（ADB での導入についての直接の記述はない） | 公式の文書（uses-feature・compatible-screens・supports-screens の要素） |
| Keystore の鍵（OQ-10、UD-11） | `KeyGenParameterSpec.Builder.setUnlockedDeviceRequired()`（API 28）には Android 12〜14 で次の不具合があり、Android 15 で直った: 画面ロックがないと鍵を作れない・使えない、画面ロックを外すと鍵が自動で削除される、顔など強くない生体認証での解除では鍵が再び使えるようにならない。`setUserAuthenticationRequired(true)` の鍵は、画面ロックを外すと元に戻せない形で無効になる | SDK（`KeyGenParameterSpec`） |
| OWASP MASVS（security-requirements.md §11） | 最新の版は v2.1.0（2024-01-18）。分類は STORAGE・CRYPTO・AUTH・NETWORK・PLATFORM・CODE・RESILIENCE・PRIVACY の 8 つで、security-requirements.md の分類の名前と一致する | GitHub の OWASP/masvs の Releases、MASVS の公式サイト |

出典（公式の文書）:

- フォアグラウンドサービス: <https://developer.android.com/develop/background-work/services/fgs/timeout>、<https://developer.android.com/develop/background-work/services/fgs/service-types>、<https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start>
- WorkManager: <https://developer.android.com/develop/background-work/background-tasks/persistent/how-to/long-running>、<https://github.com/androidx/androidx/blob/androidx-main/work/work-runtime/src/main/AndroidManifest.xml>（2026-12-30 に確認）
- 通知の権限: <https://developer.android.com/develop/ui/views/notifications/notification-permission>
- 同時の録音・Bluetooth の権限・Doze とバッテリー最適化（2026-12-13 に確認）: <https://developer.android.com/media/platform/sharing-audio-input>、<https://developer.android.com/develop/connectivity/bluetooth/bt-permissions>、<https://developer.android.com/training/monitoring-device-state/doze-standby>
- マニフェストの要素: <https://developer.android.com/guide/topics/manifest/uses-feature-element>、<https://developer.android.com/guide/topics/manifest/compatible-screens-element>、<https://developer.android.com/guide/topics/manifest/supports-screens-element>
- Android Gradle Plugin: <https://developer.android.com/build/releases/gradle-plugin>、<https://dl.google.com/android/maven2/com/android/tools/build/gradle/maven-metadata.xml>
- OWASP MASVS: <https://github.com/OWASP/masvs/releases>、<https://mas.owasp.org/MASVS/>
- 保存（2026-12-15 に確認）: <https://developer.android.com/identity/data/autobackup>、<https://developer.android.com/reference/android/database/sqlite/package-summary>、<https://www.sqlite.org/lang_vacuum.html>、<https://www.sqlite.org/releaselog/3_27_0.html>

## 12. 未解決事項（OQ）

| ID | 事項 | 決める場所 | 備考 | 状態 |
| --- | --- | --- | --- | --- |
| OQ-01 | 割り込みの後に自動で再開するか、会議を分けるか | 基本設計（録音） | iOS 版 OQ-01 と同じ論点 | 解決（UD-08。同じ会議の続きとして自動で再開する） |
| OQ-02 | メタデータの保存方式（OS 同梱の SQLite と薄い自作のラッパーか、Room か） | 基本設計（保存） | iOS 版 OQ-02 と同じ論点。iOS 版は自作のラッパーを選んだ | 解決（[storage.md](../02-basic-design/storage.md) の BD-STO-01。2026-12-15 にオーナーが選んだ。OS 同梱の SQLite（`android.database.sqlite`）を薄い自作のラッパーで使い、Room と androidx.sqlite のドライバは使わない） |
| OQ-03 | 長い文字起こしのバックグラウンドでの実行方式（WorkManager の長時間の実行、フォアグラウンドサービスの種別 `dataSync`・`mediaProcessing`・`shortService` と実行時間の上限、Doze） | 基本設計（文字起こし） | NFR-PWR-03 | 解決（[transcription.md](../02-basic-design/transcription.md) の BD-STT-10。2026-12-30 にオーナーが選んだ。録音用とは別のフォアグラウンドサービス（API 35 以上は `mediaProcessing`、34 は `dataSync`）を前面で始め、背面で拒まれたり打ち切られたりしたら止めて、前面に戻ったら続ける。WorkManager・`JobScheduler`・マイク種別は使わない。背面とロック中に進むかは実機で確かめる。TST-DEV-10・11） |
| OQ-04 | ロック画面とステータスバーでの録音の状態の表示（常駐通知の公開用の版、API 36.1 以上の Live Updates） | 基本設計（画面） | NFR-UX-03、SEC-PLT-07 | 未解決 |
| OQ-05 | 利用者の端末で、OS 標準の端末内認識が日本語のファイル入力・単語の時刻・信頼度に対応するか。対応しなければ、代替エンジン（FR-STT-11）を MVP に繰り上げるか | 基本設計（文字起こし）と実機 | 試験に使う機種が決まってから確かめる | 確かめ方と進め方は解決（[transcription.md](../02-basic-design/transcription.md) §3.4・§11。使えないと分かったら代替エンジンを MVP に繰り上げる。UD-14）。対応するかの判定は、機種が決まってから実機で行う |
| OQ-06 | P2 の端末内 LLM（Gemini Nano と ML Kit GenAI か、OSS か）と、ML Kit のデータ送信の扱い | P2 の基本設計 | FR-SUM-01、SEC-NET-06 | 持ち越し（P2） |
| OQ-07 | 書き出しの方式（共有シートとストレージ アクセス フレームワークの使い分け。共有の完了は確実には受け取れないため、一時ファイルの消し方も） | 基本設計（書き出し） | FR-EXP-01、SEC-DAT-06 | 未解決 |
| OQ-08 | 空き容量の警告の閾値と、空き容量の取り方 | 基本設計（保存） | FR-SAV-04、NFR-CAP-01 | 解決（[storage.md](../02-basic-design/storage.md) の BD-STO-06 と §7。開始の前は `getAllocatableBytes()`、録音中は Chunk の完成ごとに `StatFs`。予備 200 MB、段階 1 は開始時 120 分未満・録音中 30 分未満、段階 2 は 10 分未満（初期値。TST-DEV-06 で見直す）） |
| OQ-09 | 書きかけの Chunk への逐次の追記で、強制終了のときの損失の上限を 30 秒より短くできるか | 基本設計（保存） | NFR-REL-04 | 解決（[storage.md](../02-basic-design/storage.md) の BD-STO-03。約 1 秒ごとに書きかけのファイルへ追記し、目標は約 1 秒。要件の上限（30 秒）は TST-RCV-01・TST-DEV-05 で実測するまで変えない） |
| OQ-10 | 保存データの保護の強さ（CE ストレージだけで足りるか。iOS の `complete` に当たる「ロック中は読めない」保護には、Keystore の鍵によるアプリ独自の暗号化が要る） | 基本設計（保存）。オーナー確認 | iOS 版 OQ-10 と同じ論点。SEC-DAT-02・08。Android 12〜14 の Keystore の不具合（§11.10.2） | 解決（UD-11。MVP は CE ストレージだけで守り、アプリ独自の暗号化はしない。P2 でアプリのロックと合わせて再評価する。SEC-DAT-08） |
| OQ-11 | 入力の無音化の検出の方法と、無音化の間のサンプルの扱い（空白区間の境界） | 基本設計（録音） | FR-INT-01 | 解決（[recording.md](../02-basic-design/recording.md) の BD-REC-07。無音化の通知の後の無音化の期間を、OS が厳密な 0 を渡すかによらず必ず空白区間として記録する。期間の中のちょうど 0 のフレームが一定の長さ以上続く連なりだけを捨ててサンプルのない空白区間とし、ほかのフレームは捨てずに Chunk に入れてサンプルのある空白区間とする（受け取った 0 でないフレームは捨てない）。ただし、無音化の間に入力の経路が Bluetooth 機器になったら FR-INT-03 を優先し、そのことを検出した後のフレームは、0 でないものも含めてすべて捨てて空白区間とする。厳密な 0 の前提と通知の遅れは実機で確かめる。TST-INT-08） |
| OQ-12 | Bluetooth 機器のマイクを録音に使うか（通信用の経路の指定と、BLUETOOTH_CONNECT 権限の要否） | 基本設計（録音） | FR-INT-03 | 解決（[recording.md](../02-basic-design/recording.md) の BD-REC-10。2026-12-13 にオーナーが選んだ。MVP では使わず、BLUETOOTH_CONNECT・MODIFY_AUDIO_SETTINGS を宣言しない。Bluetooth 機器の入力がある間は Bluetooth でない入力を指定し、指定が守られないことを検出した後の音声は空白区間にする。検出の前後の短い間は残りうる（FR-INT-03）） |
| OQ-13 | メーカー独自の省電力機能への対策（バッテリー最適化からの除外を利用者に求めるか） | 基本設計（録音）と実機 | FR-INT-08、TST-DEV-13 | 方針は解決（[recording.md](../02-basic-design/recording.md) の BD-REC-14。2026-12-13 にオーナーが選んだ。状態の表示と OS の設定画面への導線だけとし、直接の除外は求めない）。機種ごとの効果は実機で記録する（TST-DEV-13） |
| OQ-14 | サードパーティー製のキーボード（IME）への対策。Android はアプリから IME を拒否できない | 基本設計（画面）。オーナー確認 | SEC-PLT-06 | 解決（UD-12。SEC-PLT-06 の①〜③で足りる。同梱でない IME での入力は拒まない） |
| OQ-15 | 開発者認証の全世界への拡大（2027 年）の後も、ADB で自分の端末へ導入する方法が使えるか | 基本設計の着手時と、2027 年の拡大の前に再確認 | CON-02。2026-12-06 に再確認し、ADB の記述は残っていた（§11.7） | 未解決 |

## 13. 用語集

| 用語 | 意味 |
| --- | --- |
| Chunk | 録音を 30 秒ごとに区切った単位。単独で再生できる WAV ファイルとして保存する（FR-REC-01） |
| Standalone WAV | ヘッダを持ち、ほかのファイルなしで再生できる WAV ファイル |
| 確定 | 録音を止め、保存済みの Chunk を検証して、文字起こしに進める状態（`finalized`）にすること |
| Finalization Barrier | 自動で確定するための条件（FR-FIN-01 の①〜③） |
| 空白区間 | 割り込みなどで録音していなかった時間帯（サンプルのない空白区間。録音開始からのサンプル数には含まれず（前後でサンプル番号は連続する）、会議の経過時間にだけ含まれる）と、OS が入力を無音化していた間に受け取って残した音声の範囲（サンプルのある空白区間。サンプル数に含まれ、会議の経過時間に重ねて足さない）。連結した書き出しでは無音で補わない |
| 欠落区間 | 録音した後で音声を失った区間（欠番・ファイル欠損・不正なヘッダ・隔離・確定のときに破棄した未保存の Chunk・部分的に復元した Chunk の救済できなかった末尾（FR-RCV-02）・録音中の入力の取りこぼし）。サンプル数の中にあり、連結した書き出しでは同じサンプル数の無音で補う。ハッシュ不一致の Chunk（部分的に復元した Chunk の救済した範囲を含む）は音声が残っているので欠落区間ではない |
| セグメント | 文字起こしの結果の、時刻付きの一区切り |
| Overlap | 前の Chunk の末尾を重ねて認識し、境界で切れた発話を拾うこと（FR-STT-03） |
| Hallucination | AI が根拠のない内容を出力すること。機械的に除外できるのは、実在しない根拠のセグメント ID を示した項目だけで、内容の正確さは利用者が根拠と照らして確かめる |
| Zero External Data Egress | 会議のデータを端末の外へ送らないという原則（§2） |
| 認識サービス | 端末で音声認識を提供する OS 側のサービス。提供元は端末によって違う |
| 認識モデル | 認識サービスが管理する、言語ごとの音声認識のモデル。取得は認識サービスが行う（SEC-NET-03） |
| フォアグラウンドサービス（FGS） | 常駐の通知を出して、アプリが背面にあっても処理を続けるための Android の仕組み |
| 無音化（silenced） | OS が録音の入力を止めずに、無音のサンプルを渡す状態（通話・優先される他アプリの録音・マイクのプライバシー設定などで起きる） |
| CE ストレージ | 端末の初回のロック解除の後に使える、認証で保護されたストレージ（Credential Encrypted）。アプリ専用の内部ストレージの既定 |
| Doze | 端末を操作しない間に、OS がバックグラウンドの処理を制限する省電力の状態 |
| ADB | Android Debug Bridge。開発機から端末へアプリを導入・操作する道具 |
| applicationId | アプリを識別する ID。変えると別のアプリとして扱われ、データ領域も別になる（CON-09） |
| 署名の鍵 | アプリに署名する鍵。同じ鍵で署名したものでないと上書きで更新できない（SEC-KEY-02） |
| マージ後のマニフェスト | 依存のライブラリのマニフェストを統合した、最終的なアプリのマニフェスト。権限と公開するコンポーネントはこれで検査する |
| D1〜D5 | データの分類（[security-requirements.md](security-requirements.md) §1.1） |
