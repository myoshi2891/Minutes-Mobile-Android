---
name: update-specs
description: docs/ の仕様書（FR・NFR・CON・INV・OQ・SEC・TST・COST・UD・BD）を追加・変更・廃止するとき、基本設計・詳細設計を書くときに使う。「仕様書を更新」「要件を追加」「要件を変更」「要件を廃止」「設計書を直す」「基本設計を更新」「OQ を解決」「UD を記録」「update the spec」などで起動する。ID で影響を分析し、同じ作業で関連する文書を直し、PROGRESS.md の次のアクションまで更新する。Kotlin の実装には使わない。
---

# 仕様書の更新（update-specs）

`docs/` の仕様書を変えるときの手順。ID の体系と出典の書き方は [docs/README.md](../../../docs/README.md) §3、文書の規約は同 §2・§4 による。

## 1. 変更の種類と置き場所を決める

| 変更するもの | 置き場所 |
| --- | --- |
| FR・NFR・CON・INV・OQ | `docs/01-requirements/requirements.md` |
| SEC（と §10.1 の禁止事項・§11 の MASVS 対応表） | `docs/01-requirements/security-requirements.md` |
| TST | `docs/01-requirements/test-requirements.md` |
| COST・依存の台帳 | `docs/01-requirements/dependencies-and-costs.md` |
| UD | `docs/README.md` §5 |
| OQ の解決 | requirements.md §12 の状態の列と、基本設計の README（`docs/02-basic-design/README.md` ができたら、その §3） |
| BD | 各基本設計書の §1（architecture.md は §3） |

## 2. 止めてオーナーに聞く

次の変更は、オーナーの答えを得るまで書かない。答えを得たら、オーナーの言葉で記録する。

- 費用が発生するもの、GPL 系・EPL・独自のライセンス（UD-05）。
- 新しい UD と、既存の UD の変更・廃止（変えた内容は、オーナーの承認を得てからオーナーの決定として記録する）。
- applicationId とリリースの署名の鍵（CON-09）。
- 要件の削除、MVP と P2 の入れ替え。
- INTERNET 権限の追加（SEC-NET-01・04）。

## 3. 影響を分析する

`docs/`・`CLAUDE.md`・`README.md`・`PROGRESS.md`・`.claude/skills/` を、ID の 6 つの書き方と、古い値・機能の名前で検索する。

1. 完全一致（例: `FR-REC-05`）。
2. 群（例: `FR-REC 群`）。
3. 範囲と並び（例: `FR-REC-01〜09`・`FR-REC-04・05`）。
4. スラッシュ区切り（例: `FR-REC-04/05`）。
5. 群の並び（接頭辞を先頭の群にだけ付けたもの。例: `FR-CNS・REC・EXP 群`）。
6. 接頭辞の全体（例: `SEC 全般`。SEC-APP-01 など SEC のどの ID を変えるときも探す）。

```bash
# 群の並びは、対象の群が先頭のもの（FR-REC・）と 2 番目以降のもの（・REC・ か ・REC 群）の 2 つの式で探す。接頭辞の全体は、接頭辞（FR 全般）と群（FR-REC 全般）の 2 つの式で探す
grep -rn -e 'FR-REC-05' -e 'FR-REC 群' -e 'FR-REC-[0-9]*〜' -e 'FR-REC-[0-9]*・' -e 'FR-REC-[0-9]*/' -e 'FR-REC・' -e 'FR-[A-Z・]*・REC[・ ]' -e 'FR 全般' -e 'FR-REC 全般' docs CLAUDE.md README.md PROGRESS.md .claude/skills
```

範囲・並び・スラッシュ区切り・群の並びの書き方は、完全一致の結果と合わせて、目で展開して対象の ID や群が含まれるかを確かめる（群の並びの式は、`NFR-` の群など別の接頭辞の並びにも当たりうる。接頭辞の全体の式も、`FR 全般` が `NFR 全般` に当たりうる）。

## 4. 書く

- ID は再利用しない。廃止は行を残して「廃止（理由・日付）」と書く。
- iOS 版から継承した ID は同じ意味で使う。Android 固有の要件は群の末尾に追番する。
- 必須の列を埋める: FR・NFR は出典とフェーズ、CON は出典、SEC はフェーズ・作り込み / 検証・MASVS、TST は対応する要件とレベル。
- SEC の MASVS の列を変えたら、security-requirements.md §11 の対応表も同じ作業で直す。
- 基本設計・詳細設計の各節の冒頭に「満たす要件:」を書き、「セキュリティ」と「テスト観点」の節を置く。
- 技術の版数・提供状況には、確認日と出典の URL を添える。記憶で書かない。
- 実機で確かめていないことは断定せず、requirements.md §10（断定しない事項）か §11.9（未確認の事項）か OQ へ送る。
- 1 文書は 2,000 行未満。図は Mermaid。コードフェンスには言語を指定する。
- 利用者の氏名・メールアドレスなどの個人情報を書かない。

## 5. 状態の記載場所をすべて更新する

- `docs/README.md` §1（文書の一覧と状態）。
- `docs/02-basic-design/README.md`・`docs/03-detailed-design/README.md` の §1（できたら）。
- `README.md` の「現在の状態」。
- `CLAUDE.md` の §1（食い違うときだけ）。

## 6. 確かめる

`scripts/verify-docs.py` ができるまでは、手作業で次を確かめる。

- 定義した ID（表の行の先頭）に重複がない。
- 本文で参照する ID がすべて定義されている（範囲・並び・群も展開して確かめる）。
- 相対リンクの先が存在する。
- コードフェンスに言語がある。
- 各文書が 2,000 行未満。

```bash
# 定義した ID の重複（脅威の T-nn、データの分類の D1〜D5 も含める。基本設計書では BD-xxx-nn だけを数える。基本設計書の表の行の先頭の OQ・T などは参照で、定義ではないため。表の行（字下げした行を含む）の最初の列を取り出し（行頭に `|` のある行に加え、区切りの行（`---` の行）から空行か `|` のない行までを表とし、その中の行頭に `|` のない行と、行頭に `|` のない見出しの行も表の行として扱う。引用（行頭の `>`）の中の表も、引用の印を外してから同じように判定し、引用の深さが変わったら表は終わったものとする。コードフェンスの中の行は、表の例として書いたものとして数えない。フェンスは、引用とリストの印を外した後の 3 個以上のバッククォートかチルダの開きから、同じ文字で同じ数以上だけの閉じ（字下げが開きより 4 個以上深いものは内容）までとし、引用が終わるか、開きのフェンスの桁より浅い空行でない行が来たら閉じたものとする。バッククォートの開きの情報文字列にバッククォートがあればフェンスではない。末尾の CR は除いて判定する。取り出しの awk は変数 t に置き、要件と基本設計書の両方で使う）、太字・斜体・コードの印（*・_・バッククォート）と前後の空白を除いてから、列の先頭の ID を数える。印の有無や空白の数が違っても同じ ID として数える。基本設計書がまだなくても動くよう find で列挙し、/dev/null を足して標準入力を待たないようにする）
t='function first(s) { sub(/^[ \t]*[|]?/, "", s); sub(/[|].*/, "", s); print s } function detab(s, i, c, r, k) { r = ""; k = 0; for (i = 1; i <= length(s); i++) { c = substr(s, i, 1); if (c == "\t") { do { r = r " "; k++ } while (k % 4) } else { r = r c; k++ } } return r } function fence(s) { ch = substr(s, 1, 1); if (ch == "`") match(s, /^`+/); else if (ch == "~") match(s, /^~+/); else return 0; len = RLENGTH; if (len < 3) return 0; info = substr(s, len + 1); gsub(/^[ \t]+|[ \t]+$/, "", info); return !(ch == "`" && index(info, "`")) } FNR == 1 { tbl = 0; prev = ""; open = 0; tdp = 0 } { line = $0; sub(/\r$/, "", line); q = line; depth = 0; while ((!open || depth < odepth) && match(q, /^[ \t]*>[ ]?/)) { q = substr(q, RLENGTH + 1); depth++ } q = detab(q); match(q, /^ */); n = RLENGTH; if (open && (depth < odepth || (q ~ /[^ ]/ && n < oind))) open = 0; if (open) { if (fence(substr(q, n + 1)) && ch == och && len >= open && info == "" && n - oind <= 3) open = 0; prev = ""; next } pos = n; r = substr(q, n + 1); while (1) { while (match(r, /^([-*+]|[0-9]+[.)])/) && (length(r) == RLENGTH || substr(r, RLENGTH + 1, 1) == " ")) { w = RLENGTH; a = substr(r, w + 1); match(a, /^ */); pos += w + RLENGTH; r = substr(a, RLENGTH + 1) } if (!match(r, /^>[ ]?/)) break; r = substr(r, RLENGTH + 1); depth++; match(r, /^ */); pos = RLENGTH; r = substr(r, RLENGTH + 1) } if (fence(r)) { open = len; och = ch; odepth = depth; oind = pos; tbl = 0; prev = ""; next } tl = line; td = 0; while (match(tl, /^[ \t]*>[ ]?/)) { tl = substr(tl, RLENGTH + 1); td++ } if (td != tdp) { tbl = 0; prev = "" } tdp = td; if (index(tl, "|") == 0) { tbl = 0; prev = tl; next } if (tl ~ /^[ \t]*[|]/ || tbl) first(tl); if (tl ~ /^[ \t]*[|]?[ \t]*:?-+:?[ \t]*([|][ \t]*:?-+:?[ \t]*)*[|]?[ \t]*$/) { if (!tbl && prev !~ /^[ \t]*[|]/ && index(prev, "|")) first(prev); tbl = 1 } prev = tl }'; { awk "$t" docs/01-requirements/*.md docs/README.md | sed -E 's/[*_`]//g; s/^[[:blank:]]+//' | grep -oE '^((FR|NFR|SEC|TST)-[A-Z0-9]+-[0-9]+|(CON|INV|OQ|COST|UD|T)-[0-9]+|D[0-9]+([[:blank:]]|$))'; awk "$t" /dev/null $(find docs/02-basic-design -name '*.md' 2>/dev/null) | sed -E 's/[*_`]//g; s/^[[:blank:]]+//' | grep -oE '^BD-[A-Z0-9]+-[0-9]+'; } | sed -E 's/[[:blank:]]+$//' | sort | uniq -d
# 言語のないコードフェンス（3 個以上のバッククォートかチルダの開きのフェンスを判定する。引用（行頭の `>`）の印を外し、字下げの深さによらず判定するので、リストの項目の中（4 個以上の空白で字下げしたものを含む）と引用の中のフェンスも見る。フェンスの外の行は、リストの印（-・*・+・1.・1)）とその後の空白も外してから判定するので、印と同じ行で開くフェンスも見る（開きの字下げは、印と空白の後の桁とする）。リストの印の後に引用の印が続く行（リストの項目の中の引用）では、その引用の印も外して深さに数え、続くリストの印も外す。字下げしたコードブロックは使わない規約（docs/README.md §2）のため、開きは字下げを区別しない。閉じは、引用の印を外した後の字下げ（タブは 4 桁ごとの位置まで進める）が開きのフェンスの字下げより 4 個以上深い行を内容として扱い、閉じと見なさない（最上位のブロックでは、4 個の空白で字下げしたフェンスは内容）。リストの項目の中で開いたフェンスは、字下げが項目の内容の桁（印の後の空白の後の桁。空白が 5 個以上か印だけの行では、印の後の 1 桁）より浅い、空行でない行が来たら項目とともに閉じたものとし、その行を（行頭のリストの印・引用の印を外して）開きとして判定し直す。項目の内容の桁はフェンスの外の行で記録し、印のない行の字下げがその桁より浅ければ項目が終わったものとして消す（段落の字下げの浅い続きの行でも消す近似で、その後のフェンスは最上位のものとして判定する）。引用の深さが変わったらリストの記録を消す。引用の中で開いたフェンスは、同じ深さの引用の行で閉じるか、引用が終わった（印が足りない行が来た）ところで閉じたものとする。バッククォートの開きの情報文字列にバッククォートがあればフェンスではない。閉じは開きと同じ文字で同じ数以上だけの行。末尾の空白と CR（CRLF の改行）は除いてから判定する。macOS の bash 3.2 は ** を展開しないので階層ごとに書く）
awk 'function detab(s, i, c, r, k) { r = ""; k = 0; for (i = 1; i <= length(s); i++) { c = substr(s, i, 1); if (c == "\t") { do { r = r " "; k++ } while (k % 4) } else { r = r c; k++ } } return r } function strip() { while ((!open || depth < odepth) && match(line, /^[ \t]*>[ ]?/)) { line = substr(line, RLENGTH + 1); depth++ } if (index(line, "\t")) line = detab(line); match(line, /^ */); n = RLENGTH } function fence(s) { ch = substr(s, 1, 1); if (ch == "`") match(s, /^`+/); else if (ch == "~") match(s, /^~+/); else return 0; len = RLENGTH; if (len < 3) return 0; info = substr(s, len + 1); sub(/^[ \t]+/, "", info); return 1 } FNR == 1 { open = 0; ns = 0; pdepth = 0 } { line = $0; sub(/[ \t\r]+$/, "", line); depth = 0; strip(); if (open && depth < odepth) open = 0; if (open && line != "" && n < ocol) { open = 0; strip() }; if (depth != pdepth) ns = 0; pdepth = depth; if (open) { if (fence(substr(line, n + 1)) && ch == och && len >= open && info == "" && n - oind <= 3) open = 0; next }; if (line == "") next; while (1) { while (ns > 0 && n < col[ns]) ns--; pos = n; rest = substr(line, n + 1); while (match(rest, /^([-*+]|[0-9]+[.)])/) && (length(rest) == RLENGTH || substr(rest, RLENGTH + 1, 1) == " ")) { w = RLENGTH; after = substr(rest, w + 1); match(after, /^ */); s = RLENGTH; col[++ns] = pos + w + (s == length(after) || s > 4 ? 1 : s); pos += w + s; rest = substr(after, s + 1) }; if (substr(rest, 1, 1) != ">") break; line = rest; strip(); ns = 0; pdepth = depth }; if (!fence(rest)) next; if (ch == "`" && index(info, "`") > 0) next; if (info == "") print FILENAME ":" FNR; open = len; och = ch; odepth = depth; oind = pos; ocol = ns > 0 ? col[ns] : 0 }' docs/*.md docs/*/*.md
# 行数（2,000 行以上の文書だけを表示する。何も出なければ合格。wc -l は末尾に改行のない最後の行を数えないため awk の NR で数える）
for f in docs/*.md docs/*/*.md; do awk -v f="$f" 'END { if (NR >= 2000) print f ": " NR " 行（2,000 行未満にする）" }' "$f"; done
```

## 7. PROGRESS.md を更新する

- §1 の状態。
- §2 の次のアクション（空にしない）。
- §3 の止まっていること（増えた・解けたもの）。
- §4 の先頭に 1 行の記録。

## 8. コミット

頼まれたときだけ、`dev` で `docs(<scope>): <subject>` の形式でコミットする。
