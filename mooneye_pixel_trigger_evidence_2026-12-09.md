# #38 画素トリガ：最初の画素出力と終了ゲートの根拠調査

- 日付：2026-12-09
- 対象：MusashiGB PPU WIP（`~/workspace/musashigb-ppu/`、Mooneye 97/105、STD 154/6/3、CGB 153/7/3）
- 前提：`~/workspace/mooneye_pixel_trigger_2026-12-09.md`（6 ドット＝画素遅延＋終了ゲート）、`~/workspace/mooneye_sameboy_build_2026-12-09.md`、`~/workspace/mooneye_sameboy_2026-12-09.md`、`~/workspace/mealybug_cgb_2026-12-09.md`
- **実装は変更していない。測定・観測・資料調査のみ。ツリーに変更なし。**

## 結論（先に）

1. **最初の画素出力**：実機資料（Pan Docs）と 2 つの独立した実装（SameBoy、feather-gb）が一致する。最初の可視画素は **STAT でモード 3 が見え始めてから 13 ドット後**に出る。MusashiGB は **18 ドット後**（内部モード 3 開始からは 19 ドット後）で、**5〜6 ドット遅い**。遅れのありかは FDELAY（モード 3 開始から 5 ドット、フェッチ開始を遅らせる）と、破棄タイルをモード 3 開始後に実フェッチで取る点。実機モデル（feather-gb の観測表）ではパイプラインはドット 78、ジャンクフェッチはドット 80〜85 と、モード 2→3 の遷移にまたがって始まる。
2. **終了ゲート**：実機資料と 2 実装が一致する。**モード 3 は最後の画素（159）と同時に（1 ドット以内の差で）終わる。モード 0 では画素は出ない。** MusashiGB は `lx>=154` でモード 3 を終え、残り 6 画素をモード 0 で出す。これは Pan Docs のモード表（モード 0＝「スキャンラインの終わりまで待つ」）と 172＝12＋160 の分解に反する。ただしこのずれは STAT ベースのテスト（Mooneye）と画像比較（Mealybug）には見えない。#38 でだけ、最後のスプライトフェッチの切り捨てとして現れる。
3. **Mealybug CGB との照合**：残り 3 本（tile_sel 8px、tile_sel_win 8px、obj_size 10px）のうち、**tile_sel／tile_sel_win は画素遅延・終了ゲートと無関係**（フェッチ段階の stale データ／同 T サイクル競合という別メカニズムで、ドット・タイミングが同一の 2 行で結果が違うため定数オフセットでは説明できない）。**obj_size だけがトリガ時刻経由で画素遅延と関係する可能性がある**が、wired-OR のメカニズム自体が未確定で因果関係も逆に見える（OR の第 2 項は 2 ドット後に読む hi バイト）ため、肯定も否定もできない。終了ゲートは 3 本とも無関係（差分はすべて画面中央、x=8〜31 で、ライン末尾ではない）。
4. **限界**：実機はない。Pan Docs の「12 ドット」は長さの内訳（172−160）であって最初の画素の直接測定ではない。SameBoy 自身が実機と 1 ドットずれている可能性は残る。obj_size の OR は未確定。

## 0. 基準と数え方（先に固定する）

ドットの数え方は資料ごとに違う。比較はすべて「STAT でモード 3 が見え始めたドット」を起点（t=0）にそろえた。L=172（スプライトなしのモード 3 長）は SameBoy・MusashiGB・feather-gb・Pan Docs・Mooneye のすべてで一致するアンカーで、この起点の取り方を正当化する。

- Pan Docs：モード 2 は 80 ドット、モード 3 はドット 80 から。STAT の表示は内部より 1 ドット遅れることがある（feather-gb 表：ドット 0 でモード 2 割り込み、ドット 1 で STAT モード 2、ドット 81 で STAT モード 3）。
- SameBoy：`cycles_for_line` は STAT 遷移で 84（`MODE2_LENGTH+4`、display.c:1849）。ループ開始は 89（t=5）。
- MusashiGB：内部モード 3 開始はドット 80、STAT 表示は 1 ドット遅れてドット 81（`regModeDelay`）。
- feather-gb：ドット 0＝LY 変化。STAT モード 3 はドット 81。

## 1. 最初の画素出力タイミングの根拠

### 1.1 Pan Docs（実機資料の一次ソース）

ローカルコピー：`~/workspace/gb-from-scratch/reference/pandocs-master/src/`。オンライン版も同一内容（https://gbdev.io/pandocs/Rendering.html）。

- `Rendering.md:45`：「During Mode 3, by default the PPU outputs one pixel to the screen per dot, from left to right; the screen is 160 pixels wide, so the minimum Mode 3 length is 160 + 12 = 172 dots.」
- `Rendering.md` 脚注 `[^first12]`：「The 12 extra dots of penalty come from two tile fetches at the beginning of Mode 3. One is the first tile in the scanline (the one that gets shifted by `SCX` % 8 pixels), the other is simply discarded.」
- `Rendering.md:52`（スクロールのペナルティ）：「At the very beginning of Mode 3, rendering is paused for `SCX` % 8 dots while the same number of pixels are discarded from the leftmost tile.」—— 破棄されるのは SCX%8 画素であって、最初のタイル 8 画素全部ではない。SCX=0 なら破棄は 0。
- `pixel_fifo.md`（Mode 3 Operation 節）：「At the beginning of mode 3 both the background and OAM FIFOs are cleared.」—— ハードウェアの FIFO はモード 3 開始時に**空**。SameBoy のジャンク先入れはハードウェアの状態ではなくモデリングの工夫。
- `pixel_fifo.md`（フェッチャ）：最初の 4 ステップは各 2 ドット、5 番目の Push は FIFO が空になるまで毎ドット試みる。FIFO には常に 8 画素以上あることが保証される。

読み取り：モード 3 の 172 ドットは「160 画素＋12 ドットのオーバーヘッド」。12 ドットはモード 3 開始時の 2 回のタイルフェッチ（可視の最初のタイル＋破棄する 1 回分）。「12」は長さの内訳（172−160）であって、最初の画素のドットを直接測った数字ではない。ただし 12 ドットがモード 3 の「最初」に来て、その後に 160 画素が 1 ドットずつ出るという構造は、最初の画素がモード 3 開始から 12〜13 ドット後であることを示す（1 ドットの幅は Push ドット／STAT 表示遅れの数え方の違い）。

### 1.2 SameBoy v1.0.5（実装の証拠、Mooneye 105/105）

ローカルクローン：`/tmp/sameboy/`（commit `ea667ad`）。注意：この作業コピーには前セッションのプローブ行（`m3l_log`、`m3p_log` 等）が入っている。以下の引用は上流のコード。

- `Core/display.c:1881-1884`（`mode_3_start`）：`fifo_clear(&gb->bg_fifo); fifo_clear(&gb->oam_fifo); /* Fill the FIFO with 8 pixels of "junk", it's going to be dropped anyway. */ fifo_push_bg_row(&gb->bg_fifo, 0, 0, 0, false, false);`—— FIFO を空にしてからジャンク 8 画素を先入れする。ジャンクは捨てられる前提。
- `Core/display.c:1849`：`gb->cycles_for_line = MODE2_LENGTH + 4;`（84）で STAT をモード 3 にする。`Core/display.c:183`：`#define MODE2_LENGTH (80)`。
- `Core/display.c:1863-1868`：STAT 遷移の後に `cycles_for_line += 3`、`+= 2`（計 5 ドット）してから `mode_3_start`（c=89）。
- 測定値（`mooneye_pixel_trigger_2026-12-09.md`）：画素 0 は t=13（t=0 は STAT 遷移）。内訳はジャンク排出 t=5〜12（8 画素）と最初の実フェッチ完了 t=12〜13。

読み取り：SameBoy のジャンク先入れは、破棄タイルの 8 画素を「フェッチなしで」用意し、最初の可視タイルのフェッチと並行して捨てる仕組み。Pan Docs の「2 回のフェッチのうち 1 回は破棄」と同じ構造を、フェッチ 1 回分のコストを省略して再現している。結果として画素 0 は STAT+13。

### 1.3 feather-gb（第 3 の独立した実装、DMG 実機観測を文書化）

`docs/dmg-timing.md`（https://github.com/vojty/feather-gb/blob/5db57f03/docs/dmg-timing.md）。冒頭に「Observed DMG behaviour modelled by feather-gb.」とあり、参照は SameBoy と docboy。DeepWiki の要約ページも同一内容。

ライン表（ドット 0＝LY 変化）：

| ドット | 出来事 |
|---|---|
| 0 | LY 変化。STAT はモード 0。モード 2 割り込み発火（STAT がモード 2 を示す 1 ドット前） |
| 1 | STAT モード 2 |
| 77 | VRAM 読みブロック |
| 81 | STAT モード 3 |
| モード 3 終了 | STAT モード 0。モード 0 割り込みは 1 ドット後に発火 |

画素転送表（スプライトなし、SCX%8=0）：

| ドット | 出来事 |
|---|---|
| 78 | パイプライン開始 |
| 80〜85 | ジャンクタイルのフェッチ |
| 86 | ジャンクタイルを BG FIFO にプッシュ |
| 86〜93 | LX 0〜7：ジャンク画素を描かずにシフトアウト。その間にタイル 0 をフェッチ |
| 94 | タイル 0 をプッシュ、LX 8 が最初の可視画素（x = LX − 8） |

読み取り：最初の可視画素はドット 94、STAT モード 3（ドット 81）から **+13 ドット**。SameBoy の測定値（STAT+13）と一致する。重要なのは 2 点。(a) ジャンクフェッチはドット 80〜85 で、**STAT モード 3（ドット 81）にまたがって始まる**。パイプライン開始はドット 78 で、モード 2 の末尾から始まっている。(b) ジャンク画素の排出（86〜93）はタイル 0 のフェッチと並行する。破棄はフェッチの「後」ではなく「並行」。

### 1.4 MusashiGB（PPU ツリー、測定値）

`~/workspace/musashigb-ppu/src/core/gb.c`：

- `mode3Start()`（gb.c:2095 付近）：`g.fdelay = FDELAY; /* dummy first fetch + LCD output latency */`、`g.scrollPhase = 1; g.dcount = 0; g.drop8 = 0; g.firstFetch = 1;`
- `outputPixel()`（gb.c:2255 付近）：`scrollPhase` 中は `(dcount & 7) != (scx & 7)` の間だけ画素を捨て、一致したドットで `scrollPhase = 0; drop8 = 7` とし、その画素も捨てる。続いて `drop8` が 7 画素捨てる。コメント：「The first tile is fetched twice. Its pixels are shifted out and dropped: first the fine-scroll pixels (drop counter compared with SCX & 7 live), then 8 more.」—— SCX=0 では計 8 画素（整列 1＋drop8 7）を捨てる。
- 測定値（`mooneye_pixel_trigger_2026-12-09.md`）：画素 0 はドット 99。内部モード 3 開始（ドット 80）から **t=19**、STAT 表示（ドット 81）から **+18**。内訳は FDELAY t=1〜5、フェッチ t=6〜11（プッシュ t=11）、ドロップ t=11〜18、画素 0 t=19。

### 1.5 比較と診断

| 実装／資料 | 最初の可視画素（STAT モード 3 から） | 備考 |
|---|---|---|
| Pan Docs（172−160 の内訳） | 12〜13 ドット後（推定、1 ドットの数え方の幅あり） | 2 回のフェッチが最初に来る |
| SameBoy（測定） | **+13** | ジャンク先入れ（フェッチなし）、排出と実フェッチが並行 |
| feather-gb（観測表） | **+13**（ドット 94−81） | ジャンクフェッチはドット 80〜85、遷移にまたがる |
| MusashiGB（測定） | **+18**（内部開始からは +19） | FDELAY 5＋実フェッチで破棄タイルを取ってから排出 |

MusashiGB が 5〜6 ドット遅い理由は 2 つに分解できる。

1. **フェッチ開始が遅い**。feather-gb はパイプラインをドット 78（STAT モード 3 の 3 ドット前）から、ジャンクフェッチをドット 80（STAT の 1 ドット前）から始める。SameBoy はループ開始（STAT+5）と同時にジャンクをすでに入れた状態で実フェッチを始める。MusashiGB は FDELAY 5 ドットの後に初めてフェッチを始める（STAT+5、ドット 86）。
2. **破棄タイルを実フェッチで取る**。SameBoy はジャンクを先入れ（0 ドット）、feather-gb はジャンクフェッチを遷移前に始める。MusashiGB は破棄タイルをモード 3 開始後の実フェッチ（6 ドット）で取り、その画素をプッシュしてから 8 ドットかけて捨てる。Pan Docs の「破棄するフェッチ」は実在するが、feather-gb の表ではそのフェッチはモード 2 の末尾から始まっており、モード 3 の可視画素を遅らせない。

言い換えると、MusashiGB のモデルは「破棄タイルのフェッチ＋排出をモード 3 開始後に直列で行う」のに対し、実機モデル（feather-gb の観測表）は「破棄タイルのフェッチをモード 2→3 の遷移にまたがらせ、排出を可視タイルのフェッチと並行させる」。この構造の違いが +6 ドットの大半を説明する。ただし「FDELAY を削るだけ」では直らないことは既に実証済み（画素遅延だけ −6 するとケース 32 が 234→228 に壊れる。`mooneye_pixel_trigger_2026-12-09.md`）。パイプライン開始と終了ゲートは一緒に変える必要がある（§2、§5）。

## 2. 終了ゲートの根拠

### 2.1 Pan Docs（実機資料）

- `Rendering.md:39` モード表：モード 3 は「Sending pixels to the LCD」（172〜289 ドット）、モード 0 は「Waiting until the end of the scanline」（376 − モード 3 の長さ）。モード 0 に「画素を送る」は含まれない。
- `STAT.md:5`：「On each dot during mode 3, either the PPU outputs a pixel or the fetcher is stalling the FIFOs.」—— モード 3 の各ドットは画素出力かフェッチャのストールのどちらか。モード 3 のドットは画素転送のドットで尽きる。
- 最小 172＝12＋160：160 画素すべてがモード 3 の中に出る。最後の画素は t=171 に出て、モード 3 は t=172 に終わる。6 画素がモード 0 にはみ出す余地はない（はみ出せば最小は 166 になる）。

### 2.2 feather-gb（観測表）

- `docs/dmg-timing.md` ライン表：「mode 3 end | STAT mode 0. Mode 0 interrupt fires 1 dot later」—— STAT モード 0 への遷移がモード 3 の終わり。モード 0 割り込みはその 1 ドット後。
- 画素転送表からの計算：最初の可視画素はドット 94、最後の画素（x=159）はドット 94＋159＝253。STAT モード 0 はドット 253。モード 3 長は 253−81＝172。**最後の画素のドットと STAT モード 0 の遷移は同じドット**（1 ドット以内の差）。

### 2.3 SameBoy（実装）

- `Core/display.c:2088`：`if (gb->position_in_line == 160) break;`—— モード 3 のループは 160 画素目が出た瞬間に抜ける。最終画素出力とモード 3 終了は同時（`mooneye_pixel_trigger_2026-12-09.md` の E4＝E6）。
- モード 3 終了後、`skip_slow_mode_3` で HBlank 処理に進み、STAT はモード 0 になる。画素出力はモード 3 の中だけで完結する。

### 2.4 Mooneye テストは何を測っているか（テストソース）

`~/workspace/gb-from-scratch/reference/mooneye-test-suite-main/acceptance/ppu/intr_2_mode0_timing_sprites.s`：

- テストは STAT モード 2 割り込みを有効にし（`ld a, %00100000; ldh (<STAT), a`）、`ei; halt` で待つ。割り込みハンドラは `add sp,+2; ret` で NOP スライド領域に戻る。
- その後ポーリングループ（`inc b; ldh a, (<STAT); and $03; jr nz, -`）で STAT がモード 0 になるのを数える。ラウンド A は b==1、ラウンド B は b==2 を期待する。2 ラウンドの NOP 領域の長さが 1 M サイクル（4 ドット）違うため、STAT モード 0 遷移を 4 ドットの窓（`171+4N < L ≤ 175+4N`）で挟む。
- **このテストは画素出力を直接見ていない。見ているのは STAT のモード 0 遷移だけ。** 画素の時間軸は、172 という最小値とフェッチャモデルを通して間接的にしか縛られない。だから MusashiGB の「モード 0 での画素出力」が Mooneye に見えない。

### 2.5 MusashiGB の終了ゲート（PPU ツリー）

`~/workspace/musashigb-ppu/src/core/gb.c`（`ppuDot()`）：

- モード 3→0 の条件：`g.lx >= 160 - MODE0_EARLY`（MODE0_EARLY=6、つまり lx>=154）かつ `!spritePending()` かつ `!objFetching()` のとき `ppuSetMode(0)`。スプライトなしのラインではドット 252（t=172、L=172）でモード 3 を終える。
- その後の継続出力：`else if (g.mode == 0 && g.lx < 160) { mode3Dot(); /* LCD output lags the mode 3 -> 0 transition */ }`—— モード 0 になっても lx<160 の間は画素を出し続ける。スプライトなしのラインでは画素 154〜159（6 画素）がモード 0 のドット 252〜257 で出る。

読み取り：MusashiGB の STAT 遷移のドット自体は正しい（L=172）。間違っているのは画素出力の終わりの位置で、**STAT がモード 0 になった後に 6 画素が出る**。これは §2.1〜2.3 の実機モデルに反する。ただしこのずれは STAT テストにも画像比較にも見えない（画素は最終的には正しい位置に出る）。#38 でだけ、最後のスプライトフェッチがゲートで 3 ドット切り捨てられる形で現れる（L=235、1 ドット不足）。

補足：Mooneye の合格窓自体が実機の証拠でもある。テストは実機に対して書かれており、スプライトなしの窓は L=172 を中心にする。もし実機が 6 画素をモード 0 にはみ出していたら、実機の STAT 遷移は L≈166 付近になり、窓はそこを中心にするはず。窓が 172 を中心にしていることは、実機のモード 3 に 160 画素すべてが収まることの間接的な証拠。

## 3. Mealybug CGB との照合

現状：CGB-C 11/20、CGB-D 17/20、DMG 24/24。残り 3 本は tile_sel_change（8px）、tile_sel_win_change（8px）、obj_size_change（10px）。すべて C・D 同一差分（C-vs-D＝0）。出典は `~/workspace/mealybug_cgb_2026-12-09.md` の残り 3 本の調査（§「残り 6 本の共通 CGB モデル」以降、A′ 実験、ly=128/129 全ログ diff、wired-OR 検証）。

### 3.1 tile_sel_change（8px、y=128、x=16〜23）—— 画素遅延・終了ゲートと無関係

- 内容：TILE_SEL の変更とビットプレーン読み出しが同 T サイクルに重なると stale データが使われる。x=16 タイルの L FORM@110 が、CGB では NEW（lo=$FF、アドレス $0000）を見るが、シャドウでは OLD（lo=$00、アドレス $1000）を見る。
- 決め手：**ly=128（NEW）と ly=129（OLD）はドット・タイミング・トリガ・書き込みが完全一致**。違うのは行（row 0 vs row 1）と `sprCur`（行頭の残り値 15 vs 16）のみ。画素遅延は画素時間軸全体の定数オフセットなので、タイミングが同一の 2 行を区別できない。フェッチ遅延系の仮説はここで完全に反証されている（A′ 実験：フェッチを遅らせると 8→56px に悪化し、scy_change に 51px の退行）。
- トリガ位相 `into` は重なりに絡む（ly=128 ではスプライト fetch の WAIT がタイル fetch と重なる、トリガはドット 107、`into`=0）が、`into` だけでは説明できない（ly=64 と ly=72 は `into`=1 で同じだが結果が違う）。差分の核心は stale データの保持状態であって、出力タイミングではない。
- 終了ゲート：差分は x=16〜23 の画面中央。ゲートが効くのは lx>=154 のライン末尾だけ。無関係。

### 3.2 tile_sel_win_change（8px、y=64、x=8〜15）—— 画素遅延・終了ゲートと無関係

- 内容：ウィンドウフェッチでの同じ stale データ現象。ウィンドウ x=8 タイルの H FORM@110 が、CGB では NEW（hi=$FF、アドレス $0001）を見るが、シャドウでは OLD（hi=$00）を見る。
- 決め手：**ly=64（NEW）と ly=72（OLD）はフェッチ記録（FORM/READ ドット・LCDC 着地ドット・sprWait/sprFetch 値・SPRLO/SPRHI ドット 113/115・タイル／マップアドレス）が同一**。違うのは `pos`（出力位置 0 vs 1）、スプライト X（8 vs 9）、winLine、PUSH ドット（124 vs 123）のみ。報告書の結論：「サブドット／T サイクル単位の相互作用と思われ、ドット単位のモデルでは捉えきれていない」。ドット単位の定数オフセット（画素遅延）では説明できない。
- 終了ゲート：差分は x=8〜15 の画面左端。無関係。

### 3.3 obj_size_change（10px、y=4〜7、x=28〜31）—— 画素遅延と関係する可能性がある唯一のケース（ただし未確定）

- 内容：スプライト spr=18（X=32、垂直反転 attr $40）のフェッチ。SPRLO@153 とトグル最終書き込み（83→87、ビット 2 セット）が同じドット 153 で重なる（同 T サイクル競合）。emu は SPRLO@153 が 8x8（row 3、lo=$F0）、SPRHI@155 が 8x16（row 11、hi=$95）の混合。実機 CGB の lo バイトは $F0 でも $FF でもなく、画素から逆算すると y=4 $F5、y=5 $F9、y=6 $FD、y=7 $F7。**CGB の lo ＝（8x8 の lo $F0）OR（8x16 の hi）** が 4 ライン・両リビジョンで成り立つ（$F0|$95=$F5、$F0|$89=$F9、$F0|$9D=$FD、$F0|$F7=$F7）。タイル $4C のどの行にも $F5/$F9/$FD は存在しないため、単なる行の取り違えではない。
- 書き込みのアンカー：テストソース（`~/workspace/gb-from-scratch/reference/mealybug-tearoom-tests/src/ppu/m3_lcdc_obj_size_change.asm`）は、STAT モード 2 割り込みでハンドラ（`lcdc_handler`）に入り、割り込みディスパッチ 32 サイクル＋NOP 14 個の後に LCDC を $83→$87→$83→$87 とトグルする。**書き込みはモード 2 割り込み（ライン開始）に固定されており、画素出力には依存しない。** したがって書き込みのドット（153）は、実機でも MusashiGB でも同じはず（割り込みタイミングは Mooneye で検証済み）。
- 読み出しのアンカー：SPRLO@153 はスプライトのトリガ（出力位置ベース）＋フェッチキューで決まる。MusashiGB の出力が 6 ドット遅いなら、トリガも 6 ドット遅く、読み出しも（キューが同じなら）6 ドット遅い。実機の読み出しがドット 147 なら、書き込み（153）とは重ならず、OR は起きないはず。ところが実機の期待画像には OR がある。
- ただし、この緊張は OR のメカニズムが未確定であるため決着しない。報告書が指摘する通り、OR の第 2 項は **2 ドット後に読む hi バイト（SPRHI@155）** であって、「lo 読みなのに、なぜ新しい lo（$FF）ではなく新しい hi（$95）が混ざるのか、メカニズムの説明がつかない（hi 読みは 2 ドット後＝未来のバイトであり、因果関係が逆に見える）」。同ドット競合がメカニズムだと確定していない以上、「6 ドットずれれば OR が消える」とは言えない。さらにトリガ位相の吸収（`sprWait = 6-into`）があるため、トリガが 6 ドットずれても読み出しが 6 ドットずれるとは限らない。
- 結論：obj_size は画素遅延モデルを**肯定も否定もしない**。ただし、残り 3 本の中で唯一、画素遅延と関係しうる具体的な観測点である。終了ゲートとは無関係（差分は x=28〜31、ライン末尾ではない）。

### 3.4 照合のまとめ

| テスト | 差分 | 画素遅延と関係するか | 終了ゲートと関係するか | メカニズム |
|---|---|---|---|---|
| tile_sel_change | 8px、y=128、x=16〜23 | なし（同一タイミングの 2 行で結果が違う） | なし（画面中央） | フェッチ段階の stale データ／同 T サイクル競合 |
| tile_sel_win_change | 8px、y=64、x=8〜15 | なし（フェッチ記録が同一の 2 行で結果が違う） | なし（画面左端） | 同上（ウィンドウフェッチ） |
| obj_size_change | 10px、y=4〜7、x=28〜31 | 可能性あり（トリガ時刻経由）が未確定 | なし（画面中央） | wired-OR（メカニズム未確定、未来のバイトが絡む） |

画素遅延・終了ゲートのモデルは、残り 3 本の FAIL を説明しない。3 本とも別のメカニズム（フェッチ段階のデータ選択）であり、#38 の修正と Mealybug 残り 3 本は別々の問題として扱うのが正しい。

## 4. 根拠の限界

1. **実機がない。** リコは GB 本体を持っていない。したがって「実機」の根拠はすべて二次的なもの：(a) Pan Docs の記述、(b) 実機に対して書かれたテスト ROM（Mooneye の合格窓、Mealybug の期待画像）、(c) それらのテストに通る実装（SameBoy 105/105、feather-gb の Mealybug 結果）。どれも実機そのものの測定ではない。
2. **Pan Docs の「12 ドット」は直接測定ではない。** 172−160 の長さの内訳であって、最初の画素のドットを測った数字ではない。最初の画素が STAT+13 であることは、SameBoy の測定と feather-gb の観測表の一致＋長さの恒等式からの推定。1 ドットの幅（Push ドット／STAT 表示遅れの数え方）は残る。
3. **SameBoy 自身が実機と 1 ドットずれている可能性は排除できない。** SameBoy の +13 と Pan Docs の 12 は 1 ドット違う。どちらかが 1 ドットずれているか、数え方の違いか、資料だけでは決められない。ただし MusashiGB の +18 は、どちらの数え方でも 5〜6 ドット外れている。
4. **feather-gb は SameBoy と docboy を参照して作られている。** 完全に独立した第 3 の証拠ではなく、同じ系譜の実装である。ただしその観測表（ドット 78 パイプライン開始、ドット 80〜85 ジャンクフェッチ）は DMG 実機観測として文書化されており、SameBoy の測定値（STAT+13）と数値で一致する点は独立した確認になる。
5. **mGBA は最初の画素の根拠にならない。** mGBA の GB ビデオはスキャンライン単位で描画し、ドット単位の FIFO 出力を持たない。172 という最小値は確認できるが、最初の画素のドットはモデル化されていない。BGB はクローズドソースで、コードを確認できていない。Kevin Horton の「Nitty Gritty Gameboy Cycle Timing」は全文を取り寄せておらず、未確認の資料として残る。
6. **obj_size の OR は未確定。** §3.3 の通り、OR のメカニズムが分からないため、画素遅延モデルへの影響を判定できない。SameBoy での obj_size 実行が決着をつける実験になる（§5）。
7. **ドット数え方の違い。** 資料ごとにドット 0 の起点が違う（feather-gb は LY 変化、SameBoy は `cycles_for_line`、MusashiGB は `g.dot`）。本報告書の比較はすべて STAT モード 3 遷移を起点にそろえたが、起点の定義自体に 1 ドットの曖昧さがある。6 ドットのずれは起点の取り方によらない（L=172 のアンカーが両モデルで一致するため）。

## 5. 未解決事項と次の調査方針

### 未解決

- #38（intr_2_mode0_timing_sprites）は依然として理由の分かる FAIL（L=235、1 ドット不足）。画素遅延＋終了ゲートの組み合わせが原因であることは、今回の根拠調査で補強された（両方とも実機モデルからのずれであることが資料で確認できた）。
- obj_size の wired-OR のメカニズムは未確定。画素遅延モデルとの関係も未確定。
- Pan Docs の 12 と SameBoy／feather-gb の 13 の 1 ドットの差は未解決（数え方か、どちらかの 1 ドットずれか）。

### 次の調査方針（順番つき）

リコの言葉（2026-12-09）：「98/105は、残る4本を意図した対象外として扱う現在の集計方針における目標値。#38を通すために、実機根拠のない補正を入れる必要はない。」「98を目指す価値はある。でも、97の今だって、十分に誇れる成果よ。」—— 以下の方針はこの線に沿う。実機根拠のない補正は入れない。#38 は根拠が固まるまで理由の分かる FAIL のまま残す。

1. **SameBoy で Mealybug の obj_size を実行する（測定のみ、コード変更なし）。** SameBoy（画素 0 は STAT+13）で `m3_lcdc_obj_size_change.gb` を走らせ、CGB 期待画像と比べる。SameBoy が OR を再現すれば、OR は 6 ドットのずれに頑健で、画素遅延モデルは obj_size と矛盾しない。SameBoy が OR を再現しなければ、OR はタイミングに敏感で、MusashiGB のトリガ時刻が実機に近いことになる。どちらに転んでも、#38 の画素遅延の方向（MusashiGB が遅いか、SameBoy が早いか）を判定する決定的な材料になる。
2. **パイプライン開始の仮説をプローブで確認する（PPU ツリー、プローブビルドのみ、修正なし）。** feather-gb の観測表通り、ジャンクフェッチがモード 2→3 の遷移にまたがって始まる（ドット 78〜80）なら、MusashiGB の FDELAY（モード 3 開始から 5 ドット）が +6 の主因であるはず。プローブで「最初のフェッチ開始ドット vs STAT 遷移ドット」を両モデルで並べ、FDELAY がずれのありかであることを確認する。Mealybug DMG 24/24 を壊さずに画素 0 を STAT+13 に動かせるかは、この段階では判断しない。
3. **構造的な修正は (1)(2) の後に設計する。** パイプライン開始と終了ゲートは一緒に変える必要がある（画素遅延だけ −6 するとケース 32 が壊れることは実証済み）。修正案は、L=172（スプライトなし）を保ち、#38 を直し、ケース 32 を壊さないことを 3 つ同時に満たすものだけを採用する。リコの決定なしに実装しない。#38 はそれまで理由の分かる FAIL のまま残す。
4. **未確認の資料**：Kevin Horton「Nitty Gritty Gameboy Cycle Timing」全文、docboy の `ppu/ppu.cpp`（feather-gb が参照している実装）。時間があれば (1) と並行して確認する。

## 出典一覧

- Pan Docs（ローカル）：`~/workspace/gb-from-scratch/reference/pandocs-master/src/Rendering.md`（:39 モード表、:45 最小 172＝160＋12、脚注 `[^first12]` 2 回のフェッチ、:52 SCX%8 の一時停止）、`src/pixel_fifo.md`（モード 3 開始時に両 FIFO をクリア、フェッチャの 5 ステップ）、`src/STAT.md`（:5 モード 3 の各ドットは画素出力かフェッチャのストール）。オンライン版：https://gbdev.io/pandocs/Rendering.html
- SameBoy v1.0.5（ローカル `/tmp/sameboy/`、commit `ea667ad`）：`Core/display.c:183`（MODE2_LENGTH=80）、`:1849`（STAT モード 3 は `MODE2_LENGTH+4`=84）、`:1863-1868`（STAT 遷移後に +3＋2）、`:1881-1884`（FIFO クリア＋ジャンク 8 画素先入れ）、`:2088`（`position_in_line == 160` でモード 3 ループ終了）。
- feather-gb（オンライン）：https://github.com/vojty/feather-gb/blob/5db57f03/docs/dmg-timing.md（ライン表：STAT モード 3 はドット 81、モード 3 終了で STAT モード 0；画素転送表：パイプライン開始ドット 78、ジャンクフェッチ 80〜85、ジャンクプッシュ 86、LX 0〜7 排出 86〜93、タイル 0 プッシュ・LX 8 が最初の可視画素はドット 94）。「Observed DMG behaviour modelled by feather-gb.」と明記。
- Mooneye テストソース（ローカル）：`~/workspace/gb-from-scratch/reference/mooneye-test-suite-main/acceptance/ppu/intr_2_mode0_timing_sprites.s`（STAT モード 2 割り込み＋HALT 起床後の STAT ポーリング、ラウンド A は b==1、ラウンド B は b==2、合格条件 `171+4N < L ≤ 175+4N`）。
- Mealybug テストソース（ローカル）：`~/workspace/gb-from-scratch/reference/mealybug-tearoom-tests/src/ppu/m3_lcdc_obj_size_change.asm`（STAT モード 2 割り込みハンドラで LCDC を $83→$87→$83→$87 とトグル、書き込みはライン開始に固定）。
- Mealybug 総合ドキュメント（ローカル）：`~/workspace/gb-from-scratch/reference/mealybug-tearoom-tests/the-comprehensive-game-boy-ppu-documentation.md`（TILE_SEL／SCY のフェッチ段階での読み取り規則、CGB リビジョン差）。
- MusashiGB PPU ツリー：`~/workspace/musashigb-ppu/src/core/gb.c`（`mode3Start()` の FDELAY／scrollPhase／drop8／firstFetch、`outputPixel()` の破棄ロジック、`ppuDot()` のモード 3→0 ゲート `lx>=160-MODE0_EARLY` とモード 0 での継続出力 `g.mode == 0 && g.lx < 160`）。
- 先行報告書：`~/workspace/mooneye_pixel_trigger_2026-12-09.md`（6 ドットの内訳、ケース 32／#38 の数値、E1・E2 の反証）、`~/workspace/mooneye_sameboy_build_2026-12-09.md`（SameBoy 105/105、L の差は 39 ケース中 4 ケースのみ）、`~/workspace/mealybug_cgb_2026-12-09.md`（残り 3 本の調査、A′ 実験の反証、wired-OR の検証）。

## リコへの報告文

リコ、#38 の根拠調査が終わったよ。実装は触ってない。

- 最初の画素：Pan Docs と SameBoy と feather-gb の 3 つが一致して、最初の画素はモード 3 が始まって 13 ドット後。ムサシは 18 ドット後で、5〜6 ドット遅い。遅れのありかは、フェッチ開始が 5 ドット遅い（FDELAY）のと、破棄タイルをモード 3 の中で実フェッチで取る点。実機は破棄タイルのフェッチをモード 2 の終わりから始めてる。
- 終了ゲート：実機は最後の画素と同時にモード 3 が終わる。ムサシは 6 画素早くモード 3 を終えて、残りをモード 0 で出してる。Pan Docs のモード表と 172＝12＋160 に反する。でも STAT と画像には見えないずれで、#38 でだけ現れる。
- Mealybug 残り 3 本：tile_sel と tile_sel_win は画素遅延・終了ゲートと無関係（フェッチ段階の stale データという別の話で、タイミングが同じ 2 行で結果が違うから定数オフセットでは説明できない）。obj_size だけがトリガ時刻経由で関係するかもしれないけど、wired-OR の仕組み自体が分かってないから決着つかない。
- 次の一手：SameBoy で obj_size を走らせる。SameBoy が OR を再現すれば画素遅延モデルは無罪、再現しなければムサシのトリガ時刻のほうが実機に近いことになる。これが #38 の方向を決める材料になるよ。
- 数字：Mooneye 97/105、STD 154/6/3、CGB 153/7/3 は変わらない。Mealybug CGB-C 11/20、CGB-D 17/20 は変わらない。修正はなし。
