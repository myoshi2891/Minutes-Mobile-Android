# PROGRESS

このファイルには、作業の順番・現在の作業・止まっていること・記録だけを書く。文書の状態は写さない（「状態の正」の表の場所を見る）。

更新のルール: 作業の単位を始めたとき・終えたとき・止まったときに、§1・§2・§4 を同じコミットで更新する。§2 は空にしない。

## 状態の正

| 知りたいこと | 正 |
| --- | --- |
| 文書の一覧と状態 | [docs/README.md](docs/README.md) §1 |
| 要件と未解決事項（OQ） | [requirements.md](docs/01-requirements/requirements.md) §12 |
| オーナーの決定（UD） | [docs/README.md](docs/README.md) §5 |
| 費用と依存 | [dependencies-and-costs.md](docs/01-requirements/dependencies-and-costs.md) |

## 1. 作業の順番

| 順 | 作業 | 種別 | 正 | 状態 |
| --- | --- | --- | --- | --- |
| 1 | 要件定義の 4 文書と、規則（CLAUDE.md・索引・スキル）の初版 | 文書 | `docs/01-requirements/`・[CLAUDE.md](CLAUDE.md) | 完了（2026-12-02） |
| 2 | 開発環境の準備（Android Studio と Android SDK の導入、版の確認） | 環境（オーナー） | CON-08 | 完了（2026-12-06 に確認。版は [requirements.md](docs/01-requirements/requirements.md) §11.10.1） |
| 3 | 基本設計 MVP の 7 文書（architecture → recording → storage → transcription → ui → export → dev-environment） | 文書 | [docs/02-basic-design/README.md](docs/02-basic-design/README.md) | 進行中（architecture.md・recording.md・storage.md 初版。次は transcription.md） |
| 4 | 詳細設計（dev-environment を先頭に） | 文書 | `docs/03-detailed-design/` | 未着手 |
| 5 | 作業単位 1: 検査の基盤（Gradle のプロジェクト・静的解析の規則と違反例・正常例・フック・`scripts/check.sh`・`scripts/verify-docs.py`・tdd-implement スキル） | 実装 | BD-DEV | 未着手 |
| 6 | 作業単位 2: 共通の土台（注入する型・手動の時計・一時ディレクトリ） | 実装 | TST-GEN 群 | 未着手 |
| 7 | 録音 | 実装 | FR-REC 群・FR-INT 群 | 未着手 |
| 8 | 保存 | 実装 | FR-SAV 群 | 未着手 |
| 9 | 確定 | 実装 | FR-FIN 群 | 未着手 |
| 10 | 復旧 | 実装 | FR-RCV 群 | 未着手 |
| 11 | 文字起こし | 実装 | FR-STT 群 | 未着手 |
| 12 | 画面（常駐通知を含む） | 実装 | FR-TRV 群・FR-MTG 群・FR-SET 群・NFR-UX 群 | 未着手 |
| 13 | 書き出し | 実装 | FR-EXP 群 | 未着手 |
| 14 | P2 の基本設計（summary-and-notes.md） | 文書 | UD-07 | 未着手 |

## 2. 次のアクション

- **次の 1 手**: 基本設計 transcription.md に着手し、OQ-03（長い文字起こしの背面の実行）・OQ-05（OS 標準の端末内認識の日本語のファイル入力への対応。機種が決まるまでは方式と確かめ方まで）を決める。storage.md から送られた事項（`stt/`・`transcript/` の配置と版のハッシュの記録（SEC-INT-03）、`processing_jobs` の表とジョブの状態（DB が唯一の記録。INV-04）、DB を作り直したときの `transcribing` の会議の作り直しの保留、文字起こしの対象を登録済みの Chunk に限りハッシュ不一致・部分的に復元した Chunk を外すこと、取りこぼしで閉じた Chunk の後の Overlap の `discontinuous`（storage.md BD-STO-17）、削除の墓標によるジョブの取り消しと遅れた結果の拒否（storage.md §10）、境界にサンプルのある空白区間がかかるときも Overlap をせず理由を `gap` とすること（architecture.md §6、TST-STT-08）。無音化の期間の始まりで Chunk が閉じるので、その境界は `gap` になる）も決める。前提は architecture.md の BD-ARC-08・12 と §4、storage.md の BD-STO-02・07・08 と §9。
- **その後**: ui.md（OQ-04。UD-12 を反映。recording.md の BD-REC-03 の他アプリがマイクを使えないことの説明、BD-REC-13 の常駐通知と停止の通知の文言（作り直し待ちで常駐通知を停止の状態にするときの文言と気づかせ方を含む）、BD-REC-14 の省電力の状態の表示と導線、storage.md の空き容量の警告と OS の空き容量の管理の画面への導線（BD-STO-06）、FR-FIN-01 の⑤の表示が短い間だけ出て消えるときの抑え方（§5）、確定待ちの理由（部分的な復元と、保存の完了の知らせが届かないときの保存が終わっていない Chunk（storage.md §6.2）を含む）と読めない会議の表示、サンプルのない・ある空白区間と `bluetooth_input`（Bluetooth の入力で録音していない間。recording.md BD-REC-10）の表示（FR-TRV-03）、使用量の表示（§11）、録音中の会議の削除の扱い（§10）も）→ export.md（OQ-07。書き出し用の一時ファイルの保持期間の値と削除の契機、経過の下限と観測の値の置き場所を、architecture.md §6 の単調時計と起動の回数による判定に沿って決める。storage.md の `tmp/export/` の配置、緊急の書き出しが保持中のバイト列を手放さない扱い（§7）、連結した書き出しで欠落区間を無音で補うことも）→ dev-environment.md（Compose の ui 1.13.1 が求める compileSdk 37.1 と CON-01 の compileSdk 37 の食い違いを、採用の前に解消する。compileSdk を変えるなら UD-03 の変更としてオーナーに確認する。dependencies-and-costs.md §3.1。recording.md の NS-R-05 などの静的解析の規則の候補の採否、storage.md §8 の `dataExtractionRules` の全領域の除外と、§15 の静的解析の規則の候補（ファイルの port の外での `android.system.Os`、`SQLiteOpenHelper`・`DefaultDatabaseErrorHandler`・`getDatabasePath()`）の採否も）の順に進める。

## 3. 止まっていること・オーナーの判断待ち

| 事項 | 何を止めるか | 何を止めないか | 正 |
| --- | --- | --- | --- |
| applicationId が未決定 | 実際の会議の録音 | 設計 | CON-09 |
| リリースの署名の鍵の作成と保管 | 実データを入れるビルドの導入 | 設計・作業単位 1 | CON-09、SEC-KEY-02 |
| 実機の試験に使う機種 | OQ-05 の判断、OQ-13 の機種ごとの効果の記録、TST-DEV 群の試験 | 設計 | OQ-05・13、COST-06 |

## 4. 記録

新しいものを上に、1 行 1 件で書く。

| 日付 | 内容 |
| --- | --- |
| 2026-12-19 | レビューの指摘 6 件に対応（TST-DEV-01 の⑥で、理由の重なる割り込みを和集合の区間と理由を問わない空白区間のまとまりで 1 対 1 に照合し、理由ごとにも同じ規則で照合する（無音化は Bluetooth の経路と重ならない部分）、②も割り込みの和集合の長さにする。TST-RCV-01 で、救済した内容が一致したのに保存に失敗した Chunk を失われた Chunk とせず、記録と一時ファイルを残して再試行し次の起動で照合し直す（storage.md §9 の未保存の記録の③・手順 6、NT-S-02）。storage.md §9 の①・③で、開始サンプルが記録と違えば SHA-256 が一致しても隔離して記録を残す（TST-RCV-02 の③も）。§9 の手順 4 で、確定済みの会議に残った未保存の記録を照合の表の行で扱う（NT-S-05）。recording.md §4 の手順 7 で、会議の作成の途中で失敗したら作った分を消し、§9 で `meeting.json` のない作りかけのディレクトリを「読めない会議」として出さずに消す（storage.md §3.3、NT-S-12）。recording.md §5.2 の短い無音化で、フレームのない時間をサンプルのない空白区間として会議の時刻に足し、後から取り出したフレームの時間は足さない（NT-R-01・§14）） |
| 2026-12-19 | レビューの指摘 3 件に対応（TST-DEV-01 の③で経過時間に足すのをサンプルのない空白区間の長さだけにし、無音化の間に残したフレームの時間を重ねて足さない、⑥で 1 回の無音化でできる複数の空白区間を、同じ理由で音声を挟まずに続くまとまりとして 1 つの割り込みに対応付ける、recording.md の BD-REC-13・§5.1 で中断の理由がすべてなくなったときだけ常駐通知を「録音中」に戻し、無音化と Bluetooth の入力が重なる間は片方が解けても「中断中」のままにする（NT-R-11 も）） |
| 2026-12-19 | レビューの指摘 8 件に対応（architecture.md §6・recording.md の BD-REC-07・§2・§5.2・§6 で無音化の期間の始まりにそれまでの音声を Chunk として閉じ（FR-INT-01。サンプル番号は連続し、変換器は吐き出さない）、FR-STT-03 の空白区間にサンプルのある空白区間も含めて Overlap をせず理由を `gap` とする、recording.md §4 の停止で読み出しのスレッドの終わりを待ってからリングバッファを取り出す、§5.1・BD-REC-13 で作り直し待ちの間は常駐通知を停止の状態にする、storage.md §9 の部分的な復元で公開の前に意図（`mic/{連番}.partial.json`）を書き、公開の後に落ちても隔離せずに復元を続ける、§10 の手順 5 で削除の後に `VACUUM` と `wal_checkpoint(TRUNCATE)` を行い結果を確かめるまで墓標を残す（残らないことの実機の確認を requirements.md §11.9 に送り、SQLite の公式の文書の記述を §11.10.2 に記録）） |
| 2026-12-16 | レビューの指摘 13 件に対応（FR-INT-03・BD-REC-10 で Bluetooth 機器の入力がある間は `setPreferredDevice()` で Bluetooth でない入力を指定し、指定が守られない間の音声を Chunk に入れずに空白区間 `bluetooth_input` とする（他アプリの通信用の経路の選択が自分の録音に及ばないとは文書にないことを SDK で確かめて requirements.md §11.10.2 に記録し、TST-DEV-04 に試験を追加）、BD-REC-07・OQ-11 で無音化の期間を厳密な 0 によらず必ず空白区間に割り当て、捨てた 0 の連なりをサンプルのない空白区間、残したフレームをサンプルのある空白区間（会議の時刻に足さない）とする（architecture.md §6・用語集・storage.md の `recording_gaps` と BD-STO-15 も）、欠落区間と空白区間を重ねず重なりは欠落区間が受け持つ、0 の連なりの保留分を解除の通知では判定を続け作り直し・停止・取りこぼしでは音声として流す（NT-R-12）、NT-R-01 のフレーム数を変換の前の入力のレートで数える、未保存の記録の書き込みの前に終了した喪失は検出できないことを recording.md §11 に明記、移行の前の複製を一時の名前で作り残った `pre-v{n}` を検査の後に置き換える（NT-S-07）、保存の完了の知らせが 10 秒までに届かなければ `stop_requested` のまま写しで Barrier を評価し保存が終わっていない Chunk を理由に示す、例外確定のコミットの後の `meeting.json` の置き換えの失敗では `finalized` のまま再試行する、音声のない会議でも未保存の記録か隔離した Chunk があれば消さずに Barrier へ進める（NT-S-11）、登録済みの部分的に復元した Chunk を次の照合で隔離しない、会議の削除で移行の前の複製と退避した壊れた DB からもメタデータを消し（TST-SEC-05）、遅れた書き込みの終わりを待ってから墓標のファイルを消しメモリの墓標はプロセスの終わりまで残す） |
| 2026-12-15 | 基本設計 storage.md（BD-STO-01〜17）の初版を作成し、OQ-02（OS 同梱の SQLite を薄い自作のラッパーで使う。2026-12-15 にオーナーが選んだ）・OQ-08（開始の前は `getAllocatableBytes()`、録音中は Chunk の完成ごとに `StatFs`。予備 200 MB と 3 段階の初期値）・OQ-09（書きかけのファイルへの約 1 秒ごとの追記）を解決。UD-11 を保存ルート（`noBackupFilesDir` の下の CE ストレージ）として設計し、未保存の記録を会議の `unsaved/` に Chunk ごとのファイルで置くこと、記録の書き込みの再試行の契機、保存の完了の知らせ、書きかけの開始の記録、空白区間・経路・取りこぼし・計測値の置き場所、設定値の SharedPreferences を決めた。取りこぼしでサンプル番号が進むときにその位置で Chunk を閉じることを FR-REC-01・TST-AUD-03・recording.md に追加。保存の API と SQLite の版（API 34 は 3.39 か 3.42）・`VACUUM INTO`・自動バックアップの対象を SDK と公式の文書で確かめて requirements.md §11.10.2 に記録し、OQ の状態、依存の台帳（Room を採用しないものに）、architecture.md・recording.md の参照、基本設計の README・docs/README・README の状態を更新（iOS 版 main `d86bf648` の storage.md を参照） |
| 2026-12-13 | 基本設計 recording.md（BD-REC-01〜14）の初版を作成し、OQ-11（無音化の通知の後にちょうど 0 のフレームが一定の長さ以上続く連なりだけを捨てて空白区間にし、0 でないフレームは捨てない）・OQ-12（MVP では Bluetooth のマイクを使わない）・OQ-13（状態の表示と OS の設定画面への導線だけ）を解決（OQ-12・13 と、録音を他アプリより優先する privacy-sensitive の指定は、2026-12-13 にオーナーが選んだ）。Bluetooth のマイクの経路と BLUETOOTH_CONNECT・同時の録音・`AudioRecord` の形式と時刻・バッテリー最適化と背面の制限・`startForeground()` の時間の制限を SDK と公式の文書で確かめて requirements.md §11.10.2 に記録し、FR-INT-03・08、OQ-11〜13、TST-AUD-05・TST-DEV-02・04、依存の台帳、architecture.md・基本設計の README の参照と状態を更新（iOS 版 main `d86bf648` の recording.md を参照） |
| 2026-12-13 | レビューの指摘 2 件に対応（TST-RCV-01 の②で、未保存の記録が残る連番の一時ファイルの救済した内容が記録の SHA-256 と一致すれば FR-RCV-02 の①のとおり正式な名前で保存して記録を消し Barrier を妨げないことを求め、救済できない・一致しない・保存に失敗した場合だけ確定待ちとする（対応する要件に FR-RCV-02 を追加）、TST-DEV-08 で既定以外にした設定値も復元されずに既定の値であることを合格の条件にし、扱いを詳細設計に送る文を削除） |
| 2026-12-12 | レビューの指摘 6 件に対応（architecture.md の BD-ARC-14 で記録の文脈はバイト列を写さず SHA-256 の計算の後に手放し、保存に成功した Chunk の始まっていない記録の書き込みを取りやめて、記録の待ちを BD-ARC-13 の上限 20 件の中に収める（§4・NT-15 も）、§6 の書き出し用の一時ファイルの保持期間を、観測ごとに経過の下限を足して再起動をまたいで数える方式に改め NT-16 を追加、依存の台帳の Robolectric のライセンスに一部の Apache-2.0 を記録、手順 7 で台帳と許可リストをそろえる対象を採用した依存に限り、採用の前の候補の調査の訂正は台帳だけでよいとする（手順 5 の `tools/versions` も採用した開発ツールに限る）、update-specs スキルの ID の重複の検査で引用の中の表を数え、§5 の状態の記載場所から PROGRESS.md §1 を外す） |
| 2026-12-12 | レビューの指摘 5 件に対応（FR-RCV-02 で未保存の記録が残る連番の一時ファイルを記録と照合し、先頭だけを救済した Chunk を部分的に復元した Chunk としてハッシュ不一致の扱い（文字起こしの対象外）のまま残し、救済できなかった末尾を欠落区間とし、記録は例外確定で `lossRecord` に永続化した後か会議の削除のときだけ消す（FR-FIN-01・02、FR-STT-01、§13、TST-RCV-02・TST-FIN-02 も）、architecture.md §6 で書き出し用の一時ファイルの保持期間を壁時計ではなく単調時計と起動の回数（`Settings.Global.BOOT_COUNT`。requirements.md §11.10.2 に SDK で確認して追加）で測り、再起動の後も期限の前に消さない、依存の台帳の手順 4 で間接的な依存の通信と SEC-NET-06 の例外の承認を確かめる、update-specs スキルの ID の重複の検査でコードフェンスの中の行を数えない、PROGRESS.md の記録の表のコードの中の `\|` をエスケープ） |
| 2026-12-12 | レビューの指摘 5 件に対応（architecture.md §6・§4 で欠落区間の位置とサンプル数を、落とした入力のフレーム数から変換の端数の位置を含めて 16 kHz の時間軸に換算したものとする、依存の台帳の手順 5 でテストだけで使う依存も含め Gradle で取得する依存すべてにバージョンカタログ・ロック・検証メタデータを求め、手順 7 でモデルも許可リストに足し台帳とそろえる対象にし、Android SDK と Android Studio の利用条件に確認日と出典の URL を添える、update-specs スキルの ID の重複の検査で行頭に `\|` のない表の行も数える） |
| 2026-12-12 | レビューの指摘 3 件に対応（architecture.md §6・§4 で入力の取りこぼしを空白区間ではなくサンプル数を持つ欠落区間とし、連結した書き出しで無音で補う（requirements.md §13 の欠落区間に取りこぼしを追加）、依存の台帳の AndroidX の行に Compose の ui 1.13.1 が compileSdk 37.1 以上を求め CON-01 と食い違うことを AAR で確認して記録、update-specs スキルの影響分析の検索に `SEC 全般` などの接頭辞の全体の書き方を追加） |
| 2026-12-10 | レビューの指摘 4 件に対応（FR-FIN-01 の⑤の未保存の記録の再試行を、新しい Chunk が完成しない間（割り込み・停止の操作の後の確定待ち）も、保存・例外確定での破棄まで続け、契機は基本設計で決める、BD-ARC-14・NT-15 で記録の書き込みの完了が外すのは⑤で加えた表示だけとし、FR-SAV-05 の件数の表示は通常の条件で残す、NT-14 で要件が数値の基準を定めたもの（TST-DEV-03 の合図の間隔の誤差 100 ms 以下など）を合否の条件に残す、UD-09 の alpha の状態の出典に requirements.md §11.3 の確認日と URL を添える） |
| 2026-12-08 | レビューの指摘 6 件に対応（依存の台帳の許可リストにテストと開発の依存を含め、承認日はオーナーの確認が要ったものだけに書く、TST-SEC-10 をアプリが `IME_FLAG_NO_PERSONALIZED_LEARNING` を指定していることの確認と設定画面の残る危険の明記に、update-specs スキルの ID の重複の検査で字下げした表の行も数えることと、フェンスの検査でリストの項目の中の引用のフェンスを判定すること） |
| 2026-12-08 | レビューの指摘 6 件に対応（FR-SUM-05 の再生成を照合に通る最も新しい版で行い、通る版がなければ始めない（状態遷移図・TST-SEC-11 も）、TST-STT-10 の自動開始に FR-STT-06 のエンジンが使えないときの待ち、architecture.md に BD-ARC-14（未保存の記録を保存とは別の文脈で書き、書き込みが完了するまで FR-FIN-01 の⑤の表示を出す）と §4・§7・NT-15、update-specs スキルの ID の重複の検査で最初の列の太字・コードの印を除くことと、フェンスの検査でリストの印の後のフェンスと項目の終わりで閉じるフェンスを判定すること） |
| 2026-12-07 | レビューの指摘 14 件に対応（architecture.md に BD-ARC-13（録音パイプラインは書き込みの完了を待たず、書き込み待ちと保持中の上限 20 件・FR-SAV-05 の表示の閾値 5 秒）を追加し、BD-ARC-08 の延期を録音の終了までに、§12.1・12.2・13.1・13.2 に満たす要件を追加、TST-STT-10 の自動開始に FR-STT-13 の延期の例外、依存の台帳に費用の列と COST-01・02 の出典の URL と GitHub Actions の無料の枠、docs/README.md で字下げしたコードブロックを禁止、update-specs スキルの UD の変更・廃止の確認と、ID の重複の検査の空白の許容と、フェンスの閉じの字下げの判定） |
| 2026-12-06 | レビューの指摘 10 件に対応（TST-STT-05 の照合に通る版がないときの表示、TST-DEV-10 でロックだけを理由とする延期を不合格に、architecture.md の録音中の経過時間を単調時計で測ること（§6）と根拠のセグメント ID に版番号を含めること（§10）、依存の台帳に通信と保守の状況の列と AndroidX の版の出典の URL を追加、docs/README.md の BD の置き場所の例外、update-specs スキルの CRLF のフェンス・引用の終わりで閉じるフェンス・群の並びの検索） |
| 2026-12-06 | レビューの指摘 11 件に対応（FR-STT-02 の終端の状態を始めた状態に合わせ、P2 の completed からの失敗区間の再試行を状態遷移図に追加、FR-INT-03・FR-SAV-04・TST-INT-04・TST-SAV-03 の背面の通知から停止理由を外す、FR-STT-05・SEC-INT-03・TST-STT-09・TST-SEC-11 の照合に通らない版の表示と会議の削除の例外、no_legacy_speech_recognizer と FR-STT-01 の `ACTION_RECOGNIZE_SPEECH` の扱い、TST-CI-05 の取得元とテレメトリの検査、TST-RCV-01 の `lossRecord` の時点、CLAUDE.md の実時間の待ちを単体・結合に限定、update-specs スキルのリスト・引用の中のフェンスと末尾に改行のない行の数え方） |
| 2026-12-06 | オーナーの決定 UD-11〜13 を記録（OQ-10: MVP は CE ストレージだけ、OQ-14: IME は学習の無効化と警告、EPL の JUnit 4・JUnit Jupiter・JaCoCo をテストと開発の道具に限り承認）。Android Studio と SDK の導入を確認し、requirements.md §11.9 を SDK の `api-versions.xml`・ソースと公式の文書で確認して §11.10 に記録（§11.7 の限定配布を 50 台に、§11.8 の Live Updates を API 36.1 に訂正）。基本設計の README.md と architecture.md（BD-ARC-01〜12）の初版を作成 |
| 2026-12-05 | レビューの指摘 4 件に対応（FR-FIN-01 の未保存の記録に SHA-256 を含め、復旧で正式な名前のファイルと照合して消す・TST-RCV-01 の③、NFR-UX-03・SEC-PLT-07・TST-DEV-12 のロック画面の表示を状態と経過時間に限定、TST-SEC-02・TST-DEV-07 の承認したモデルの取得の通信を別に記録、update-specs スキルの字下げとチルダのフェンスの検査） |
| 2026-12-05 | レビューの指摘 4 件に対応（FR-STT-01・SEC-INT-01・TST-STT-01 の認識の直前のハッシュの照合、状態遷移図の `transcribing → transcribed` の開始状態の区別、TST-RCV-01 の FR-SAV-05 の表示を時間を超えた書き込み待ちに限定、update-specs スキルの 4 個以上のバッククォートのフェンスの検査） |
| 2026-12-03 | レビューの指摘 4 件に対応（FR-FIN-01 の未保存の記録に書き込み待ちの Chunk を含める、SEC-NET-01 の書き出しの例外、SEC-DAT-06 の期限の後の削除の契機、TST-SEC-01 の SEC-NET-04 承認後の照合） |
| 2026-12-03 | レビューの指摘 8 件に対応（FR-REC-04 の空白区間を単調時計で記録、状態遷移図の割り込みからの自動再開、NFR-REL-04・FR-SAV-05 の書き込み待ちの扱い、D1〜D3 の書き出しの例外、SEC-PLT-07 の `setLocalOnly` の残る危険、TST-GEN-01 の適用範囲、update-specs スキルの ID の重複とコードフェンスの検査） |
| 2026-12-02 | レビューの指摘 3 件に対応（FR-STT-12 の録音中の自動開始の待ち行列と TST-STT-10 の追加、SEC-APP-05・TST-SEC-14 の部分的な重なり、update-specs スキルの範囲の検索） |
| 2026-12-02 | レビューの指摘 10 件に対応（文字起こしの状態遷移と終端の failed、FR-STT-01 のファイル入力の確認、SEC-APP-04 の暗黙の Intent、§10.1 の通信の例外、SEC-DAT-06 の期限による削除、TST-DEV-03・05 の手順、update-specs・review-findings-fix スキルの検索・検査・記録の手順） |
| 2026-12-02 | 要件定義の 4 文書の初版と、CLAUDE.md・README・docs/README・PROGRESS・スキル・.gitignore などの規則の初版を作成（iOS 版 main `30002494`・Minutes main `9babaa7b` を参照） |
