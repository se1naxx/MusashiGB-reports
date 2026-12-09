# Mooneye 以外の全スコア — 最初からの確認し直し（2026-12-09）

## 結論

- **全部、最初から確認し直した。数字はすべて前回の報告通りだった。**
- STD **152/8/3**、CGB **151/9/3**、Mooneye（意図したハードウェア別）**95/105**、Mealybug DMG **24/24**、CGB-C **11/20**、CGB-D **17/20**、Blargg 全合格、dmg-acid2 **0px**、cgb-acid2 **0px**。
- 回帰 **0**。修正前（STD 151/9/3、CGB 151/9/3、Mooneye 94/105）と比べた変化は、STD の `unused_hwio-C` が FAIL→PASS になった 1 本だけ。
- 新しいバグは見つからなかった。コードの修正はしていない（確認のみ）。

## 対象バージョン・コミット

- ツリー：`~/workspace/musashigb-ppu/`（PPU WIP、ベースは公開 0.8.7.5a main `623e664`）。変更は未コミットで、前回と同じ 2 ファイル（`src/core/gb.c`、`src/test/run_testrom.c`）。
- 変更内容（前回の報告 `accuracy_next_2026-12-09.md` と同じ）：`gb.c` の `ioWrite` に DMG 互換パス（`cgbHwSel()` 時）の `$FF72/$FF73/$FF75` 書き込みを追加。`run_testrom.c` の `hw_for_test` で `unused_hwio-C` を HW_CGB にマッピング（1 行＋コメント）。

## 検証環境と実行条件

- ランナーはクリーンなビルドから作り直した：`gcc -O2 -o ~/workspace/.acc-recheck/run_acc src/test/run_testrom.c`（`~/workspace/musashigb-ppu/` 内）。前回のバイナリ（`~/workspace/.acc-next/run_acc`）は使い回していない。
- テスト ROM：`~/workspace/.romdir/`（mooneye / blargg / blargg-sound / mealybug / dmg-acid2.gb）。
- マニフェスト：`tests/manifest_v0.5.0.tsv`（STD）、`tests/manifest_v0.5.0_cgb.tsv`（CGB）。各 163 本。
  - STD：`run_acc manifest tests/manifest_v0.5.0.tsv out/std --romdir ~/workspace/.romdir`
  - CGB：`run_acc manifest tests/manifest_v0.5.0_cgb.tsv out/cgb --romdir ~/workspace/.romdir`
- Mealybug CGB：`~/workspace/.mealybug-cgb/run_all.py` で HW=7（CGB-C モード）と HW=8（CGB-D モード）を回した。
- cgb-acid2：マニフェストには入っていない（dmg-acid2 のみ）ため、単体で確認した。`~/workspace/user/files/cgb-acid2.gbc` を 600 フレーム実行。
- ログ・成果物：`~/workspace/.acc-recheck/`（`out/manifest_std.log`、`out/manifest_cgb.log`、`out/mealybug_c.log`、`out/mealybug_d.log`、`cgb_acid2.ppm`、`cgb_acid2_cc0.ppm`、`dmg_acid2_single.ppm`、ランナー `run_acc`、`probe_cgb_acid2`）。

## 1. STD マニフェスト — 152/8/3

- 再実行結果：total=163、**pass=152、fail=8、no-verdict=3**。
- FAIL 8 本：`boot_div-A`、`boot_div-S`、`boot_div-cgb0`、`boot_div-cgbABCDE`、`boot_div2-S`、`boot_regs-A`、`intr_2_mode0_timing_sprites`（#38）、`vblank_stat_intr-C`。
- 前回の `manifest_std_hw.log` と行単位で比較したところ、テストごとの判定は完全一致。違うのは前回ログにあった `--baseline` 比較行（IMPROVED 5 行、`regressions=0 improved=5`、`GATE: PASS`）だけで、今回は `--baseline` なしで回したため出ていない。
- 修正前のベースライン `manifest_std_base.log`（151/9/3）と比べた変化は **`unused_hwio-C` FAIL→PASS の 1 本だけ**。退行 0。

## 2. CGB マニフェスト — 151/9/3

- 再実行結果：total=163、**pass=151、fail=9、no-verdict=3**。
- FAIL 9 本：`boot_div-A`、`boot_div-S`、`boot_div-cgb0`、`boot_div-cgbABCDE`、`boot_div2-S`、`boot_hwio-C`、`boot_regs-A`、`intr_2_mode0_timing_sprites`（#38）、`unused_hwio-C`。
- 前回の `manifest_cgb_hw.log` と行単位で比較したところ、テストごとの判定は完全一致（違うのは `--baseline` 比較行だけ）。
- 修正前のベースライン `manifest_cgb_base.log`（151/9/3）ともテストごとの判定は完全一致。**変化なし、退行 0。**

## 3. Mooneye（意図したハードウェア別）の数え直し — 95/105

数え方の規則は前回報告 §2 の通り、「意図したハードで測った結果で数える」：

| テスト | 数える方 | 今回の結果 |
|---|---|---|
| `boot_hwio-C` / `unused_hwio-C` | STD マニフェスト（DMG カートを CGB ハードで動かす） | 両方 PASS |
| `vblank_stat_intr-C` | CGB マニフェスト（CGB カート） | PASS |
| その他（`-GS` 含む） | STD マニフェスト | — |

- STD マニフェストの Mooneye：94 PASS / 8 FAIL / 3 no-verdict。
- CGB マニフェストの Mooneye：93 PASS / 9 FAIL / 3 no-verdict。
- 意図したハード別：STD の 94 PASS に、CGB マニフェストで PASS する `vblank_stat_intr-C` を加えて **95/105**。残る意図した FAIL は 7 本（`boot_div-A`、`boot_div-S`、`boot_div-cgb0`、`boot_div-cgbABCDE`、`boot_div2-S`、`boot_regs-A`、#38）。no-verdict 3 本（`bootrom_dumper`、`mgb_oam_dma_halt_sprites`、`sprite_priority`）。
- #38（`intr_2_mode0_timing_sprites`）は両マニフェストで FAIL のまま。触っていない。

## 4. Mealybug — DMG 24/24、CGB-C 11/20、CGB-D 17/20

- DMG：両マニフェストとも mealybug 24 本中 FAIL 0。**24/24**。
- CGB-C モード（HW=7）：期待画像 CGB-C に対して **11/20 PASS**、CGB-D に対して 16/20。
- CGB-D モード（HW=8）：期待画像 CGB-D に対して **17/20 PASS**、CGB-C に対して 10/20。
- 残り 3 本は両モードとも同じ FAIL のまま：
  - `m3_lcdc_tile_sel_change` 8px
  - `m3_lcdc_tile_sel_win_change` 8px
  - `m3_lcdc_obj_size_change` 10px
- 残り 3 本の PPM は、保存済みの lcdcPrev モデル PPM（`~/workspace/.mealybug-cgb/lcdcPrev_model_2026-12-09/ppm_cl7/`、`ppm_cl8/`）と md5 が完全一致。**新しい手がかりなし。** 実機実験が必要という判断は変わらない。
- 測定不能の 4 本（CGB 期待画像なし：`m3_lcdc_win_en_change_multiple_wx`、`m3_wx_4_change`、`m3_wx_5_change`、`m3_wx_6_change`）は今回も NO-CGB-EXPECTED のまま。

## 5. Blargg — 全合格

- STD・CGB 両マニフェストとも、blargg-cpu 6 本＋singles 13 本＋cgb-singles 12 本＝31 本で **FAIL 0**。
- 内訳：`cpu_instrs`、`instr_timing`、`mem_timing`、`mem_timing-2`、`halt_bug`、`interrupt_time`、サウンド singles 01〜12、CGB サウンド singles 01〜12、すべて PASS。

## 6. acid2 — dmg 0px、cgb 0px

- dmg-acid2：両マニフェストとも `diff=0/23040` で PASS。単体実行（600 フレーム）の PPM も、公開 0.8.7.5a のベースライン `~/workspace/musashigb/tests/baseline_v0.5.0_ppm/acid2_dmg-acid2.ppm` と md5 が完全一致（`adf8e67c20c18fd3617d8fff0d080d61`）。
- cgb-acid2：マニフェストには入っていないので単体で確認した。ここで一度つまずいたので、経緯を残す。
  - 最初に `run_testrom` 単体モード（`HARDWARE=6`、600 フレーム）で回した PPM は、ベースラインと md5 が合わなかった（`1fadaa8e…` 対 `e92a903c…`）。画素差は 19667/23040 もあった。
  - 調べたところ、色のヒストグラム（画素数）は完全に一致していた。違うのはパレットの掛かり方だけだった：自分の PPM は白が (240,240,240)、ベースラインは (255,255,255)。つまり描画内容は同じで、色補正の有無だけが違った。
  - 原因：ベースラインは `probe_cgb_acid2`（`~/workspace/musashigb/src/test/probe_cgb_acid2.c`）で作られており、`color_correction` を OFF にしてある。`run_testrom` 単体モードは色補正 ON のままだった。
  - やり直し：同じ probe を PPU ツリーの `gb.c` でビルドし直し（`~/workspace/.acc-recheck/probe_cgb_acid2`、color_correction OFF、hardware AUTO、600 フレーム）、600 フレーム実行した。結果の md5 は **`e92a903cf5b2c547395ab703f76442f0`** で、4 箇所のベースライン PPM（公開 0.8.7.5a、`~/.manifest-0875/`、`~/.ppu-logs/frames/` の 2 本）すべてと完全一致。**cgb-acid2 0px。**
  - ベースラインの色はリファレンス PNG（`~/workspace/user/files/cgb-acid2-reference.png`）の色と一致しているので、0px はリファレンスに対する 0px でもある。

## 7. 修正前後の比較まとめ

| 項目 | 修正前 | 今回の再確認 | 変化 |
|---|---|---|---|
| STD マニフェスト | 151/9/3 | **152/8/3** | `unused_hwio-C` が +1、退行 0 |
| CGB マニフェスト | 151/9/3 | **151/9/3** | 変化なし、退行 0 |
| Mooneye（STD） | 93/105 | **94/105** | `unused_hwio-C` が +1 |
| Mooneye（CGB） | 93/105 | **93/105** | 変化なし |
| Mooneye（意図した HW 別） | 94/105 | **95/105** | 目標到達、#38 は未修正 |
| Mealybug DMG | 24/24 | **24/24** | 変化なし |
| Mealybug CGB-C | 11/20 | **11/20** | 変化なし |
| Mealybug CGB-D | 17/20 | **17/20** | 変化なし |
| Blargg | 全合格 | **全合格** | 変化なし |
| dmg-acid2 | 0px | **0px** | 変化なし |
| cgb-acid2 | 0px | **0px** | 変化なし |

## 8. 回帰テスト結果

- STD：修正前ベースラインとの差分は改善 1 本（`unused_hwio-C`）のみ、退行 0。
- CGB：修正前ベースラインとテストごとの判定が完全一致、退行 0。
- Mealybug 残り 3 本の PPM は保存済みセットと md5 完全一致。
- acid2 は dmg・cgb ともベースライン PPM と md5 完全一致。
- 今回のマニフェスト実行は `--baseline` なしで回したため、`regressions=` / `GATE:` の行はログに出ていない。退行の有無は、修正前ベースラインのログとの行単位の差分で直接確認した（上記の通り 0）。

## 9. 未解決事項と次の調査方針

- 残る Mooneye の意図した FAIL 7 本：`boot_div-A`、`boot_div-S`、`boot_div-cgb0`、`boot_div-cgbABCDE`、`boot_div2-S`、`boot_regs-A`、#38（`intr_2_mode0_timing_sprites`）。方針は前回報告と同じ。
  - `boot_div-cgb0` / `boot_div-cgbABCDE` はモデル分離が必要で、リコが分離しないと決定済み。やらない。
  - `boot_div-A` / `boot_regs-A` は AGB モデルがなく、リコ未決定。
  - `boot_div-S` / `boot_div2-S` は SGB ブート ROM のヘッダ依存 divc0 の調査が必要。未着手。
  - #38 は実機実験が必要。SameBoy の調査（別作業）が進行中。
- Mealybug 残り 3 本（tile_sel 8px、tile_sel_win 8px、obj_size 10px）は理由の分かる FAIL のまま。実機での追加実験が必要。
- CGB マニフェスト TSV の `boot_hwio-C` / `unused_hwio-C` の model 変更提案（CGB→AUTO、CGB 153/7/3）は、前回報告の通りリコの判断待ち。今回の再確認では TSV は変更していない。
- PPU ツリーの `#ifdef FIFO_PROBE` / `#ifdef FETCH_PROBE` はリリース前に除去が必要。今回の作業では触っていない。
- cgb-acid2 はマニフェストに入っていない（dmg-acid2 のみ）。今回のように単体で probe を回す必要がある。マニフェストに入れるかどうかは別途検討。

## 10. リコへの報告文

リコ、Mooneye 以外のスコア、全部最初から確認し直したよ。

- STD は **152/8/3**、CGB は **151/9/3**、Mooneye は **95/105**、Mealybug は DMG **24/24**、CGB-C **11/20**、CGB-D **17/20**、Blargg は全合格、acid2 は dmg・cgb とも **0px** だよ。
- 前回の報告と数字は全部合ってたよ。退行は 0。修正前と比べた変化は、STD の `unused_hwio-C` が 1 本 PASS になっただけだよ。
- cgb-acid2 だけ一度つまずいたよ。最初に回した PPM がベースラインと合わなくて、調べたら色補正の ON/OFF の違いだけだったよ。描画内容は同じで、パレットの掛かり方が違っただけだよ。色補正 OFF で回し直したら、ベースラインと md5 がぴったり合ったよ。0px だよ。
- 新しいバグは見つからなかったよ。#38 も Mealybug の残り 3 本も、理由の分かる FAIL のままだよ。
