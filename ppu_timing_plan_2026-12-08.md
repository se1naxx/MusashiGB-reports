# PPU タイミング計画（2026-12-08）

- 日付：2026-12-08
- 対象ツリー：`~/workspace/musashigb/`、HEAD `623e664`（v0.8.7.5a、main）。fix37・fix38・fix39 の未コミット変更あり。
- **コードは変更していない（調査・計画のみ）。** 計画書だけを作った。
- 前提：`~/workspace/mooneye_14fail_investigation_2026-12-08.md`（2026-12-08、14 FAIL 調査）、`~/workspace/gb-from-scratch/tests/fifo_notes.md`（FIFO 化の設計メモ）、`~/workspace/musashigb/tests/accuracy_ppu_phase_research.md`（機種別 PPU 初期フェーズ）。
- リコの指示（2026-12-08 18:34 JST）：「PPU計画として取り組んで整合性が取れたら実装の方向にするのは？」。追加資料（2026-12-08 18:37 JST）の 4 項目も反映した。

## 0. 結論（要約）

- 対象は Mooneye の PPU タイミング 5 本：`hblank_ly_scx_timing-GS`、`intr_2_mode0_timing_sprites`、`lcdon_timing-GS`、`lcdon_write_timing-GS`、`vblank_stat_intr-C`。現在は 5 本とも FAIL。STD/CGB マニフェストとも同じ 5 本。
- **5 本のうち 4 本は同根ではないが、同じ「モード遷移ドット」の家族**：lcdon 2 本は LCD オン直後ラインのモード 3 開始ドットの 2 ドットずれ、hblank はモード 0 開始ドットの約 6 ドットずれ、vblank_stat_intr-C は LY=144 での STAT 発火が VBlank と同時刻（実機は約 1 M サイクル早い）。**sprites 1 本だけ別系統**：フェッチャのスプライトペナルティの端のケース（X=7）の数ドットずれ。
- **整合性は取れる見込み**：5 本の修正は互いに同じノブ（LCD_ON_DOT、MODE0_EARLY、STAT の見かけモード、スプライト待ち）を触るが、修正の方向はすべて「実機のドットに合わせる」同じ向きで、互いに矛盾しない。ただし lcdon の 2 ドットずれには 3 通りの修正候補があり、どれが正しいかはプローブ測定で決める必要がある（§5 フェーズ 0）。候補を間違えると Mealybug に退行する。
- **見込みスコア**：5 本とも直れば Mooneye **89/105 → 94/105**。STD マニフェスト 147/13/3 → 152/8/3、CGB 146/14/3 → 151/9/3（CGB は unused_hwio-C も残るため 1 本少ない）。**105/105 にはならない**：残りは boot_div 5 本（CGB0/CGB-ABCDE 分離なし・AGB モデル未決定のため対象外）、boot_regs-A（AGB モデル未決定）、boot_sclk_align（シリアル分周器、別項目）、unused_hwio-C（書き込み互換パス、別項目・優先順位 2）。PPU だけでは頭打ちは抜けない。
- **0.9.0 との関係**：PPU 5 本は「精度のブレイクスルー」として 0.9.0 の中核になりうるが、単独では弱い。Mooneye 94/105 は数字としては地味で、ユーザーに見える変化も小さい（実機ゲームの画面は変わらない）。SGB システムメニュー（fix38・fix39）や XInput/DS4 割り当て（fix37）と合わせれば 0.9.0 にふさわしい。PPU だけを 0.9.0 にするかどうかはリコの判断に委ねる。
- **最大のリスク**：lcdon・hblank の修正は Mealybug（24/24、DMG 測定）と HDMA（CGB）と intr_2_mode0/3/oam_ok（現在 PASS）と境界を共有する。1 ドット単位の調整は、直すテストと壊すテストが同じノブにいる。プローブ測定なしの勘での調整は禁止。必ずフェーズ 0 の測定から始めること。
- **測定の前提の注意**：既存の `src/test/run_testrom` バイナリは現状 segfault するため（2026-12-08 確認、引数 `run <rom> 30 /tmp/hb.ppm` で即 segfault）、再測定にはリビルド（ツールチェーン復旧が必要な場合あり）またはプローブ経由が必要。計画のフェーズ 0 に含めること。

## 1. 対象テストと現在の失敗値

| # | テスト | 失敗値（2026-12-08 測定、fix31 以降 PPU 関連コードに変更なしのため現行も同一） | ずれの大きさ |
|---|---|---|---|
| 1 | hblank_ly_scx_timing-GS | LY 増分が 1 ループ分ずれる（最初の perform_test、SCX=0、LY $42/$43） | 約 4T（1 M サイクル） |
| 2 | intr_2_mode0_timing_sprites | TEST #0A（10 スプライト X=7、N=15）のみ失敗 | 数ドット（1 ループカウント＝32T の窓の境界） |
| 3 | lcdon_timing-GS | STAT LYC=0、Cycle 17：期待 $84（モード 0）、実際 $87（モード 3） | 約 2 ドット |
| 4 | lcdon_write_timing-GS | OAM write、Cycle 17：期待 $81（書き込み成功）、実際 $00（ブロック） | 約 2 ドット（#3 と同根） |
| 5 | vblank_stat_intr-C | round4 E=$01（期待 $00） | 約 1 M サイクル（4 ドット） |

- 3 no-verdict（bootrom_dumper、mgb_oam_dma_halt_sprites、sprite_priority）は判定不能であって不具合ではない。対象外。
- 関連する現在 PASS のテスト（境界を共有するため、修正時の退行チェック対象）：`intr_2_mode0_timing`、`intr_2_mode3_timing`、`intr_2_oam_ok_timing`、`stat_irq_blocking`、`stat_lyc_onoff`、`intr_1_2_timing-GS`、`vblank_stat_intr-GS`。いずれも現在 PASS。

## 2. 各テストの原因分析

### 2.1 lcdon_timing-GS / lcdon_write_timing-GS（#3・#4、同根・最優先）

**テストの仕組み**（`acceptance/ppu/lcdon_timing-GS.s`、`lcdon_write_timing-GS.s`）：
- LCDC を書き、LCD をオンにした直後のライン 0・1・2 について、LY・STAT・OAM/VRAM の読み出し可否・書き込み可否を、LCDC 書き込みから 0/17/60/110/130/174/224/244 T サイクル後の 8 点（×3 パス）で読む。
- 実機の期待値（STAT LYC=0、パス 1）：`$84 $84 $87 $84 $82 $83 $80 $82`。つまりサイクル 17 ではまだモード 0（`$84`）、サイクル 60 でモード 3（`$87`）。
- テストソースのコメント：「line 0 starts with mode 0 and goes straight to mode 3」「line 0 has different timings because the PPU is late by 2 T-cycles」。

**MusashiGB の現状**（`src/core/gb.c`）：
- LCD オン（`ioWrite` 0xFF40、LCDC 0→1）：`g.ly = 0; g.dot = LCD_ON_DOT;`（`LCD_ON_DOT = 4`）、`g.mode = 0; g.lcdOnFirst = 1;`。最初のラインはモード 2 をスキップし、STAT はモード 0 を読む。モード 3 は `ppuDot()` で `dot >= 80`（`lcdOnFirst` があるため `m3dot = 80`）で始まる。
- ドット単位で数え直すと（LCDC 書き込みストローブを dot=4 とし、読み出しストローブは命令開始から +6T）：読み 1（サイクル 0）は dot 12 でモード 0（`$84`、合う）、読み 2（サイクル 17）は **dot 80 ちょうど** でモード 3（`$87`、合わない）、読み 3（サイクル 60）は dot 252 でモード 3（`$87`、合う）、読み 4（サイクル 110）は dot 452 でモード 0（`$84`、合う）、読み 5（サイクル 130）はライン 1 の dot 76 でモード 2（`$82`、合う）。
- つまり失敗は読み 2 の 1 点だけで、しかも **モード 3 開始ドット（80）ちょうどの境界** である。2 ドットだけ遅ければ通る。

**修正候補（3 通り。どれが正しいかはプローブで決める。勘で選ばないこと）**：
- (a) **読み出しストローブが 2T 遅い**：MusashiGB の `rd()` は M サイクルの中央（`tickPre` 2T → アクセス → `tickPost` 2T）で読むため、`LD A,(DE)` の読み出しは命令開始から +6T。gb-from-scratch の `fifo_notes.md` の分析では、実機は `LD A,(HL)` を 2 番目の M サイクル（+4T）で読むとしている。もし実機のストローブが M サイクル開始時（+4T）なら、MusashiGB は全読み出しで 2T 遅いことになり、読み 2 は dot 78 でモード 0 になる。**ただし未検証**：Gekkio の Complete Technical Reference での裏付けが必要。もし (a) が正しければ hblank（LY 読み）や sprites（STAT 読み）も同じ方向に改善する可能性がある。
- (b) **LCD_ON_DOT が 4 ではなく 0〜2**：LCD オン時の PPU 再始動ドット。0 なら読み 2 は dot 76 でモード 0 になる。ただし `LCD_ON_DOT = 4` は過去の調整値（Mealybug との整合）で、変えると LCD オン直後の全タイミングが 4 ドットずれる。SameBoy の LCD オン直後ラインはモード 2 が 76 ドット（`MODE2_LENGTH - 4`）で、STAT モードビットは最初 0（モード 0）から始まる。SameBoy はこのテストに PASS する。
- (c) **モード 3 開始ドットが 80 ではなく 82〜**：LCD オン直後ラインのモード 3 開始を 2 ドット遅らせる。影響範囲は lcdon 2 本に限定されるが、実機根拠が薄い（「PPU が 2T 遅れる」というテストコメントは LCD オン直後のライン全体の遅れを示唆しており、(b) に近い）。

**lcdon_write_timing との関係**：同じ読み 2（サイクル 17）の OAM 書き込み可否。MusashiGB の `blocked()` は OAM をモード 2/3 でブロックするため、モード 3 に入っている時点で書き込みは `$00` になる。#3 が直れば #4 も同時に直る。**別々に直すものではない**。

**変更ファイル（候補）**：`src/core/gb.c`（`rd()` のストローブ位置、または `LCD_ON_DOT`、または `ppuDot()` の `m3dot`）。いずれも 1 か所の変更で済む見込み。

**リスク**：(a) は全 CPU 読み出しのタイミングを 2T 動かすため、Blargg `instr_timing`・`mem_timing`、Mealybug 全体、intr_2 系の再測定が必須。(b)(c) は LCD オン直後に限定されるが、Mealybug の LCD オン直後のライン（全テストが LCD オンから始まる）に影響する。いずれもマニフェスト全体＋Mealybug 24/24 の再測定が必須。

### 2.2 hblank_ly_scx_timing-GS（#1）

**テストの仕組み**（`acceptance/ppu/hblank_ly_scx_timing-GS.s`）：
- SCX を 0〜8 に変えながら、モード 0 の STAT 割り込みから LY 増分までの時間を測る。期待値：`(SCX mod 8) = 0 → 51 サイクル、1〜4 → 50 サイクル、5〜7 → 49 サイクル`（単位は M サイクル）。測定は割り込みディスパッチ（5 M サイクル）＋ `standard_delay` ＋ NOP 数違い（1 NOP = 1 M サイクル）の 2 回読みで、LY 増分のエッジを 1 M サイクル単位でピン留めする。
- モード 3 長 = 172 + (SCX & 7) ドット、モード 0 開始 = dot 80 + 172 + (SCX & 7) = 252 + (SCX & 7)、LY 増分 = dot 456。差 = 204 − (SCX & 7) ドット = 51 − (SCX & 7)/4 M サイクル。SCX=0 で 51 M サイクルちょうどになる。

**MusashiGB の現状**：
- モード 0 は `lx >= 160 - MODE0_EARLY`（`MODE0_EARLY = 6`）で始まる。ピクセル出力はモード 3 開始（dot 80）から約 12 ドット後に始まり 1 ドットに 1 ピクセル出るため、lx=154 に達するのは dot 約 246。LY 増分は dot 456。差 = 約 210 ドット = 52.5 M サイクル。**期待 51 M サイクルより約 6 ドット（1.5 M サイクル）長い**。
- つまりモード 0 の STAT 割り込みが約 6 ドット早く発火している。読み出し（割り込みからの相対時刻で測る）は LY 増分に対して 6 ドット早く来るため、境界の読みで古い LY を読んで失敗する。

**なぜ MODE0_EARLY = 6 があるか**：コメントは「LCD output lags the mode 3 -> 0 transition」。モード 0 に入った後も `mode3Dot()` を呼んで lx=160 までピクセルを出し切るためのもの。HDMA ブロックもモード 0 入りで走る（`hdmaBlock()`）。6 ドット早くモード 0 に入ることで、HDMA に 6 ドット多く与えている可能性がある。

**修正候補**：
- (a) **MODE0_EARLY 6 → 0**：モード 0 を lx=160（dot 約 252）で開始する。最も単純。ただし HDMA のタイミング（CGB の `oam_dma_*`・Mealybug の HDMA 関連）と、モード 0 入り後にピクセルを出し切る経路（`mode == 0 && lx < 160` の分岐が死ぬ）に影響する。再測定が必須。
- (b) **STAT に見えるモードとフェッチャのモードを分離する**：SameBoy が `mode_for_interrupt`（割り込み線用）と STAT レジスタのモードビットを分けているのと同じ考え方。フェッチャ・HDMA の遷移は現行のまま（dot 246）にし、STAT 割り込み線だけ dot 252 で立ち上げる。影響範囲が STAT 割り込みに限定されるため、(a) より安全。ただし `g.mode` を 2 か所で使う構造変更になり、コード量は増える。
- (c) **LY 増分を 6 ドット早める**：LY 増分を dot 450 にする。実機根拠なし（LY 増分はライン末 = dot 456 が Pan Docs 通り）。採用しないこと。

**変更ファイル（候補）**：`src/core/gb.c`（`ppuDot()` のモード 0 遷移条件、または `updateStat()` へのモード遅延導入）。

**リスク**：(a)(b) ともに intr_2_mode0_timing（現在 PASS、モード 0 遷移を 32T 窓で測る）と HDMA と Mealybug に影響する。特に (a) は HDMA の 6 ドット分を奪うため、CGB の DMA テストの再測定が必須。

### 2.3 vblank_stat_intr-C（#5）

**テストの仕組み**（`misc/ppu/vblank_stat_intr-C.s`、CGB 専用）：
- STAT のモード 2（OAM）割り込みを有効にし、VBlank 割り込みと STAT 割り込み（LY=144）の発火時刻の差を DIV 読み取りで測る。期待値：STAT は VBlank より 1 サイクル（1 M サイクル）早く発火する。round1（VBlank、NOP 54）B=$01、round2（VBlank、NOP 55）C=$00、round3（STAT、NOP 53）D=$01、round4（STAT、NOP 54）E=$00。同じ NOP 数の round1 と round4 で DIV 値が違う（$01 vs $00）ことが、STAT が 1 サイクル早いことの証拠。
- 現在は round4 E=$01（round1 と同じ）。STAT の発火が VBlank に対して遅い（または同時）ため、DIV のエッジをまたげていない。

**MusashiGB の現状**：
- `ppuDot()` の dot>=456 処理で、LY=144 になった瞬間に `g.mode = 1; g.IF |= 1;`（VBlank）とし、同じ呼び出しの後の `updateStat()` でモード 2 ソース（`g.mode == 1 && g.ly == 144 && (g.stat & 0x20) && VBL_OAM_IRQ`）から STAT の IF を立てる。**STAT と VBlank が同じドットに発火する**。実機は STAT が約 1 M サイクル（4 ドット）早い。
- SameBoy では、LY=144 の書き込みの 1 ドット後にモード 2 の STAT IF を立て、さらに 2 ドット後に VBlank IF を立てる（`Core/display.c` のライン 144 処理）。また SameBoy のコメント：「The OAM STAT interrupt occurs 1 T-cycle before STAT actually changes, except on line 0」。

**修正方法**：
- LY=144 への遷移時に、モード 2 の STAT 割り込みを VBlank IF より約 1 M サイクル（4 ドット）早く発火させる。具体的には、dot 452（LY 増分の 4 ドット前）でモード 2 ソースを評価して STAT IF を立て、dot 456 で VBlank IF を立てる。`statLine` ラッチ（§4 参照）により、VBlank 入り時の二重発火は起きない。
- 変更は `ppuDot()` の dot>=456 ブロック周辺に限定できる。LY レジスタ自体の更新時刻（dot 456）は変えないこと。

**変更ファイル**：`src/core/gb.c`（`ppuDot()` の LY=144 遷移処理）。

**リスク**：小。影響は LY=144 の STAT 発火時刻のみ。`vblank_stat_intr-GS`（DMG 版、現在 PASS）はハーネスでは HW_AUTO で走り、毎ラウンド VBlank 割り込みに同期するため、仮に位相が変わってもフレーム内測定には影響しない（`accuracy_ppu_phase_research.md` §5.1 と同じ結論）。ただし `intr_1_2_timing-GS`（現在 PASS）も VBlank・STAT の相対時刻を測るため、再測定が必須。

### 2.4 intr_2_mode0_timing_sprites（#2、別系統・最後）

**テストの仕組み**（`acceptance/ppu/intr_2_mode0_timing_sprites.s`）：
- モード 2 の STAT 割り込みからモード 0 までの時間を、スプライトの数・位置を変えた約 50 ケースで測る。各ケースは NOP 数の違う 2 ラウンド（`41+N` と `40+N`）で、モード 0 への遷移時刻を 1 ループ（32T）単位でピン留めする。N がモード 3 長を表す。
- 期待値の例：1 スプライト X=0 → N=2、10 スプライト X=0 → N=16、10 スプライト X=7 → N=15、X=8 → N=16、X=16 → N=16、X=167 → N=15、X=168 → N=0（画面外）。

**MusashiGB の現状**：
- ピクセル FIFO レンダラー（`mode3Dot()`）でモード 3 長が創発的に決まる。`fdelay = FDELAY`（5）、BG フェッチャは 3 ステップ×2 ドット、スプライトフェッチは BG フェッチ完了待ち（`sprWait = 6 - into`、最大 5 ドット）＋タイル読み 5 ドット（`SPR_FW = 4` 経由で合計 5 ドット）。
- 現在は **TEST #0A（10 スプライト X=7、N=15）のみ失敗**。隣のケース（X=6 → N=15、X=8 → N=16）は通る。つまり MusashiGB のモード 3 長は、この 1 ケースだけ境界をまたいでいる。ずれは 32T の窓のうち数ドット。

**Pan Docs のペナルティ式との照合**（`Rendering.md`）：
- 10 スプライト X=7（画面 x = −1、The Pixel は x=−1）：The Pixel を含むタイルは、SCX=0 では画面左端の 1 つ手前のタイル（マップ x=31、ピクセル位置 7）。そのタイル内で The Pixel より右にあるピクセルは 0 個 → 0 − 2 < 0 → 0 ドット。フラット 6 ドット × 10 個 = 60 ドット。モード 3 長 = 172 + 0 + 60 = 232 ドット。
- X=8（画面 x=0）：The Pixel はタイル 0 のピクセル 0。右に 7 ピクセル → 7 − 2 = 5 ドット（最初の 1 個のみ）＋ 6 × 10 = 65 ドット。モード 3 長 = 237 ドット。X=7 と X=8 の差は 5 ドットで、N が 15 → 16 と 1 違うことと整合する（32T = 8 ドットの窓に 5 ドットの差が境界をまたぐ）。
- X=0 の例外：OAM X=0 のスプライトは常に 11 ドット。ただし N=2 のケース（1 スプライト X=0）では 6 ドット相当の方が合う、というのが `fifo_notes.md` の指摘。MusashiGB の現行実装は X=0 をどう扱っているか、プローブで確認すること。

**修正方法**：
- フェッチャのスプライト待ち（`sprWait` の計算）とマージのタイミングを、Pan Docs の式と全 ~50 ケースの N 値に照らして較正する。具体的には、プローブで各ケースのモード 3 長（モード 2→0 のドット数）を測り、Pan Docs の式からの予測値と比較し、ずれているケースのフェッチステップを特定する。
- 候補：スプライトトリガの `x == m` の判定位置（`pos + 8`）、`sprWait` の `6 - into` の端数、X=0 付近の初期フェッチとの兼ね合い。

**変更ファイル**：`src/core/gb.c`（`mode3Dot()` のスプライトトリガ・待ち計算、`mode3Start()` の初期化）。

**リスク**：大。モード 3 長は Mealybug の全ピクセル比較（24/24）と直結する。スプライトフェッチの 1 ドット変更は、スプライトのある全ラインのピクセル位置をずらす。**この 1 本は最後に回し、ほかの 4 本が終わってから取り組むこと**。また `intr_2_mode0_timing`（スプライトなし、現在 PASS）は同じループ構造のため、フェッチャ変更の退行チェックに使える。

## 3. 追加資料 4 項目の照合（2026-12-08 18:37 JST、リコより）

### 3.1 LCD オン直後の特殊ライン（lcdon_timing、lcdon_write_timing）

| 項目 | 実機の挙動（追加資料・Pan Docs・SameBoy） | MusashiGB の現状 | 不足 |
|---|---|---|---|
| モード 2 スキップ | LCD オン直後の LY=0 はモード 2 を通らずモード 0 から開始 | 実装済み（`lcdOnFirst`、モード 0、STAT はモード 0 を読む） | なし（構造は合っている） |
| モード 3 開始ドット | LCD オン直後ラインは PPU が 2T 遅れる（テストコメント）。SameBoy はモード 2 を 76 ドットに短縮 | モード 3 は dot 80。読み 2 が dot 80 ちょうどで境界を踏む | **約 2 ドットのずれ**（§2.1 の (a)(b)(c) のいずれかで直す） |
| バスロックの非対称性 | STAT のモード値と実際のメモリロックタイミングが数ドットずれる。読み出しロックと書き込みロックの開始・解除が一致しない（例：VRAM 読み出しロックが先行し、書き込みロックが 1〜2 ドット遅れる） | `blocked()` はモードだけで判定（OAM はモード 2/3、VRAM はモード 3）。読み書きで同じタイミング。ドット単位のずれなし | **読み書きロックの分離なし**。ただし lcdon 2 本の失敗はモード 3 開始ドットのずれで説明でき、ロック分離がなくても通る見込み。ロック分離は、lcdon が (a)(b)(c) で直らなかった場合の第 2 候補とする。SameBoy の LCD オン直後ラインのブロックタイミング（OAM 書き込みブロックはライン開始から 2 ドット後、VRAM 読み書きブロックはモード 3 開始直後）を参照すること |
| LCD オン直後の最初のラインのモード 2 短縮 | SameBoy：モード 2 は 76 ドット（`MODE2_LENGTH - 4`）。MusashiGB の通常ライン 0 もモード 2 は 76 ドット（`m3dot = 76`、DMG のみ） | LCD オン直後ラインは `lcdOnFirst` により `m3dot = 80`（76 ではない） | LCD オン直後ラインで 76 を使うと読み 2 がさらに早くなり悪化する。**76 は使わないこと**。通常ライン 0 の 76 と LCD オン直後ラインの 80 は別物として扱うこと |

### 3.2 Mode 3 の実体と正確なペナルティ計算（intr_2_mode0_timing_sprites）

| 項目 | 実機の挙動（追加資料・Pan Docs） | MusashiGB の現状 | 不足 |
|---|---|---|---|
| フェッチャのステートマシン | BG/Window フェッチャと Sprite フェッチャが 2 ドット単位のメモリアクセスで相互作用し、モード 3 長が決まる | 実装済み（`mode3Dot()`、フェッチャ 3 ステップ×2 ドット、FIFO 8 スロット） | なし（構造は合っている） |
| 初期ダミーフェッチ | 最初のタイルデータ（Tile ID → Low → High）を 2 ドットずつ計 6 ドット、さらに最初の 8 ピクセルのシフト処理 | `fdelay = FDELAY`（5）＋ `scrollPhase` での破棄（SCX&7 ＋ 8 ドット）。合計は Pan Docs の 12 ドット（最初のタイル＋破棄されるタイル）と概ね一致 | 細部のドット数（FDELAY=5 の根拠）は Mealybug との整合で決まった経験値。プローブで再確認すること |
| SCX 下位 3 ビットの遅延 | SCX % 8 だけモード 3 が延びる（hblank_ly_scx_timing で厳密にテスト） | 実装済み（`scrollPhase` での `dcount` 破棄）。hblank はモード 0 開始ドットの問題であって SCX 遅延そのものではない（SCX=0 のケースから失敗するため） | なし |
| スプライトフェッチのストール（6〜11 ドット／個） | BG フェッチが Push 待ちに完了するまで待機（0〜5 ドットの可変ストール）＋タイルデータ取得の固定 6 ドット | `sprWait = 6 - into`（最大 5 ドット）＋ `sprFetch` 5 ドット。合計 5〜10 ドットで、実機の 6〜11 ドットより 1 ドット短い可能性あり | **1 ドットのずれの可能性**。TEST #0A の失敗はこの 1 ドットが境界をまたいだものかもしれない。プローブで各ケースのモード 3 長を測り、Pan Docs の式と比較して特定すること |
| 同じ X 座標の複数スプライト | 連続して処理される。X=0 付近は初期フェッチとの兼ね合いでペナルティが変わる | `sprDone` ビットで 1 個ずつ処理。X=0 の扱いは `m = pos + 8 < 0 ? 0 : pos + 8` で、細スクロール破棄中は match 値 0 | X=0 の 11 ドット例外が Pan Docs 通りか、プローブで確認すること（`fifo_notes.md` では N=2 のケースで 6 ドット相当の方が合うと指摘されている） |

### 3.3 LY インクリメントと LY=153 の早期リセット（hblank_ly_scx_timing）

| 項目 | 実機の挙動（追加資料・Pan Docs・SameBoy） | MusashiGB の現状 | 不足 |
|---|---|---|---|
| LY 増分 | ライン末（dot 456）で LY が 1 増える | 実装済み（`ppuDot()` の dot>=456 で `g.ly++`） | なし |
| LY=153 の早期リセット | ライン 153 の開始から数ドット（4 ドット目付近）で LY レジスタの値が 0 に戻る。残りの約 452 ドットは「LY=0 かつモード 1」 | **未実装**。`ppuDot()` は dot=456 で LY を 153→0 にし、同時にモード 2 にする。LY=0 かつモード 1 という状態は、リセット時の初期値としてしか表現できない | **未実装だが、現在 FAIL の 5 本には影響しない**（§3.3 下記参照）。別項目として扱うこと |
| LYC 比較の遅延 | LY が変化した瞬間と STAT bit 2（LYC==LY フラグ）の更新には 1〜数ドットのラグがある。SameBoy は LY レジスタとは別の `ly_for_comparison`（遅延した LY）で比較する。ライン 153 では比較用 LY が 153 のまま残り、後から 0 になる | `lycCoinc` はラッチで、LY 変化時（dot>=456）・LYC 書き込み時・LCD オン時に更新される。遅延なし（LY 変化と同時） | **遅延なし**。ただし `stat_lyc_onoff` は現在 PASS しており、Mooneye の 5 本にも影響しない。LY=153 の早期リセットと合わせて、別項目として扱うこと |

**LY=153 の早期リセットが 5 本に影響しない根拠**：
- hblank_ly_scx_timing は LY $42/$43（66/67 ライン目）を測る。ライン 153 は関係ない。
- vblank_stat_intr-C は LY=143→144 の遷移を測る。ライン 153 は関係ない。
- lcdon 2 本は LCD オン直後のライン 0〜2 を測る。ライン 153 は関係ない。
- intr_2_mode0_timing_sprites は LY $42（66 ライン目）のモード 2→0 を測る。ライン 153 は関係ない。
- `stat_lyc_onoff`（LYC=0 の割り込みタイミングを含む）は現在 PASS。つまり現行の `lycCoinc` ラッチで Mooneye は通っている。
- 影響があるのは `boot_hwio-dmgABCmgb` のハンドオフ解釈（Pan Docs の LY=$00/STAT=$85 はライン 153 の早期リセット直後の値。`accuracy_ppu_phase_research.md` §2.3）と、実機ゲームのライン 153 での LYC=0 割り込みタイミング。いずれも Mooneye の合否には現れない。**実装する場合は別項目とし、PPU 計画のスコープ外とする**。実装方法：`ppuDot()` で LY=153 の dot 4 付近に LY レジスタだけ 0 にする分岐を追加し、モードは 1 のままにする。`lycCoinc` の更新は比較用 LY（遅延）の方に合わせる。リスク：リセット位相（HW_DMG0/HW_DMG の LY=145/153 初期値）との相互作用、Mealybug の VBlank 周りのピクセルへの影響なし（描画は LY=144〜153 では行われない）。

### 3.4 STAT 割り込みの「ブロッキング」とエッジ検出（stat_irq_blocking、vblank_stat_intr）

| 項目 | 実機の挙動（追加資料・Pan Docs・SameBoy） | MusashiGB の現状 | 不足 |
|---|---|---|---|
| 論理 OR によるエッジトリガ | LYC==LY・モード 0・モード 1・モード 2 の各有効ビットと条件の AND をすべて OR でまとめた 1 本の信号線が 0→1 に立ち上がった瞬間のみ IF の STAT ビットがセットされる | **実装済み**（`updateStat()`：`line` = 各ソースの OR。`if (line && !g.statLine) g.IF \|= 2; g.statLine = line;`）。SameBoy の `GB_STAT_update()` と同じ構造（`stat_interrupt_line` の立ち上がりで IF を立てる） | なし（構造は合っている） |
| STAT ブロッキング | すでにいずれかの条件で信号線が 1 の状態で、別の条件が成立しても信号線は 1→1 のまま変化しないため新しい割り込みは発生しない | **実装済み**（`statLine` ラッチがまさにこれ）。`stat_irq_blocking` は現在 PASS | なし |
| DMG 特有の STAT 書き込みバグ | DMG では STAT レジスタに値を書き込む瞬間、一瞬だけ全条件が有効扱いになり、VBlank 中や HBlank 中に書き込むと意図しない STAT 割り込みが発火する（Pan Docs `STAT.md`） | **未実装**（`ioWrite` 0xFF41 は `g.stat = v & 0x78; updateStat();` のみ） | **未実装だが、Mooneye のテストではカバーされていない**（`stat_irq_blocking` は書き込みバグを測らない）。105/105 には不要。実機ゲームでは Road Rash・Xerd no Densetsu が依存する（GBC DMG モードでは再現されない）。別項目として扱うこと |
| モード 2 ソースの LY=144 での発火 | VBlank 入り（LY=144）時にもモード 2 ソースが発火する（DMG の quirk）。実機では VBlank IF より約 1 M サイクル早い | 部分的に実装済み（`VBL_OAM_IRQ`：`g.mode == 1 && g.ly == 144 && (g.stat & 0x20)` で発火）。**ただし VBlank IF と同じドットに発火する**ため、1 M サイクルの先行がない | **約 1 M サイクルの先行がない**（§2.3 の修正対象）。`mode_for_interrupt` の分離（SameBoy 式）または dot 452 での先行発火で直す |
| STAT モードビットの遅れ | SameBoy の TODO：「STAT register's mode bits are always 'late' by 4 T-cycles」。モード 2 の STAT 割り込みは STAT の変化より 1T 早く来る（ライン 0 を除く） | `g.mode` を STAT ビットと割り込みソースの両方に使っており、遅れ・先行の区別なし | **区別なし**。vblank_stat_intr-C の修正（§2.3）では、割り込み線だけを先行させる方向で直す。STAT ビット自体の 4T 遅れは、Mooneye の 5 本には影響しない（STAT ビットを読むテストは lcdon で、そちらはモード 3 開始ドットの問題） |

## 4. 整合性の確認

### 4.1 修正が互いに矛盾しないこと

| ノブ | 触るテスト | 修正の方向 | 矛盾の有無 |
|---|---|---|---|
| 読み出しストローブ（`rd()` の +6T → +4T、仮説 (a)） | lcdon 2 本（改善方向）、hblank（改善方向）、sprites（改善方向） | すべて「実機より 2T 遅い」を「2T 早める」同じ向き | なし。ただし全読み出しに影響するため、退行チェックが最も広い |
| LCD_ON_DOT（4 → 0〜2、仮説 (b)） | lcdon 2 本のみ | LCD オン直後ラインだけを 2〜4 ドット早める | なし。hblank・sprites・vblank には影響しない |
| モード 3 開始ドット（80 → 82〜、仮説 (c)） | lcdon 2 本のみ | LCD オン直後ラインのモード 3 開始だけを遅らせる | なし。ほかの 4 本には影響しない |
| MODE0_EARLY（6 → 0、または STAT モードの分離） | hblank（改善方向） | モード 0 の STAT 割り込みを約 6 ドット遅らせる | **lcdon との相互作用あり**：lcdon の読み 4（サイクル 110）はライン 0 のモード 0 を読む。モード 0 開始が 6 ドット遅れると、読み 4 のドット（452）は変わらないため影響なし（モード 0 は 252〜456 の広い範囲）。ただし CGB の HDMA 開始が 6 ドット遅れるため、CGB の DMA テストと Mealybug の再測定が必須 |
| LY=144 での STAT 先行発火（dot 452） | vblank_stat_intr-C のみ | STAT だけを 4 ドット早め、VBlank IF は dot 456 のまま | なし。LY レジスタの更新時刻は変えないため、LY を読むテストには影響しない |
| スプライト待ち（`sprWait` の較正） | sprites のみ | X=7 ケースのモード 3 長を数ドット調整する | **hblank との相互作用なし**（hblank はスプライトなし）。ただし Mealybug のスプライトのあるライン全般に影響するため、Mealybug 24/24 の再測定が必須 |

### 4.2 退行チェックの範囲（修正ごとに必ず回すこと）

- 両マニフェスト（STD 147/13/3、CGB 146/14/3 が基準。退行 0 が条件）。
- Mooneye 105 本（89/105 が基準。対象 5 本以外が PASS のままであること。特に `intr_2_mode0_timing`、`intr_2_mode3_timing`、`intr_2_oam_ok_timing`、`stat_irq_blocking`、`stat_lyc_onoff`、`intr_1_2_timing-GS`、`vblank_stat_intr-GS`）。
- Blargg CPU・サウンド全合格（`instr_timing`・`mem_timing` は CPU 読み書きタイミングに敏感なため、ストローブ変更時は重点チェック）。
- dmg-acid2 0px、cgb-acid2 0px。
- Mealybug 24/24（DMG 測定）。モード 3 長・モード 0 開始・LCD オン直後の変更は全ピクセル比較に直結するため、1 ピクセルの差分も記録すること。
- 実機ゲームのフレーム md5（とぶガール 600F/3600F、テリー・たまごっち・テトリス・クリスタルの起動画面）。LCD オン直後・モード 0 開始の変更は、ゲームの最初のフレームのタイミングに影響しうる。
- CGB の HDMA（`oam_dma_*`、現在 PASS）。MODE0_EARLY の変更時は重点チェック。

### 4.3 修正してはいけないもの（リコの決定・既存の制約）

- **CGB0／CGB-ABCDE のモデル分離はしない**（2026-12-08、リコ決定）。boot_div-cgb0/cgbABCDE は対象外のまま。
- **AGB モデルは未決定**。PPU 計画では AGB モデルを作らない。boot_regs-A・boot_div-A は対象外のまま。
- **デバッガのメモリ書き換え・VRAM 表示はしない**（ブロック事項）。PPU 計画のプローブは表示・ログのみで、デバッガの機能追加はしない。
- **時計コード HOLD は継続**（2026-12-06〜）。PPU 計画では rtcTick1/rtcAdvance/rtcCatchUp/rtcRun・時計吸い出し・トレーラー・restoreClock に触らない。
- **MBC7＋DS4 ジャイロは Muse 側 mainline に入れない**（ブロック事項）。PPU 計画とは無関係。

## 5. 実装計画

### フェーズ 0：測定基盤の復旧とプローブ（最優先・実装ではない）

1. **`run_testrom` のリビルド**：既存バイナリは segfault するため、現行コアでリビルドする。ツールチェーン（clang-18/lld-18、Go）が VM 置き換えで消えている場合は `~/workspace/musashigb/tests/restore_toolchain.py` で復旧する。リビルド後、5 本の FAIL が再現すること（同じ失敗値）を確認する。
2. **プローブ `probe_ppu_edge.c`（新規、`/tmp` または `src/test/probe_*.c`、gitignore 対象）**：gb.c を直接 include し、対象 ROM を走らせて以下をログする。`g.cycles`・`g.dot`・`g.ly`・`g.mode`・`g.stat`・`g.IF` を、(a) モード遷移時（2→3、3→0、0→2、144 への遷移）、(b) STAT IF セット時、(c) `LD B,B`（Mooneye の失敗報告点）での B/C/D/E/H/L。lcdon 2 本では LCDC 書き込みからの T サイクル数と各読み出しストローブのドットを出す。
3. **プローブ `probe_mode3.c`（新規、同上）**：sprites テストの全 ~50 ケースについて、モード 2→0 のドット数（= 80 + モード 3 長）を測り、Pan Docs の式からの予測値と比較する。X=7 ケースのずれをドット単位で特定する。
4. **読み出しストローブの検証**：プローブで `LD A,(DE)`・`LDH A,(n)`・`LD A,(HL)` の読み出しストローブのドットを測り、実機の +4T 説（`fifo_notes.md`）と照合する。Gekkio の Complete Technical Reference での裏付けも取る。**この結果で §2.1 の (a)(b)(c) のどれを選ぶか決める**。

### フェーズ 1：lcdon 2 本（最優先・小）

- フェーズ 0 の結果で (a)(b)(c) のいずれかを選ぶ。(a) なら `rd()` のストローブ位置を変更（`tickPre`/`tickPost` の配分）。(b) なら `LCD_ON_DOT` を変更（4 → 0〜2、プローブで決める）。(c) なら `ppuDot()` の LCD オン直後ラインの `m3dot` を変更（80 → 82〜）。
- 変更は 1 か所だけにすること。変更後、lcdon 2 本が PASS になることと、§4.2 の退行チェック（特に Mealybug・Blargg・intr_2 系）が 0 であることを確認する。
- 見込み：Mooneye 89 → 91/105。

### フェーズ 2：hblank（中）

- プローブでモード 0 開始ドット（現在約 246）と LY 増分ドット（456）の差を測り、期待値 204 ドット（SCX=0）との差を確認する。
- (a) `MODE0_EARLY` 6 → 0、または (b) STAT モードの分離（`mode_for_interrupt` 的な変数を追加し、割り込み線だけ dot 252 で立ち上げる）のいずれかを選ぶ。判断基準：HDMA への影響が小さい方。(a) は HDMA 開始が 6 ドット遅れるため、CGB の DMA テストで確認する。(b) はコード量が増えるが影響範囲が狭い。**推奨は (b)**（SameBoy と同じ構造で、実機の「割り込み線と STAT ビットの分離」にも合う）。
- 変更後、hblank が PASS になることと、§4.2 の退行チェック（特に `intr_2_mode0_timing`・HDMA・Mealybug）が 0 であることを確認する。
- 見込み：Mooneye 91 → 92/105。

### フェーズ 3：vblank_stat_intr-C（小）

- `ppuDot()` の LY=144 遷移で、モード 2 の STAT 割り込みを VBlank IF より約 1 M サイクル（4 ドット）早く発火させる（dot 452 での先行評価、または `mode_for_interrupt` の 1T 先行）。LY レジスタの更新時刻（dot 456）は変えない。
- 変更後、vblank_stat_intr-C が PASS になることと、`vblank_stat_intr-GS`・`intr_1_2_timing-GS` が PASS のままであることを確認する。
- 見込み：Mooneye 92 → 93/105。

### フェーズ 4：intr_2_mode0_timing_sprites（大・最後）

- プローブ `probe_mode3.c` の結果で、X=7 ケースのモード 3 長のずれをドット単位で特定する。`sprWait` の計算（`6 - into`）とスプライトトリガの判定位置（`x == m`）を、Pan Docs の式と全 ~50 ケースの N 値に照らして較正する。
- 変更は `mode3Dot()` のスプライト待ち・マージのタイミングに限定する。変更後、全 ~50 ケースが PASS になることと、Mealybug 24/24（スプライトのあるライン全般）が 0 差分であることを確認する。
- 見込み：Mooneye 93 → 94/105。

### フェーズ 5：まとめとリリース判断

- 両マニフェスト＋Mooneye＋Blargg＋acid2＋Mealybug＋実機ゲームの全再測定を行い、退行 0 を確認する。
- 0.9.0 に入れるかどうかはリコの判断に委ねる（§6 参照）。PPU だけのリリースならバージョンは 0.8.xx の小さい更新でもよい（リコのバージョン方針：小さい更新は 0.8.xx、ブレイクスルーで 0.9）。

## 6. 0.9.0 との関係

- PPU 5 本の修正は、Mooneye 89/105 → 94/105 という数字の改善になる。ただし 105/105 には届かない（§0 参照）。ユーザーに見える変化はほとんどない（実機ゲームの画面・動作は変わらない。変わるのはテスト ROM の合否だけ）。
- 0.9.0 にふさわしいブレイクスルーとしては、PPU だけでは弱い。SGB システムメニュー（fix38・fix39、WIP 済み）や XInput/DS4 割り当て（fix37、WIP 済み）と合わせれば、0.9.0 の中核になりうる。
- 逆に、PPU 5 本を 0.8.xx の小さい更新として出すこともできる（リコのバージョン方針通り）。どちらにするかは、フェーズ 5 の結果を見てリコが決めること。
- 同時リリース計画（MusashiGB 0.9.0・MusashiRipper 1.0.0・MusashiDumper 2.0）との関係：水晶交換で時計の鎖がつながることと、届く 3 本（HuC1・HuC3・MMM01）の吸い出しができることが条件。PPU 修正はこの条件とは無関係。時計 HOLD が明けるまでは、PPU 計画と時計の鎖は別々に進めること。

## 7. 未決定事項（リコへの判断依頼）

1. **lcdon の修正候補 (a)(b)(c) の選択**：フェーズ 0 のプローブ結果を見て決める。リコへの判断依頼は、プローブ結果が出てから行う。
2. **hblank の (a) MODE0_EARLY 変更 vs (b) STAT モード分離**：フェーズ 2 で決める。HDMA への影響を見て判断する。
3. **0.9.0 に入れるかどうか**：フェーズ 5 の結果を見てリコが決める。PPU だけなら 0.8.xx でもよい。
4. **LY=153 の早期リセットと STAT 書き込みバグ**：PPU 計画のスコープ外とした。実装するかどうかは別途リコが決めること。実装する場合は、LY=153 の早期リセットは `ppuDot()` の分岐追加、STAT 書き込みバグは `ioWrite` 0xFF41 の 1 M サイクル遅延処理になる見込み。いずれも Mooneye の合否には影響しない。
5. **AGB モデル・CGB0/CGB-ABCDE 分離**：PPU 計画では扱わない。105/105 を目指すなら別途リコの判断が必要。

## 8. 参考資料

- `~/workspace/mooneye_14fail_investigation_2026-12-08.md`（14 FAIL 調査。グループ F が PPU 5 本。優先順位 8〜11）
- `~/workspace/gb-from-scratch/tests/fifo_notes.md`（FIFO 化の設計メモ。モード 3 長のモデル、CPU 読み取り位相の問題、Mealybug の差分）
- `~/workspace/musashigb/tests/accuracy_ppu_phase_research.md`（機種別 PPU 初期フェーズ。LY=153 の早期リセット、リセット位相、vblank_stat_intr-C の分析）
- `~/workspace/musashigb/tests/accuracy_ch4_impl.md`・`accuracy_ch4_research.md`（CH4 関連。PPU 計画とは無関係だが、精度パッケージの調査方法の参考）
- Pan Docs：`Rendering.md`（モード 3 長・スプライトペナルティ式・LY=153 の注記）、`STAT.md`（LYC 比較・ライン 153 の LY 早期リセット・DMG の STAT 書き込みバグ）、`Power_Up_Sequence.md`（ハンドオフ時のレジスタ表）
- SameBoy `Core/display.c`：`GB_STAT_update()`（OR＋エッジラッチ）、`mode_for_interrupt`（割り込み線と STAT ビットの分離）、LCD オン直後ライン（モード 2 は 76 ドット）、ライン 153（`ly_for_comparison` の遅延）、ライン 144（モード 2 の STAT IF を VBlank IF より先に立てる）
- Mooneye ソース（MIT）：`acceptance/ppu/hblank_ly_scx_timing-GS.s`、`acceptance/ppu/intr_2_mode0_timing_sprites.s`、`acceptance/ppu/lcdon_timing-GS.s`、`acceptance/ppu/lcdon_write_timing-GS.s`、`misc/ppu/vblank_stat_intr-C.s`、`acceptance/ppu/vblank_stat_intr-GS.s`、`acceptance/ppu/stat_irq_blocking.s`
- 現行コード：`~/workspace/musashigb/src/core/gb.c`（`ppuDot()`、`mode3Dot()`、`mode3Start()`、`updateStat()`、`blocked()`、`rd()`/`wr()`、`ioWrite` 0xFF40/0xFF41、`lineStart()`、`LCD_ON_DOT`、`MODE0_EARLY`、`FDELAY`）
