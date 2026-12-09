# Mealybug CGB モード測定 — 2026-12-09

リコの指示（2026-12-09 09:38 JST）で、Mealybug 24 本を CGB モードで取り直した。
GB Emulator Shootout（0.9.0 を目処）に出すための準備。

## 結論

| 測定 | 結果 |
|---|---|
| CGB モード vs DMG 期待画像 | **24/24 PASS（diff 0）** |
| CGB モード vs CGB 期待画像（CPU CGB C） | **4/20 PASS** |
| CGB モード vs CGB 期待画像（CPU CGB D） | **7/20 PASS** |
| CGB 期待画像なし（プレースホルダ） | 4 本（測定不能） |

- CGB モードの出力は、DMG モードの出力と**バイト単位で同一**だった。つまり今の MusashiGB は、DMG カートを CGB ハードウェアで動かしても（DMG 互換モード）、PPU タイミングは DMG とまったく同じになる。
- CGB 期待画像との差は、すべて「実機の CGB と DMG で結果が違うところ」と一致する。エミュレータが間違っているのではなく、**CGB ハードウェア特有の PPU 挙動をモデル化していない**のが原因。
- 実機 CGB 同士（C と D）でも 7 本で結果が違う。CGB に唯一の正解がないテストがある。

## 測定方法

- ツリー：`~/workspace/musashigb-ppu/`（PPU WIP、HEAD `623e664`）。`src/test/run_testrom.c` を `cc -O2 -o run run_testrom.c` でビルドし直して使用。
- 実行：`HARDWARE=6 ./run <rom> 600 out.ppm`（24 本）。`HARDWARE=6` は HW_CGB。
- **「CGB モード」の定義**：Mealybug の ROM は全て DMG ROM（ヘッダー `0x143 = 0x00`、確認済み）。ヘッダーは変えず、CGB ハードウェアで動かす＝**DMG 互換モード**。これが mattcurrie のリポジトリの CGB 期待画像の撮り方と同じ。ヘッダーを `0x80`（CGB 専用）に強制すると、CGB パレットが書き込まれず画面が真っ白／真っ黒になる（`src/core/gb.c` 4210〜4213 行のコメント通り）ので、やっていない。
- 比較：PPM を DMG パレット最近傍でシェード 0〜3 に変換し、ピクセル単位で比較。DMG 期待画像は `tests/shademaps/*.shade`。CGB 期待画像は `~/workspace/gb-from-scratch/reference/mealybug-tearoom-tests/expected/` の `CPU CGB C` / `CPU CGB D`（各 24 本＋ C のみ 7 本の `*2` 変種あり）。
- CGB 期待画像（P モード PNG）の色→シェード変換：白→0、緑 `(123,255,49)`→1、青 `(0,99,198)`→2、黒→3。スプライト色のピンク `(255,132,132)`→1、濃い赤 `(148,57,57)`→3 は、同じ位置の DMG シェードと照合して決めた（ピンクはシェード 1 が 639/643・641/641 など圧倒的多数、濃い赤はシェード 3 が 10/10）。

## 結果一覧（CGB モード）

diff は 23040 ピクセル中の不一致数。`emu-vs-DMG` は全て 0（表から省略）。

| テスト | vs CGB-C | vs CGB-D | C vs D（実機同士） |
|---|---:|---:|---:|
| m2_win_en_toggle | 0 PASS | 0 PASS | 0 |
| m3_bgp_change | 496 | 496 | 864 |
| m3_bgp_change_sprites | 328 | 388 | 716 |
| m3_lcdc_bg_en_change | 403 | 403 | 0 |
| m3_lcdc_bg_map_change | 384 | 384 | 0 |
| m3_lcdc_obj_en_change | 60 | 60 | 0 |
| m3_lcdc_obj_en_change_variant | 268 | 156 | 144 |
| m3_lcdc_obj_size_change | 35 | 35 | 0 |
| m3_lcdc_obj_size_change_scx | 90 | 90 | 0 |
| m3_lcdc_tile_sel_change | 564 | 564 | 0 |
| m3_lcdc_tile_sel_win_change | 830 | 830 | 0 |
| m3_lcdc_win_en_change_multiple | 0 PASS | 0 PASS | 0 |
| m3_lcdc_win_en_change_multiple_wx | 期待画像なし | 期待画像なし | — |
| m3_lcdc_win_map_change | 182 | 182 | 0 |
| m3_obp0_change | 42 | 0 PASS | 42 |
| m3_scx_high_5_bits | 65 | 65 | 0 |
| m3_scx_low_3_bits | 0 PASS | 0 PASS | 0 |
| m3_scy_change | 5284 | 9726 | 6217 |
| m3_window_timing | 138 | 0 PASS | 138 |
| m3_window_timing_wx_0 | 144 | 0 PASS | 144 |
| m3_wx_4_change | 期待画像なし | 期待画像なし | — |
| m3_wx_4_change_sprites | 0 PASS | 0 PASS | 0 |
| m3_wx_5_change | 期待画像なし | 期待画像なし | — |
| m3_wx_6_change | 期待画像なし | 期待画像なし | — |

- vs CGB-C：4/20、vs CGB-D：7/20。
- 4 本（`m3_lcdc_win_en_change_multiple_wx`、`m3_wx_4_change`、`m3_wx_5_change`、`m3_wx_6_change`）の CGB 期待画像は「Expected result not currently available. Pull requests welcome :)」のプレースホルダで、CGB 測定は不能。DMG では 24 本中この 4 本も PASS している。
- 実機 CGB-C と CGB-D が違うのは 7 本（`m3_bgp_change`、`m3_bgp_change_sprites`、`m3_lcdc_obj_en_change_variant`、`m3_obp0_change`、`m3_scy_change`、`m3_window_timing`、`m3_window_timing_wx_0`）。この 7 本は CGB でも機種（CPU リビジョン）で結果が変わる。エミュレータはこのうち D と 3 本（`m3_obp0_change`、`m3_window_timing`、`m3_window_timing_wx_0`）一致、C とは 0 本一致。

## DMG モードとの違いと原因

CGB モードの出力が DMG モードとバイト同一だった理由：PPU タイミングの分岐がすべて `g.cgb`（＝カートが CGB ゲームかどうか）で決まっていて、DMG カートでは `g.cgb == 0` のため DMG 側の分岐しか通らない。CGB ハードウェアかどうか（`hwSelect == HW_CGB`）は PPU タイミングに使われていない。

CGB 期待画像と違うテストの原因（`src/core/gb.c` の該当箇所つき）：

1. **スプライトフェッチ（OBJ 無効時）** — `mode3Dot` の `en = (g.lcdc & 2) || g.cgb`。実機 CGB は LCDC.1（OBJ 表示）が 0 でもスプライトフェッチを続けるが、互換モードでは `g.cgb == 0` のためフェッチせず、モード 3 が短くなる。該当：`m3_lcdc_obj_en_change`（60px）、`m3_lcdc_obj_en_change_variant`（268/156px）、`m3_lcdc_obj_size_change`（35px）、`m3_lcdc_obj_size_change_scx`（90px）。
2. **ウィンドウの DMG 限定グリッチ** — `!g.cgb` で gated された 3 か所。`WX == pos+6` でのウィンドウ開始、`winMode` 時の BG ピクセル挿入、ウィンドウ OFF 時の空白ピクセル挿入。実機 CGB にはない（または違う）挙動だが、互換モードでも適用されてしまう。該当：`m3_window_timing`（138/0px）、`m3_window_timing_wx_0`（144/0px）、`m3_lcdc_win_en_change_multiple` は PASS のため影響なし。
3. **ライン 0 のモード 3 開始ドット** — `m3dot = (ly == 0 && !g.cgb && !lcdOnFirst) ? 76 : 80`。DMG はライン 0 だけ 76 ドット、CGB は 80 ドット。互換モードでは 76 が使われる。
4. **OAM スキャン** — `ppuDot` の `if (g.ly < 144 && g.dot <= 80 && !g.cgb)`。CGB ハードウェアの OAM スキャンタイミングとは別経路。
5. **BGP 変更のタイミング** — `m3_bgp_change`（496px）、`m3_bgp_change_sprites`（328/388px）。CGB 互換モードでは BGP 書き込みがカラーパレット経由で反映されるため、FIFO 内のピクセルへの効き方が DMG と違う。`palGlitch` の扱いは DMG の証拠のみで作られている。
6. **SCY 変更** — `m3_scy_change`（5284/9726px、全体の 23%／42%）。スキャンライン途中の SCY 書き込みの効き方が CGB と DMG で大きく違う。ただし実機 C と D でも 6217px 違うため、CGB 側にも唯一の正解がない。
7. **BG フェッチャの途中変更** — `m3_lcdc_bg_en_change`（403px）、`m3_lcdc_bg_map_change`（384px）、`m3_lcdc_tile_sel_change`（564px）、`m3_lcdc_tile_sel_win_change`（830px）、`m3_lcdc_win_map_change`（182px）、`m3_scx_high_5_bits`（65px）。モード 3 途中のレジスタ変更に対するフェッチャの応答が CGB と DMG で数ドット違う。

## PPU 変更の影響

DMG モードの対照測定（同じ PPU ツリー、ヘッダー変更なし）も 24/24（diff 0）で、PPU WIP の変更による Mealybug の退行はない。CGB モードの PPM と DMG モードの PPM は 24 本すべて md5 一致。

## Shootout への載せ方

- DMG：Mealybug 24/24（従来通り）。
- CGB：**Mealybug 4/20（CPU CGB C）／7/20（CPU CGB D）、4 本は CGB 期待画像なし**、と書く。CGB 24/24 とは書けない。CGB モードの 24/24 は DMG 期待画像との比較であって、真の CGB 測定ではない。
- C と D で結果が違う 7 本があるため、CGB の数字は「どちらの実機と比べたか」を明記する必要がある。

## 次の作業（未着手）

- 互換モードの CGB PPU 差分を直すには、`g.cgb`（CGB ゲームかどうか）とは別に「CGB ハードウェアかどうか」のフラグを PPU タイミングに使う必要がある。上記 1〜4 はそのフラグで切り替えられる見込み。5〜7 は CGB 側のフェッチャ／パレットタイミングの調査が要る。
- `*2` 変種 7 本（`m3_lcdc_bg_en_change2` など）は CGB 専用の追加テストで、期待画像は `CPU CGB C` のみにある。今回の 24 本には含めていない。測るなら別途。
- `m3_scy_change` は実機 C と D でも大きく違うため、どちらに合わせるか決める必要がある。CGB-C に合わせるか CGB-D に合わせるか、リコの判断が要る。

## 測定の再現

```sh
cd ~/workspace/musashigb-ppu/src/test
cc -O2 -o run run_testrom.c
HARDWARE=6 ./run ~/workspace/.romdir/mealybug/<name>.gb 600 out.ppm
# PPM -> シェード変換と CGB 期待画像との比較は
# ~/workspace/.mealybug-cgb/cgb_compare2.py（色→シェード対応表つき）
```

PPM 出力は `~/workspace/.mealybug-cgb/ppm_cgb/`（CGB モード）と `~/workspace/.mealybug-cgb/ppm_dmg/`（DMG モード、対照）に残してある。

---

## 追記：scy_change の C/D 分岐 — 2026-12-09

リコの指示（2026-12-09 11:06 JST）で、まず scy_change から C/D 分岐を試した。

### 実施内容（`~/workspace/musashigb-ppu/src/core/gb.c` のみ、未コミット）

- 総合 PPU ドキュメントの裏付け：「DMG と CPU GBC C までは SCY は B・0・1 ステージで読む。CPU GBC D 以降は B ステージのみ」。B＝タイルマップ読み、0＝ビットプレーン 0、1＝ビットプレーン 1。
- `GBHardware` に `HW_CGB_C`（7）と `HW_CGB_D`（8）を追加。`cgbHw()`／`cgbHwSel()` を両方に一般化（`HW_CGB`（6）の挙動は不変）。`emu_set_option("hardware")` の範囲を 0..8 に。
- `cgbRevD()`（HW_CGB_D のとき真）を新設。B ステージ（マップ読みのアドレス形成時）に SCY を `g.frow`（従来未使用の構造体フィールド）へラッチし、D ではデータ読みの行計算にラッチ値を使い、C・DMG・HW_CGB では従来通りライブ値を使う。
- `SCY_CGB_DELAY` の既定値を 4→2 に変更。遅延の掃引結果（scy_change、23040px 中の不一致数）：

| 遅延 | HW_CGB_C（7）vs C / vs D | HW_CGB_D（8）vs C / vs D |
|---|---|---|
| 0 | 5284 / 9726 | 3422 / 2881 |
| 2 | **0 / 6217** | 6217 / **0** |
| 4 | 4852 / 2914 | 7905 / 1688 |
| 6 | 7204 / 987 | 11374 / 5157 |
| 8 | 7204 / 987 | 11374 / 5157 |

- 遅延 2 では C・D それぞれが自分のリビジョンと 0px で完全一致する。6217 は実機 C-vs-D の差分と完全一致（＝相手リビジョンとは実機同士の差だけ違う）。C・D で遅延を分ける必要はない（同じ 2 で両方通る）。

### 全体結果（600 フレーム、遅延 2）

| 測定 | 改善前 | 改善後 |
|---|---|---|
| HW_CGB（6）vs CGB-C | 7/20 | **8/20** |
| HW_CGB（6）vs CGB-D | 13/20 | **13/20** |
| HW_CGB_C（7）vs CGB-C | — | **8/20** |
| HW_CGB_D（8）vs CGB-D | — | **14/20** |
| DMG 24/24 | 24/24 | 24/24 維持 |

- 両方で FAIL のままは 6 本のみ：bg_map_change 192、obj_size_change 10、obj_size_change_scx 15、tile_sel_change 372、tile_sel_win_change 652、win_map_change 60（全て C・D とも同一差分）。改善前（遅延 4、ラッチなし）を同じバイナリ系列で測り直したところ C 7/20、D 13/20 だった（前回の報告の 6/20・12/20 は scx_high_5_bits の数え落とし）。今回の変更の正味の効果は scy_change 1 本のみで、ほかの全テストの差分は完全に同一。HW=8 の D 14/20 は scy_change 分の +1。
- PPM は `~/workspace/.mealybug-cgb/ppm_cgb/`（HW=6、更新済み）、`ppm_cgb_c/`（HW=7）、`ppm_cgb_d/`（HW=8）、`ppm_dmg_scy2/`（DMG 対照）に保存。

### 退行チェック（全て 0 回帰）

- DMG Mealybug：24/24。STD マニフェスト：**149/11/3**、CGB マニフェスト：**148/12/3**（PPU ベースラインと同一、GATE PASS）。Mooneye：**91/105**（ベースラインと同一）。Blargg 6/6、dmg-acid2 0px、cgb-acid2 はフレーム md5 一致。`go test -count=1 ./...`：ok。
- HW_CGB（6）・HW_CGB_C（7）の出力は同一（scy_change 含む全 24 本の PPM md5 一致を確認）。つまり汎用 CGB ハードウェアは SCY については C 寄りの挙動。HW_CGB（6）を D 寄りにするかは未決定（リコの判断が必要）。

### 残り 6 本は同じ C/D 分岐パターンで攻められるか

結論：**この 6 本は C/D 分岐では攻められない**。決め手は、6 本全てで C-vs-D＝0（C 期待画像と D 期待画像が同一）なこと。リビジョンで分岐させても、両リビジョンの期待画像が同じならスコアは動かない。必要なのはリビジョン共通の CGB 挙動モデル。

- **tile_sel_change（372）、tile_sel_win_change（652）**：TILE_SEL は 0・1 ステージで読む。CGB では TILE_SEL 変更とビットプレーン読み出しが同 T サイクルに重なると stale データ（直前に描いたスプライト／タイルのビットプレーンデータ、または中断された読み出しのデータ）が使われる。リセット時の扱いはリビジョンで違う（D 以外：タイル番号をデータに、D：ビットプレーン 0 のアドレスから読む）が、この 2 本のテストは C・D を区別しない（C-vs-D＝0）。直すには stale データの状態保持（直前のスプライト／タイルのビットプレーンデータ＋中断読み出しの追跡）と、同 T サイクル一致の検出が必要。SCY のラッチより複雑で、どの stale ソースが適用されるかはプローブでの切り分けが要る。直せれば C・D 両方同時に直る見込み。
- **bg_map_change（192）、win_map_change（60）**：マップ変更が CGB では約 2 タイル分遅れて効く。単なる書き込み遅延では直らない（前回の調査で D=2 は bg_map を 0 にするが obj_en・bg_en を壊す）。フェッチャのパイプライン段数の違いと思われ、直すにはマップアドレスのラッチ／変更のバッファリングをモデル化する必要がある。C・D 共通の話で、分岐は要らない。
- **obj_size_change（10）、obj_size_change_scx（15）**：スプライト右端の 1 ドット際。C・D 同一差分。スプライトフェッチ／マージの 1 ドット際のタイミングで、リビジョン共通。分岐は要らない。

### リコの注意への対応

- 分岐は SCY の 1 か所（`cgbRevD()`）だけに留めた。HW_CGB（6）の既存挙動は変えていない（C 寄りのまま）。
- C／D それぞれで Mealybug を回して確認する運用：HW=7（C）と HW=8（D）で全 24 本を回し、上記の通り両方の数字を出した。DMG 対照も 24/24。
- 「対応する」範囲の線引き：今回の分岐はドキュメントに明記された C/D 差（SCY の読みステージ）に限定した。残り 6 本はリビジョン差ではないため、分岐を増やさず共通モデルでの対応が筋。

---

## 追記：残り 6 本の共通 CGB モデル（フェッチャ LCDC シャドウ）— 2026-12-09

リコの指示（2026-12-09 11:23 JST）で、残り 6 本をリビジョン分岐なしの共通モデルで攻めた。ChatGPT からの調査方針（リコ経由、11:52 JST）も検証して使った：(1) tile_sel は stale データ保持条件と同 T サイクル競合の検出を分離、(2) map 系は書き込み遅延ではなく各フェッチ段階がどの時点のマップ値を参照するか追跡、(3) obj_size は右端 1 ドットのスプライト出力終了条件と SCX の影響を切り分け。リコの追加指示（11:52 JST）通り、修正前後の観測結果（フェッチ段階・T サイクル・ドット）を残す。

### 実施内容（`~/workspace/musashigb-ppu/src/core/gb.c` のみ、未コミット。分岐は増やしていない）

CGB ハードウェアではフェッチャが見る LCDC は、CPU が書いた値そのものではない。`ppuDot()` の末尾で LCDC を `g.lcdcPrev`（前ドットの終わり時点の値）へスナップショットし、フェッチャは次の 2 つの見え方だけを使う。DMG はライブ値のまま（変更なし）。

- `lcdcFetchB()`＝`lcdcPrev`（1 ドット遅延、両エッジ）：B ステージのマップ選択（ビット 3・6）とスプライトの高さ（ビット 2、`objRowAddr`）が使う。
- `lcdcFetchD()`＝`g.lcdc & g.lcdcPrev`（立ち上がりだけ 1 ドット遅延、立ち下がりは即時）：データステージの TILE_SEL（ビット 4、`fetchDataAddr`）が使う。
- 有効ビット（0・1・5）はライブ値のまま。`outputPixel`・`mode3Dot` のウィンドウ判定・スプライトトリガは触っていない。

### 観測結果（修正前→修正後。プローブはフレーム 5、log-dot＝書き込みが着地した後の `g.dot`）

ハンドラのパルス：set 着地 109、restore 着地 117（全ライン共通。ライン 0 のみ 4 ドット早い）。

**B ステージ（bg_map・win_map）の実効ウィンドウ（FORM ドット基準）＝[111,118]。** B110 OLD、B111 NEW、B118 NEW（ly=8 と ly=72 の両方）、B119 OLD。書き込みを一様に 1 ドット遅らせる（`LCDC_CGB_DELAY`=2 相当）のと同じ。`lcdcFetchB()` がこれを再現する。

**データステージ（tile_sel・tile_sel_win）の実効ウィンドウ＝[111,117]。** L/H FORM ドットで：110 OLD（ly=24 L、ly=40 H）、111 NEW（ly=16 L、ly=32 H）、117 NEW（ly=32 L）、118 OLD（ly=24 L、ly=40 H）。パルス幅 8 ドットが実効 7 ドットに 1 ドットだけ狭まる（set 側 +1、restore 側 +0）。一様な（サンプルオフセット、書き込み遅延）の組み合わせでは説明できない（幅が合わない）。`lcdcFetchD()`（`cur & prev`）がこれを再現する。ウィンドウフェッチでも同じ [111,117]（tile_sel_win：L/H FORM 110 が OLD、118 が OLD を確認）。

**一様遅延がダメな理由（`LCDC_CGB_DELAY` 掃引、HW=8）：** 遅延 2 は bg_map・win_map・obj_size_scx を 0 にするが、bg_en 0→452、obj_en 0→40、obj_en_change_variant vs D 0→40 に退行し、tile_sel 372→520 に悪化。遅延 3・4・5 は大幅悪化。BG/OBJ 有効ビットは遅延 1 の着地が要るが、マップ／タイル選択／サイズ系ビットは遅延 2 寄りの挙動を示す。ビット別・ステージ別の扱いが必要だった。

**obj_size_scx の切り分け：** 臨界フェッチは spr=13（X=32）、ly=68〜71。SPRLO@142・SPRHI@144、直前のトグルは 141（87→83、ビット 2 クリア）。`lcdcFetchB()`（遅延 2 相当）では SPRLO@142 が 87（8x16）を見て SPRHI@144 が 83（8x8）を見る混合になり、実機と一致して 0 PASS。`lcdcFetchD()` では SPRLO@142 が 83 を見て直らない。よってビット 2 は B 側（`lcdcFetchB()`）。

### 全体結果（600 フレーム、クリーンなバイナリで測り直し済み）

| テスト | 修正前（px） | 修正後（px） |
|---|---|---|
| bg_map_change | 192 | **0 PASS** |
| win_map_change | 60 | **0 PASS** |
| obj_size_change_scx | 15 | **0 PASS** |
| tile_sel_change | 372 | **8** |
| tile_sel_win_change | 652 | **8** |
| obj_size_change | 10 | 10 |

| 測定 | 修正前 | 修正後 |
|---|---|---|
| HW_CGB_C（7）vs CGB-C | 8/20 | **11/20** |
| HW_CGB_D（8）vs CGB-D | 14/20 | **17/20** |
| HW_CGB（6）vs CGB-C | 8/20 | **11/20** |
| HW_CGB（6）vs CGB-D | 13/20 | **16/20** |
| DMG 24/24 | 24/24 | 24/24 維持 |

- 残りは 3 本のみ（tile_sel 8、tile_sel_win 8、obj_size 10）。全て C・D 同一差分（C-vs-D＝0）のまま。分岐は SCY の 1 か所（`cgbRevD()`）だけで、増やしていない。
- PPM は `/tmp/ppm_cl7/`（HW=7）、`/tmp/ppm_cl8/`（HW=8）に保存（クリーンなバイナリ `run_clean` で測定）。シャドウ導入前後の PPM は、bg_map・tile_sel・obj_size の 3 本で md5 一致を確認したもの以外は上記の通り変化している。

### 退行チェック（全て 0 回帰）

- DMG Mealybug：24/24（vs DMG-blob）。STD マニフェスト：**149/11/3**、CGB マニフェスト：**148/12/3**（ベースラインと同一）。Mooneye：**91/105**（FAIL は既知の 11 本のみ：boot_div-A/S/cgb0/cgbABCDE、boot_div2-S、boot_regs-A、intr_2_mode0_timing_sprites、lcdon_timing-GS、lcdon_write_timing-GS、unused_hwio-C、vblank_stat_intr-C）。Blargg CPU 6/6、dmg-acid2 0px。`go test -count=1 ./...`：ok（`src/host`）。
- cgb-acid2：シャドウあり／なしの 2 本のバイナリでフレーム md5 が完全一致（`1fadaa8e20ded463faa5a859115e496c`）。シャドウによる変化なし。なお 12/08 のベースフレーム（`e92a903c…`）とは md5 が違うが、シャドウなしでも同じ値になるため、シャドウのせいではなくツリーに既に入っていた変更（SCY ほか）か測定条件の差。cgb-acid2 のフレーム自体はシャドウで変わっていない。
- プローブコード（`FETCH_PROBE`）は `gb.c` から完全に除去した。除去後にクリーンなバイナリ（`run_clean`）をビルドし直し、Mealybug 24 本と STD マニフェストを測り直して上記の数字を確認した（PPM md5 は除去前と一致）。

### 未解決：残り 3 本の観測記録（次への手がかり）

**tile_sel（8px）：y=128、x=16〜23、emu=2、CGB=3。** x=16 タイルの L FORM@110（B@108、H@112）が CGB では NEW（lo=$FF、アドレス $0000）を見るが、シャドウでは OLD（lo=$00、アドレス $1000）。同じ (B108, L110, H112) の ly=24 x=8 では CGB の L@110 は OLD。違い：ly=128 ではスプライト fetch（spr=16、X=16）の WAIT（sprW=6→3）がタイル fetch と重なっている（トリガは dot 107、`into`=0）。ly=24 ではスプライト fetch は 99〜101 で終わっている。`into`（トリガ時の fetch 進行度）だけでは説明できない（ly=64 と ly=72 は `into`=1 で同じだが結果が違う。下記）。

**tile_sel_win（8px）：y=64、x=8〜15、emu=0、CGB=2。** ウィンドウ x=8 タイルの H FORM@110（L@108）が CGB では NEW（hi=$FF、アドレス $0001）を見るが、シャドウでは OLD（hi=$00）。同じ (L108, H110) の ly=72・ly=88 では CGB の H@110 は OLD（シャドウ通り）。ly=64 と ly=72 の fetch 記録は FORM/READ ドット・LCDC 着地ドット・sprWait/sprFetch 値・SPRLO/SPRHI ドット（113/115）・タイル／マップアドレスまで同一で、違うのは `pos`（出力位置：0 vs 1）とスプライト X（8 vs 9）と winLine（64 vs 72）と PUSH ドット（124 vs 123）のみ。`pos` だけでも説明できない（ly=40 ウィンドウ x=0 は pos=0 で OLD、ly=128 BG は pos=8 で NEW）。スプライト fetch のトリガが現在のタイル fetch の B ステージ中に起きたかどうか（`into`≦1）も、ly=64（NEW）と ly=72（OLD）を分けられない。サブドット／T サイクル単位の相互作用と思われ、ドット単位のモデルでは捉えきれていない。例外処理で潰さず、共通モデルの解明を続ける。

**obj_size（10px）：y=4〜7、x=28〜31。** 臨界 fetch は spr=18（X=32、垂直反転 attr $40）。SPRLO@153 とトグル最終書き込み（83→87、ビット 2 セット）が同じドット 153 で重なる（同 T サイクル競合）。emu は SPRLO@153 が 8x8（row 3、lo=$F0）、SPRHI@155 が 8x16（row 11、hi=$95）の混合。DMG は両プレーン row 11。実機 CGB の lo バイトは **$F0（row 3）でも $FF（row 11）でもない**。画素から逆算した CGB の lo バイト：y=4 $F5、y=5 $F9、y=6 $FD、y=7 $F7。8x16 側の hi バイトは row 11 $95、row 10 $89、row 9 $9D、row 8 $F7。つまり **CGB の lo ＝（8x8 の lo $F0）OR（8x16 の hi）** が 4 ライン全てで成り立つ（$F0|$95=$F5、$F0|$89=$F9、$F0|$9D=$FD、$F0|$F7=$F7）。タイル $4C のどの行にも $F5/$F9/$FD は存在しないため、単なる行の取り違えではない。SPRLO とトグルの同ドット競合で、lo 読みが hi 読みのデータと wired-OR 的に混ざる stale データ現象と思われる。tile_sel ではこの OR は起きない（BG フェッチでは L/H が clean に分離する）ため、スプライト fetch 固有の現象。実装は見送った（1 テスト・10px のための特殊処理になるため）。同 T サイクル競合の検出と stale データ保持の分離はここが具体例になる。

---

## 追記：残り 3 本の観測からの調査（2026-12-09 12:32〜13:10 JST）

リコの指示「焦らず、観測から始める。説明できない PASS より、理由の分かる FAIL」および ChatGPT 経由の提案（WAIT の開始・終了とタイルフェッチの各ステージを同じ時間軸に記録する。重なった瞬間だけでなく、その直前にどのデータが保持されていたかも重要）に従い、残り 3 本を観測から調べた。**結論：3 本とも理由の分かる FAIL のまま。修正はなし。** フェッチ遅延仮説は反証され、リバート済み。obj_size の wired-OR は 4 ライン・両リビジョンで検証できたが、共通モデルにならないため実装は見送った。

### 実験 A′（fetch 遅延）— 失敗、リバート済み

仮説：スプライトがちょうど fetch 境界でトリガしたとき（`into`=0、sprWait=6）、最初の WAIT ドットでは BG/window fetch が進まず、fetch 全体が 1 ドット遅れる。そうすれば L/H FORM が 1 ドット後ろにずれ、シャドウの追いつき（dot 111）後に NEW を見る。

実装（`mode3Dot()` の sprWait 分岐、1 行）：`if (!(cgbHw() && was == 6)) fetchStep(...)`（`was` はデクリメント前の sprWait）。CGB 専用。

結果：**失敗。** tile_sel_change 8→**56px**、tile_sel_win_change 8→**56px**、scy_change HW=7 vs CGB-C 0→**51px（退行）**。HW=7 合計 C 11→10/20、D 16/20 不変。HW=8 は C 10/20、D 17/20 不変。

新しい差分画素：tile_sel は y=128 が直る代わりに **y=129〜135、x=16〜23 が emu=3・CGB=2 で壊れた**（修正前は emu=2・CGB=3 だった y=128 と逆方向）。tile_sel_win は y=65〜71、x=8〜15 が emu=2・CGB=0 で壊れた。scy_change の 51px は B ステージの SCY ラッチが 1 ドット遅れたため（遅延が B ステージまで及ぶことの証拠）。

解釈：1 ドットの fetch 遅延は「その行のそのタイルだけ」を直すのではなく、B ステージ（SCY ラッチ／マップアドレス）まで遅らせ、しかも遅れが後続の fetch にも波及する。**fetch 全体を遅らせるモデルは誤り。** この編集は本追記時点で完全にリバート済み（`git diff` に `was == 6` なし）。実験バイナリ `/tmp/run_expA1`、PPM `/tmp/ppm_expA1_7`・`/tmp/ppm_expA1_8`。

Option A（未実施）：`into`=0 のとき sprWait=7 にして最初の WAIT ドットをスキップし、fetch は 7 ドットの WAIT 内で完了させ、スプライト fetch を 1 ドット遅らせる案。A′ と同じく B ステージを遅らせるため同じ問題を抱える疑いが強く、A′ の失敗理由（7 行への波及）が解明されるまで試さない。

### tile_sel：ly=128 と ly=129 の全ログ diff — 違いは行だけ

ly=128（CGB は L を NEW で読む）と ly=129（CGB は L を OLD で読む）のプローブログ（frame 5）を全イベントで diff した。**ドット・タイミング・トリガ・書き込みは完全一致。** 違うのは 3 点のみ：

| 違い | ly=128 | ly=129 |
|---|---|---|
| タイル行（fetchY & 7） | row 0（L $1000／NEW $0000、H $1001／NEW $0001） | row 1（L $1002／NEW $0002、H $1003／NEW $0003） |
| スプライト行・lo バイト | spr=16 row 0、SPRLO $3C（addr $0190） | spr=16 row 1、SPRLO $42（addr $0192） |
| sprCur（行頭の残り値） | 15（ly=127 の最後のスプライト） | 16（ly=128 の spr=16） |

VRAM の内容：タイル $00 は $8000 側（NEW）が全行 lo=$FF・hi=$FF、$9000 側（OLD）が全行 lo=$00・hi=$00。つまり OLD は常に $00、NEW は常に $FF で、**行が違っても OLD/NEW のバイト値は同じ**。したがって「行が違うからバイトが違う」では説明できない。fetch タイミングだけに依存するモデルは ly=128 と ly=129 を区別できず、**fetch 遅延系の仮説はここで完全に反証される**。

### 総合ドキュメントの stale-data 規則 — 3 つとも反証

`the-comprehensive-game-boy-ppu-documentation.md` の TILE_SEL 節（「同じ T サイクルで TILE_SEL をセットすると stale データを使う」）の 3 候補を、プローブで確認した：

1. **直前に描いたスプライトの bitplane 1 データ**：ly=127・ly=23・ly=63・ly=71 の最後のスプライト fetch の hi バイトは全て **$00**（SPRHI val=00）。ly=128・ly=64 が必要とする $FF ではない。**反証。**
2. **直前に描いたタイルの bitplane 1 データ**：L READ@111 直前に push されたタイル（x=0〜7・x=8〜15）の fhi は全て **$00**。**反証。**
3. **前行の pixel 159/160 時に進行中だった読み出し**：ly=127・ly=63 の行末フェッチ（dot 235〜269）のタイルデータは全て **$00**（最後のタイルの lo/hi とも $00）。**反証。**

さらに、スプライトの hi は tile $19 の全行で $00（"(r)" ロゴは lo のみの 1 プレーン絵）のため、スプライト由来の $FF はどこにも存在しない。VRAM 中の $FF はタイル $00 の $8000 側 16 バイトだけで、ly=128 の CGB lo=$FF は「NEW のアドレス $0000 を読んだ」以外に説明がつかない。**だが ly=129 では同じ条件で OLD を読む。** この矛盾が未解決の核心。

### 経験的な識別子（メカニズム不明）

5 つの観測点をすべて満たす識別子は **`into`=0 かつ行=0 → NEW、それ以外 → OLD**：

| ケース | into | 行 | CGB |
|---|---|---|---|
| tile_sel ly=128 | 0 | BG row 0／スプライト row 0 | NEW |
| tile_sel_win ly=64 | 0 | row 0 | NEW |
| tile_sel ly=129〜135 | 0 | row 1〜7 | OLD |
| tile_sel_win ly=72 | 1 | row 0 | OLD |
| tile_sel ly=24 | 3 | row 0 | OLD |

ただし「行が 0 だと NEW」という条件にハードウェア的な説明がつかない（BG 行かスプライト行かも区別できない。両者はこの 5 点では常に一致する）。**経験則の当てはめに過ぎず、共通モデルではないため実装しない。** これを条件分岐として入れることは、1 テストのための特殊処理になる。

なお tile_sel_win の ly=64 と ly=72 は、スプライトが別物（spr=8・X=8 と spr=9・X=9）で両方とも tile $19 row 0（SPRLO addr $0190、val $3C）であり、スプライト初行仮説だけでは区別できない。区別できるのは `into`（0 vs 1）のみ。

### obj_size：wired-OR を両リビジョンで厳密に検証 — 実装は見送り

CGB-C／CGB-D の期待画像とエミュレータ PPM をシェードマップで比較し、差分 10px が **C・D で座標・シェードとも完全同一**であることを確認（y=4〜7、x=28〜31、emu=2・CGB=3）。スプライト spr=18 は OAM X=32 → 画面 x=24〜31 を覆う。画素から逆算した CGB の lo バイト：

| ly | emu lo（8x8） | emu hi（8x16、SPRHI） | CGB lo（画素から） | OR |
|---|---|---|---|---|
| 4 | $F0 | $95 | $F5 | $F0\|$95=$F5 |
| 5 | $F0 | $89 | $F9 | $F0\|$89=$F9 |
| 6 | $F0 | $9D | $FD | $F0\|$9D=$FD |
| 7 | $F0 | $F7 | $F7 | $F0\|$F7=$F7 |

hi バイトは CGB でも emu と同一（変化なし）。**lo ＝（8x8 の lo）OR（8x16 の hi）が 4 ライン・両リビジョンで成り立つ。** 競合は SPRLO@153 とトグル最終書き込み（83→87）の同ドット（同 T サイクル）。

ただし実装は見送る。理由：

- OR の第 2 項が「8x16 の **hi**」である理由が不明。lo 読みなのに、なぜ新しい lo（$FF）ではなく新しい hi（$95）が混ざるのか、メカニズムの説明がつかない（hi 読みは 2 ドット後＝未来のバイトであり、因果関係が逆に見える）。
- tile_sel には同じ OR が適用できない（tile_sel の書き込みと読み出しは同ドットではなく、OR を当てはめると ly=129 まで NEW になってしまう）。したがって tile_sel と obj_size に共通のモデルはなく、obj_size だけの OR 規則は 1 テストのための特殊処理になる。
- 総合ドキュメントの TILE_SEL 規則は「stale データ」であって「OR」ではない。obj_size の OR はドキュメントにない挙動で、実機での追加実験なしに一般化できない。

観測記録として残し、実機で OBJ_SIZE 以外のビット（TILE_SEL 等）の同ドット競合を調べられる機会があれば、そのときに共通モデルを再検討する。

### リバート後のベースライン再確認（2026-12-09 13:00 JST、クリーンなバイナリ `/tmp/run_cur2`）

- Mealybug CGB：HW=7 → **C 11/20、D 16/20**。HW=8 → **C 10/20、D 17/20**。HW=6 は未再測（変更なしのため）。残り 3 本の差分は変更前と同一（tile_sel 8/8、tile_sel_win 8/8、obj_size 10/10）。
- Mealybug DMG：**24/24 PASS**（`.shade` 比較、24 本全て diff=0）。
- STD マニフェスト：**149/11/3**。CGB マニフェスト：**148/12/3**。Mooneye **91/105**（FAIL は既知の 11 本：boot_div-A/S/cgb0/cgbABCDE、boot_div2-S、boot_regs-A、intr_2_mode0_timing_sprites、lcdon_timing-GS、lcdon_write_timing-GS、unused_hwio-C、vblank_stat_intr-C）。Blargg CPU 6/6（cpu_instrs、instr_timing、mem_timing、mem_timing-2、halt_bug、interrupt_time）。dmg-acid2 0px（STD・CGB 両マニフェストで PASS）。
- **退行 0。** A′ のリバートでベースラインに完全に戻った。`go test` は本セッションでは未実施（gb.c の変更はリバートのみで、FETCH_PROBE はクリーンビルドではコンパイルされない）。

### 作業物

- プローブログ保存：`~/workspace/.mealybug-cgb/remaining3_2026-12-09/`（fp_ts127・fp_ts128・fp_ts129・fp_ts23・fp_tsw63・fp_tsw71・fp_tsw64c・fp_tsw72c・fp_ts127b・fp_tsw63b・tile_sel_hw7.ppm）。
- 実験記録：本追記の A′ 節。`~/workspace/musashigb-ppu/src/core/gb.c` には `#ifdef FETCH_PROBE` のプローブコードが残っている（クリーンビルドではコンパイルされない）。リリース前には除去すること。
- 残り 3 本の現状：**tile_sel_change 8px、tile_sel_win_change 8px、obj_size_change 10px、すべて理由の分かる FAIL**。CGB-C 11/20、CGB-D 17/20、DMG 24/24 が現時点の到達点。
