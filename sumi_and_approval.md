# AI が書く「つなぎ方の表」で IO の箱を動かし、人が許してから出力する仕組み

（技術の公開文書）

- 公開の版：1.0（2026-12-16）
- 書いた人：タタミイシ（GitHub: tatamiishi）
- 使ってよい条件：CC BY 4.0（`LICENSE`）。だれでも読み、写し、作り、売ってよい。
- 目的：AI から機械を安全に動かすための考えを、だれでも自由に使えるように日付つきで公開する。
- 試作は 2026-12-13 に FPGA の小さな板（Tang Nano 9K）で動いた。5 章は案で、まだ作っていない。

## English abstract

A system in which a large language model (LLM) changes the behaviour of an industrial-style digital I/O box
without changing its circuit. The box contains a fixed set of logic primitives (edge detectors, look-up tables,
counters, set/reset latches, output selectors). The LLM, through a tool interface such as the Model Context
Protocol (MCP), writes a small "wiring table" (88 bytes in the prototype, protected by a CRC) that selects which
signal feeds each primitive. The table is validated on the host, loaded into the box only while outputs are
disarmed, and then runs inside the box without the PC. Outputs stay in a safe state until a human approves an
"arm" request on a separate approval surface (a desktop dialog on the PC, or the box's own display and button). The
approval path cannot be called by the AI. Loading a new table cancels any pending or granted approval. A watchdog, the safe
state and an emergency-stop input sit behind the table, so whatever the table says, outputs fall to the safe state
when the AI or PC goes silent. The table may be persisted in the box's flash; after power-up the table is
restored but the outputs are not armed. The same table format can drive other devices, such as a paddy-field
water gate. Section 5 adds an approved set of tables (tables outside the set are refused by the box itself) and approval rules that depend on the output power class of the attached terminal board. Variants are listed in section 6.

## 1. 何を解くか

PC や AI から IO の箱（デジタルの入出力の箱）を動かすとき、次の 2 つが同時に欲しい。

1. 箱の動き方を、回路や中のプログラムを作り直さずに、言葉の頼みから替えたい。
2. AI がまちがえても、人が許すまで機械が動かないでほしい。PC や AI が止まったら、出力は安全な状態に戻ってほしい。

## 2. 全体の形

```
人（言葉で頼む）
  → PC の上の AI アプリ（例：Claude デスクトップ）
  → PC の中の道具の口（MCP など）
  → USB → IO の箱（KOMA）
       中に：決まった部品 ＋ つなぎ方の表（SUMI） ＋ 見張り・安全な状態・ARM
人（許す／断る）
  → 許しの画面（PC の窓・箱の液晶とボタン）。AI はこの口を使えない
```

- **KOMA**：ID を持つ IO の箱 1 台。
- **SUMI**：KOMA の動き方を決める、つなぎ方の表。
- **ARM**：出力を動かしてよい状態。ARM が切なら、出力は決めておいた安全な値になる。

## 3. つなぎ方の表（SUMI）

### 3.1 箱の中の部品（試作の数）

| 部品 | 数 | はたらき |
|---|---|---|
| EDGE | 4 | 線の立ち上がり・立ち下がりで 1 歩だけ 1 |
| LUT | 8 | 線 4 本までの好きな論理（16 ビットの真理値表） |
| CNT | 4 | 24 ビットで数える。決めた数（goal）と同じ間 1。リセットの線あり |
| SR | 4 | 覚える（リセットが勝つ） |
| OUT | 8 | どの線を出力 DO0〜7 に出すか |

### 3.2 線（32 本）

`0`・`1`・`MS`（1 ms ごとに 1 歩だけ 1）・`ARM`・入力 `DI0`〜`3`・各部品の出口（`EDGE0`〜`3`・`LUT0`〜`7`・`CNT0`〜`3`・`SR0`〜`3`）・
`PC4`〜`7`（PC が書いた値。表から見るスイッチ）。線は 5 ビットの番号で指す。

### 3.3 88 バイトの並び

| 場所（バイト） | 中身 |
|---|---|
| 0〜3 | EDGE 1 バイト×4：下 5 ビット＝入力の線、bit5＝立ち上がり、bit6＝立ち下がり |
| 4〜51 | LUT 6 バイト×8：入力の線 4 つ（各 1 バイト）＋真理値表 16 ビット（リトルエンディアン） |
| 52〜71 | CNT 5 バイト×4：数える線・リセットの線・goal 24 ビット |
| 72〜79 | SR 2 バイト×4：セットの線・リセットの線 |
| 80〜87 | OUT 1 バイト×8：下 5 ビット＝出す線、bit7＝この出力を表で使う |

表は CRC-32 を付けて送る。88 バイトそろわない・CRC が合わないときは、箱は表を入れない。

### 3.4 人と AI が書く形（JSON）

```json
{"name": "S1 で DO0 を入り切り",
 "EDGE": [{"in": "DI0", "rise": true}],
 "LUT": [{"in": ["EDGE0", "SR0"], "expr": "a and not b"},
         {"in": ["EDGE0", "SR0"], "expr": "a and b"}],
 "SR":  [{"set": "LUT0", "rst": "LUT1"}],
 "OUT": {"DO0": "SR0"}}
```

- LUT の式（`a` `b` `c` `d`・and or not・& | ^ ~・0 1）は PC の側で 16 ビットの表に直す。式をプログラムとして実行しない。
- AI はこの JSON を書き、道具 `wire_check`（箱に入れず PC で模擬して確かめる）→ `wire_load`（入れる）の順で使う。

### 3.5 箱の中の動き

- 部品は 1 歩ずつ同時に進む。試作では線を選ぶ回路を順番に使い回し、10 クロック（24 MHz で約 0.42 µs）で 1 歩。
- 表を入れた後は PC を通さず、箱だけで入力に反応して出力を出す。
- PC の側に、箱と 1 歩ずつ同じ動きをする模型を置き、表を入れる前に試せる。回路と模型が同じことは、でたらめな表で照らして確かめる。

## 4. 人が許してから動く守り

1. 出力・PWM・通信の口の送りは、ARM の間だけ線に出る。ARM が切なら安全な値。
2. AI は `request_arm` で「動かしたい」と頼むだけ。頼みには短い ID と理由が付き、人の画面に「許す／断る」が出る。人が許した後、AI がもう一度 `request_arm` を呼ぶと、その許しを 1 回だけ使って ARM する。
3. 許しの画面は、AI が呼べない別の口にする（PC の窓、箱の液晶とボタン）。AI の道具の中に「許す」は無い。
4. 許しの画面には、表の名前（AI が付けた物）ではなく、**表が実際に動かす出力**を書き添える。人は出力のほうを見て決める。
5. 表は ARM が切のときだけ入れ替えられる（箱が断る）。表を替えると、待っている頼みと出た許しを取り消す。許しは「その時の表」に対するもの。
6. 見張り・安全な状態・非常停止は表の後ろに立つ。どんな表でも、AI や PC が黙れば見張りが切れて ARM が切れ、出力は安全な値に戻る。非常停止の線が切れていれば、箱が ARM を断る。
7. 触ってはいけない出力と、同時に入れてはいけない出力の組み合わせ（禁じた組み合わせ）を人が決まりとして書く。その線を使う表は入れる前に断る。この決まりは AI からは変えられない。試作では、この確かめは PC の側でする。箱の側で断る形は 5 章。
8. 表を箱のフラッシュに残せる。並びは「表 → CRC → 最後に印」の順に書き、途中で電源が切れても半端な表は読まない。電源を入れ直すと表は戻るが、ARM は戻らない（出力を動かすには、また人が許す）。
9. 人が書いた「実験の届け」がそろい、時間を区切ったときだけ、ARM も AI に任せる形（全権の実験）に切り替えられる。時間が来たら止め、人が許す形に戻る。

## 5. 許した組と、端子の板の力で許し方を変える（案。2026-12-16）

試作ではまだ作っていない。決まりの形として公開する。

1. **許した組の外は箱が断る**：人は「この SUMI の組（例：最大 8 つ）を使ってよい」と一度許す。箱は組を SUMI と一緒にフラッシュに残す（各 SUMI の CRC の一覧）。組に無い SUMI を入れようとすると、PC がどう言っても箱（FPGA）が断る。判定は PC ではなく箱でするので、PC が乗っ取られても組の外には出られない。
2. **許す画面には、組の各 SUMI が動かす出力の一覧を出す**（名前ではなく出力を見て許す）。人が「触らない」と書いた口を使う SUMI は組に入れられない。
3. **端子の板の出せる力で、許し方を変える**：箱につなぐ端子の板（HOZO）に、種類を書いた名札（EEPROM）を置く。箱の中の表で、種類ごとに「軽い」「重い」を決める。線は名札の文字ではなく、その板が出せる力の上限で引く（例：5 V・合計 1 A 以下、ヒューズ付き、リレーや大電流の素子なし＝軽い）。
4. 軽い板のときだけ、許した組の中の SUMI へは、ARM したまま許し直しなしで替えてよい。重い板・名札が読めない板・表に無い板では、替えるたびに人が許す（迷ったら重い）。
5. 替えてよいのは、名札の種類が軽い・新しい SUMI の CRC が組の中・ARM の後に名札が一度も抜けていない、の全部がそろったときだけ。替えた瞬間、部品は始めの状態に戻る。
6. 最初の ARM と、電源の入れ直し・非常停止・見張り切れ・名札が読めないの後は、軽い板でもいつも人が許す。
7. 組の候補は番号で選べる。たとえば LED テープの光り方を何通りか組にしておき、USB でつないだ機械から番号だけを選ぶ。
8. 変形：軽い・重いを 2 段でなく何段にもする。力の上限の代わりに、出力の種類（電圧・電流・つながる機械）で分ける。名札に製造番号と照合の値を書き、合わない名札を記録に残す。

## 6. 変形（同じ考えの別の作り方）

次のどれに替えても、ここに書いた仕組みの一部として公開する。

- 部品の種類と数：タイマー（オンディレイ・オフディレイ・パルス）、比べる回路、加減算、シフトレジスタ、PWM の出口、AD の値としきい値、通信の口のフレームの合図、などを足す・減らす。数は 4・8・16 に限らない。
- 表の大きさと書き方：88 バイトに限らない。JSON・CBOR・ST（IEC 61131-3 の構造化テキスト）・FBD・ラダー・PLCopen XML から表に直す、表から書き出す。表の部品を IEC 61131-3 の標準の部品（R_TRIG・F_TRIG・CTU・RS など）に対応づける。
- 実装：FPGA・CPLD・マイコン（表を読んで回す小さな処理）・PLC・ASIC。
- 表を届ける線：PC と箱をじかにつなぐ USB・RS-485・RS-232 などのシリアルの線。
- AI：PC の上の AI アプリが使う大きな言語モデル（PC の中で動くものも含む）。道具の口は MCP に限らず、関数呼び出し・自前の手順でもよい。
- 許しの画面：PC の窓・箱の液晶とボタン・物理の鍵スイッチ・2 人の許し・時間を区切った許し。
- 表の名前・目的・説明を表に付け、人の画面と箱の画面（液晶・HDMI）に出す。
- 表を箱と PC に残し、箱ごとにどの表を読んでいるかを PC の画面で見る。表に版の番号と指紋（ハッシュ）を付ける。
- 同じ表の書き方で、田んぼの水の口（水位の入力・水門の開け閉め）・温室・苗・換気など、別の機械を動かす。

## 7. 元にした記録

- 書いた人の試作の記録（2026-12-13〜16）。試作の回路・PC の側の道具・検査がある。
