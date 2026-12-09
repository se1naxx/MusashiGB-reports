# PPU ツリー全テストの回し直し（2026-12-09）

## 結論

- **全部、最初から回し直した。数字はすべて最新の基準値通りだった。**
- STD **154/6/3**、CGB **153/7/3**、Mooneye（意図したハードウェア別）**97/105**、Mealybug DMG **24/24**、CGB-C **11/20**、CGB-D **17/20**、Blargg 全合格、dmg-acid2 **0px**、cgb-acid2 **0px**。
- 回帰 **0**、GATE **PASS**（両マニフェスト）。基準ログとの差分は改善も退行も 0 本。
- コアのセルフテストも OK：シリアル `OK`、ステート往復 cycles/pc/fb すべて OK、fuzz **bad=0**、600 フレーム 1.20 秒（499 fps）。
- 新しいバグは見つからなかった。コードの修正はしていない（確認のみ）。

## 対象バージョン・コミット

- ツリー：`~/workspace/musashigb-ppu/`（PPU WIP、ベースは公開 0.8.7.5a main `623e664`）。変更は未コミット（`src/core/gb.c`、`src/test/run_testrom.c`）。
- ビルド時点の `src/core/gb.c` の md5：`6b42aefdc8e7c731bd2177f79446163c`。`git diff --stat` は `gb.c` 541 行、`run_testrom.c` 6 行。
- **実行中の出来事（記録）**：テスト実行中に、並行して動いていた #38 次の調査のエージェントが、同じ PPU ツリーの `gb.c` に `#ifdef FETCHSTART_PROBE` のフック呼び出し 2 か所（`fetchStartProbeM3Start()`、`fetchStartProbeDot()`）と `src/test/probe_fetchstart.c` を追加した。`gb.c` の md5 は `d494f54f85c8e21b41201f2106723262` に変わり、diff は 541 行→547 行になった。追加分は `#ifdef` 付きのプローブだけで、製品コードの挙動には影響しない。**今回のバイナリはすべて変更前にビルドしたもの**なので、測定結果は変更前のツリー状態のもの。結果の有効性に影響はない。自分の作業ではコードを変更していない。

## 検証環境と実行条件

- 実行日時：2026-12-09 16:52〜16:58 JST（07:52〜07:58 UTC）。
- ランナーはクリーンなビルドから作り直した（`~/workspace/musashigb-ppu/` 内）：
  - `gcc -O2 -o ~/workspace/.ppu-rerun/run_acc src/test/run_testrom.c`
  - `gcc -O2 -o ~/workspace/.ppu-rerun/test_core src/test/test.c`（コアのセルフテスト＋fuzz）
  - `gcc -O2 -o ~/workspace/.ppu-rerun/probe_cgb_acid2 src/test/probe_cgb_acid2.c`（cgb-acid2 単体、色補正 OFF）
- テスト ROM：`~/workspace/.romdir/`（mooneye / blargg / blargg-sound / mealybug / dmg-acid2.gb）。
- マニフェスト：`tests/manifest_v0.5.0.tsv`（STD）、`tests/manifest_v0.5.0_cgb.tsv`（CGB）。各 163 本。ベースラインは divc0 修正時のログ `~/workspace/.ppu-odd/manifest_std.log`・`manifest_cgb.log`（154/6/3・153/7/3）。`--baseline` 付きで回した。
  - STD：`run_acc manifest tests/manifest_v0.5.0.tsv out/std --romdir ~/workspace/.romdir --baseline ~/workspace/.ppu-odd/manifest_std.log`
  - CGB：`run_acc manifest tests/manifest_v0.5.0_cgb.tsv out/cgb --romdir ~/workspace/.romdir --baseline ~/workspace/.ppu-odd/manifest_cgb.log`
- Mealybug CGB：`~/workspace/.mealybug-cgb/run_all.py` で HW=7（CGB-C モード）と HW=8（CGB-D モード）。
- Mealybug DMG：24 本を `HARDWARE=0`（AUTO→DMG）で `run_acc <rom> 600 <out>.ppm` し、`.shade` 期待画像と画素比較した。
- cgb-acid2：マニフェストには入っていない（dmg-acid2 のみ）ため、`probe_cgb_acid2` で単体確認した。`~/workspace/user/files/cgb-acid2.gbc` を 600 フレーム実行。
- ログ・成果物：`~/workspace/.ppu-rerun/`（`run_acc`、`test_core`、`probe_cgb_acid2`、`out/manifest_std.log`、`out/manifest_cgb.log`、`out/mealybug_c.log`、`out/mealybug_d.log`、`mealybug_dmg/` 24 PPM、`mealybug_c/` 24 PPM、`mealybug_d/` 24 PPM、`cgb_acid2.ppm`）。

## 1. STD マニフェスト — 154/6/3

- 再実行結果：total=163、**pass=154、fail=6、no-verdict=3、regressions=0、improved=0**。GATE: PASS。
- FAIL 6 本：`boot_div-A`、`boot_div-cgb0`、`boot_div-cgbABCDE`、`boot_regs-A`、`intr_2_mode0_timing_sprites`（#38）、`vblank_stat_intr-C`。
- no-verdict 3 本：`bootrom_dumper`、`mgb_oam_dma_halt_sprites`、`sprite_priority`（バグではない、従来通り）。
- 基準ログ `~/workspace/.ppu-odd/manifest_std.log`（154/6/3、regressions=0、improved=2）との比較：テストごとの判定は完全一致。REGRESSION 行も IMPROVED 行も 0 行。**変化なし、退行 0。**

## 2. CGB マニフェスト — 153/7/3

- 再実行結果：total=163、**pass=153、fail=7、no-verdict=3、regressions=0、improved=0**。GATE: PASS。
- FAIL 7 本：`boot_div-A`、`boot_div-cgb0`、`boot_div-cgbABCDE`、`boot_hwio-C`、`boot_regs-A`、`intr_2_mode0_timing_sprites`（#38）、`unused_hwio-C`。
- no-verdict 3 本：STD と同じ 3 本。
- 基準ログ `~/workspace/.ppu-odd/manifest_cgb.log`（153/7/3、regressions=0、improved=2）との比較：テストごとの判定は完全一致。REGRESSION 行も IMPROVED 行も 0 行。**変化なし、退行 0。**

## 3. Mooneye（意図したハードウェア別）の数え直し — 97/105

数え方の規則は従来通り、「意図したハードで測った結果で数える」：

| テスト | 数える方 | 今回の結果 |
|---|---|---|
| `boot_hwio-C` / `unused_hwio-C` | STD マニフェスト（DMG カートを CGB ハードで動かす） | STD で両方 PASS |
| `vblank_stat_intr-C` | CGB マニフェスト（CGB カート） | CGB で PASS（STD では FAIL） |
| その他（`-GS` 含む） | STD マニフェスト | — |

- STD マニフェストの Mooneye：**96 PASS** / 6 FAIL / 3 no-verdict。
- CGB マニフェストの Mooneye：**95 PASS** / 7 FAIL / 3 no-verdict。
- 意図したハード別：STD の 96 PASS に、CGB マニフェストで PASS する `vblank_stat_intr-C` を加えて **97/105**。残る意図した FAIL は 5 本（`boot_div-A`、`boot_div-cgb0`、`boot_div-cgbABCDE`、`boot_regs-A`、#38）。no-verdict 3 本。
- #38（`intr_2_mode0_timing_sprites`）は両マニフェストで FAIL のまま。触っていない。

## 4. Mealybug — DMG 24/24、CGB-C 11/20、CGB-D 17/20

- DMG（HW=0、`.shade` 期待画像と比較）：24 本すべて diff=0。**24/24 PASS。**
- CGB-C モード（HW=7）：期待画像 CGB-C に対して **11/20 PASS**、CGB-D に対して 16/20。
- CGB-D モード（HW=8）：期待画像 CGB-D に対して **17/20 PASS**、CGB-C に対して 10/20。
- 残り 3 本は両モードとも同じ FAIL のまま：
  - `m3_lcdc_tile_sel_change` 8px
  - `m3_lcdc_tile_sel_win_change` 8px
  - `m3_lcdc_obj_size_change` 10px
- 残り 3 本の PPM は、保存済みの lcdcPrev モデル PPM（`~/workspace/.mealybug-cgb/lcdcPrev_model_2026-12-09/ppm_cl7/`、`ppm_cl8/`）と md5 が完全一致。**新しい手がかりなし。**
- 測定不能の 4 本（CGB 期待画像なし：`m3_lcdc_win_en_change_multiple_wx`、`m3_wx_4_change`、`m3_wx_5_change`、`m3_wx_6_change`）は今回も NO-CGB-EXPECTED のまま。

## 5. Blargg — 全合格

- STD・CGB 両マニフェストとも、blargg-cpu 6 本＋singles 13 本＋cgb-singles 12 本＋dmg-sound 1 本＋cgb-sound 1 本＝**33 本で FAIL 0**。
- 内訳：`cpu_instrs`、`instr_timing`、`mem_timing`、`mem_timing-2`、`halt_bug`、`interrupt_time`、サウンド singles 01〜12、CGB サウンド singles 01〜12、`dmg_sound`、`cgb_sound`、すべて PASS。

## 6. acid2 — dmg 0px、cgb 0px

- dmg-acid2：両マニフェストとも `diff=0/23040` で PASS。**0px。**
- cgb-acid2：マニフェストには入っていないので単体で確認した。`probe_cgb_acid2`（色補正 OFF、hardware AUTO、600 フレーム）の PPM の md5 は **`e92a903cf5b2c547395ab703f76442f0`** で、再確認時のベースラインと完全一致。**cgb-acid2 0px。**

## 7. コアのセルフテスト＋fuzz — OK

`test_core`（`src/test/test.c`）の実行結果：

```
pc=01AC serial='OK' sram=8192 A000=42
state size=274840 load=1
roundtrip cycles OK, pc OK, fb OK (c0=2106724)
CGB: color=1 dbl=1 KEY1 via serial=FE pc=01B7
fuzz done bad=0
600 frames in 1.20s (499 fps)
```

- 合成 ROM のシリアル `OK`、SRAM 8192、ステート往復 cycles/pc/fb すべて OK、CGB 合成 ROM は color=1・倍速=1。
- fuzz：200 ROM × 20 フレーム、**bad=0**。
- 600 フレーム 1.20 秒（499 fps）。速度はこの実行環境での測定値で、他条件との比較には使わない。
- 観測メモ：`state size=274840` は、以前のメイン側の実行で出た 274808 より 32 バイト大きい。PPU WIP で GB 構造体にフィールドが増えたためと思われる（往復は OK、load=1）。退行ではない。

## 8. 修正前後の比較まとめ

| 項目 | 基準値（divc0 修正時） | 今回の回し直し | 変化 |
|---|---|---|---|
| STD マニフェスト | 154/6/3 | **154/6/3** | 変化なし、退行 0 |
| CGB マニフェスト | 153/7/3 | **153/7/3** | 変化なし、退行 0 |
| Mooneye（STD） | 96/105 | **96/105** | 変化なし |
| Mooneye（CGB） | 95/105 | **95/105** | 変化なし |
| Mooneye（意図した HW 別） | 97/105 | **97/105** | 変化なし、#38 は未修正 |
| Mealybug DMG | 24/24 | **24/24** | 変化なし |
| Mealybug CGB-C | 11/20 | **11/20** | 変化なし |
| Mealybug CGB-D | 17/20 | **17/20** | 変化なし |
| Blargg | 全合格 | **全合格** | 変化なし |
| dmg-acid2 | 0px | **0px** | 変化なし |
| cgb-acid2 | 0px | **0px** | 変化なし |
| コア fuzz | bad=0 | **bad=0** | 変化なし |

## 9. 回帰テスト結果

- STD：基準ログとの差分は 0 本。退行 0、改善 0。GATE: PASS。
- CGB：基準ログとの差分は 0 本。退行 0、改善 0。GATE: PASS。
- Mealybug 残り 3 本の PPM は保存済みセットと md5 完全一致。
- acid2 は dmg・cgb ともベースライン PPM と md5 完全一致（cgb は `e92a903c…`）。
- コアのセルフテスト・fuzz も OK。

## 10. 未解決事項と次の調査方針

- 残る Mooneye の意図した FAIL 5 本：`boot_div-A`、`boot_div-cgb0`、`boot_div-cgbABCDE`、`boot_regs-A`、#38。方針は従来通り。
  - `boot_div-cgb0` / `boot_div-cgbABCDE` はモデル分離が必要で、リコが分離しないと決定済み。やらない。
  - `boot_div-A` / `boot_regs-A` は AGB モデルがなく、リコが入れないと決定済み。やらない。
  - #38 は画素遅延＋終了ゲートの組み合わせが原因と判明し、次の調査（SameBoy obj_size、プローブ測定）が別途進行中。今回の作業では触っていない。
- Mealybug 残り 3 本（tile_sel 8px、tile_sel_win 8px、obj_size 10px）は理由の分かる FAIL のまま。実機での追加実験が必要。
- CGB マニフェスト TSV の `boot_hwio-C` / `unused_hwio-C` の model 変更提案は、リコの判断待ち。今回の回し直しでは TSV は変更していない。
- PPU ツリーの `#ifdef FIFO_PROBE` / `#ifdef FETCH_PROBE`（今回さらに `#ifdef FETCHSTART_PROBE` が追加された）はリリース前に除去が必要。今回の作業では触っていない。
- 0.8.8 の準備（プローブ除去、PPU マージ、PR 作成）は別途進行中。今回の回し直しはその前の基準値確認で、PR 作成やリリース確定とは別。

## 11. リコへの報告文

リコ、PPU ツリーのテスト、裏で全部回し直したよ。

- STD は **154/6/3**、CGB は **153/7/3**、Mooneye は **97/105**、Mealybug は DMG **24/24**、CGB-C **11/20**、CGB-D **17/20**、Blargg は全合格、acid2 は dmg・cgb とも **0px** だよ。
- 基準値と数字は全部合ってたよ。退行は 0、GATE は PASS だよ。
- コアのセルフテストも OK だよ。シリアル OK、ステート往復 OK、fuzz は **bad=0**、600 フレーム 1.20 秒だよ。
- 新しいバグは見つからなかったよ。#38 も Mealybug の残り 3 本も、理由の分かる FAIL のままだよ。
- 一つだけ記録しておくね。テストを回してる途中で、並行してた #38 の調査が PPU ツリーにプローブを 2 か所追加したよ。追加分は `#ifdef` 付きのプローブだけで、今回のバイナリは追加前にビルドしたものだから、測定結果には影響ないよ。
