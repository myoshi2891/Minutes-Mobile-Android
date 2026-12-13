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
| 3 | 基本設計 MVP の 7 文書（architecture → recording → storage → transcription → ui → export → dev-environment） | 文書 | [docs/02-basic-design/README.md](docs/02-basic-design/README.md) | 進行中（architecture.md 初版。次は recording.md） |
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

- **次の 1 手**: 基本設計 recording.md に着手し、OQ-11（無音化の検出と空白区間の境界）・OQ-12（Bluetooth のマイク）・OQ-13（メーカーの省電力機能への対策）と、入力の取りこぼしの検出と欠落区間としての記録の形（architecture.md §6。落とした入力のフレーム数を 16 kHz のサンプル数に換算し、変換の端数の位置を引き継ぐ実装を含む）を決める。着手の前に、Bluetooth のマイクを録音に使う手順と BLUETOOTH_CONNECT の要否を公式の文書で確かめる（requirements.md §11.9 の「一部確認」の行）。前提は architecture.md の BD-ARC-04・08・09・12〜14 と §4（BD-ARC-13 の書き込み待ちの上限 20 件・表示の閾値 5 秒は初期値で、storage.md と実機の計測で見直す）。
- **その後**: storage.md（OQ-02・08・09。UD-11 を反映。BD-ARC-14 の未保存の記録の置き場所と形式、記録の書き込みの再試行の契機（FR-FIN-01 の⑤。停止の操作の後の確定待ちでも続ける）、書きかけの一時ファイルと未保存の記録を連番で対応付ける方法と部分的に復元した Chunk の記録の形（FR-RCV-02）も決める）→ transcription.md（OQ-03・05）→ ui.md（OQ-04。UD-12 を反映）→ export.md（OQ-07。書き出し用の一時ファイルの保持期間の値と削除の契機、経過の下限と観測の値の置き場所を、architecture.md §6 の単調時計と起動の回数による判定に沿って決める）→ dev-environment.md（Compose の ui 1.13.1 が求める compileSdk 37.1 と CON-01 の compileSdk 37 の食い違いを、採用の前に解消する。compileSdk を変えるなら UD-03 の変更としてオーナーに確認する。dependencies-and-costs.md §3.1）の順に進める。

## 3. 止まっていること・オーナーの判断待ち

| 事項 | 何を止めるか | 何を止めないか | 正 |
| --- | --- | --- | --- |
| applicationId が未決定 | 実際の会議の録音 | 設計 | CON-09 |
| リリースの署名の鍵の作成と保管 | 実データを入れるビルドの導入 | 設計・作業単位 1 | CON-09、SEC-KEY-02 |
| 実機の試験に使う機種 | OQ-05・13 の判断、TST-DEV 群の試験 | 設計 | OQ-05・13、COST-06 |

## 4. 記録

新しいものを上に、1 行 1 件で書く。

| 日付 | 内容 |
| --- | --- |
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
