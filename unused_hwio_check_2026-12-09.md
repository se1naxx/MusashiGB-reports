# unused_hwio-C 修正コードの挙動確認 — 報告（2026-12-09）

## 結論

**変な挙動は見つからなかった。** 追加した書き込みパスは意図した条件でのみ発火し、書き→読みのラウンドトリップは全条件で期待通り。退行 0。STD 152/8/3、CGB 151/9/3、Mooneye 95/105 は維持される。

## 対象バージョン・コミット

- ツリー：`~/workspace/musashigb-ppu/`（PPU WIP、ベースは公開 0.8.7.5a main `623e664`）。変更は未コミット。
- 確認対象の修正（報告書 `~/workspace/accuracy_next_2026-12-09.md`）：
  - `src/core/gb.c` の `ioWrite` に、DMG 互換パス（`cgbHwSel()` 時）の `$FF72/$FF73/$FF75` 書き込みを追加（約 10 行）。
  - `src/test/run_testrom.c` の `hw_for_test` で `unused_hwio-C` を HW_CGB にマッピング（1 行＋コメント）。
- 今回の確認では**コードの修正はしていない**。確認のみ。新規プローブ `src/test/probe_hwio_rt.c`（untracked）を 1 本追加しただけ。

## 検証環境と実行条件

- ランナー：`src/test/run_testrom.c` を `gcc -O2` でクリーンに再ビルド（`~/workspace/.hwio-check/run_acc`）。
- マニフェスト：`tests/manifest_v0.5.0.tsv`（STD）、`tests/manifest_v0.5.0_cgb.tsv`（CGB）。各 163 本。ROM は `~/workspace/.romdir/`。
- ラウンドトリップ用プローブ：`src/test/probe_hwio_rt.c` を `gcc -O2` でビルド（`/tmp/probe_hwio_rt`）。`gb.c` を直接 include し、`ioWrite`/`ioRead` を呼ぶ。ROM は `~/workspace/.romdir/mooneye/unused_hwio-C.gb`（DMG ROM。`0x143` を条件ごとに書き換え）。
- Mealybug CGB：`~/workspace/.mealybug-cgb/run_all.py` で HW=7（CGB-C）と HW=8（CGB-D）。
- cgb-acid2：`src/test/probe_cgb_acid2.c` をビルドし、`~/workspace/user/files/cgb-acid2.gbc` を 600 フレーム実行（color_correction OFF、hardware AUTO）。
- コアセルフテスト：`src/test/test.c` をビルドして実行。
- ログ・成果物：`~/workspace/.hwio-check/`（`out/manifest_std.log`、`out/manifest_cgb.log`、`out/mealybug_c.log`、`out/mealybug_d.log`、`out/probe_hwio_rt.log`、`cgb_acid2.ppm`、`probe_hwio_rt.c`、ランナー `run_acc`）。

## 1. コード読み — 発火条件の確認

修正の発火条件を、コードから先に確認した。

- `cgbHwSel()`（`gb.c` 426 行目）は `hwSelect == HW_CGB || HW_CGB_C || HW_CGB_D` のときだけ真。HW enum は AUTO=0、DMG0=1、DMG=2、MGB=3、SGB=4、SGB2=5、CGB=6、CGB_C=7、CGB_D=8。SGB/SGB2・DMG・MGB・AUTO は別値なので、**SGB モード・DMG ハードでは発火しない**。
- `ioWrite` の構造：`if (g.cgb)` ブロック（`$FF72/$FF73/$FF75` を含み、一致すれば `return`）→ 新規の `if (cgbHwSel())` ブロック → `apuWrite` 呼び出し。`g.cgb==1` なら CGB カート側で先に処理されて戻るため、**新規ブロックに到達するのは `g.cgb==0` のときだけ**。つまり「DMG カートを CGB ハードで動かすとき」だけ。
- `emu_load_rom` で `g.cgb` はヘッダとハード選択から決まる：CGB ハードならカートの `0x143` フラグに従い、DMG 系・SGB を明示選択すれば `g.cgb=0` に強制される。
- `emu_reset` は `memset(&g, 0, sizeof g)` を行うため、`g.cgb72/73/75` はリセットで 0 に戻る。**ROM を替えれば古い値は残らない。**
- 読み側は書き側と対称：`$FF72/$FF73` は生の値、`$FF75` は `(v & 0x70) | 0x8F`。Mooneye の期待（`$FF75` は $00→$8F、$FF→$FF）と一致する。
- `$FF72/$FF73/$FF75` は APU 範囲（`$FF10–$FF40`）の外なので、`apuWrite` には届かない。新規ブロックの `return` がなくても APU には影響しないが、ブロックがあることで未マップへの落下も防いでいる。

## 2. 書き→読みラウンドトリップ — 全 13 条件、260 項目、FAIL 0

プローブで、条件ごとに ROM を読み込み直し、`$FF72/$FF73/$FF75` に `$FF`・`$00`・`$A5` を書いて読み返した。さらに `$FF72` だけ書いて `$FF73` が変わらないこと、`$FF76/$FF71/$FF74/$FF4D/$FF4F` が書き込みで変わらないことも確認した。

| 条件（hw / カート） | 期待 | 結果 |
|---|---|---|
| hw=6 CGB / DMG カート | 書き込みが残る | **PASS**。$FF72/$FF73 は $FF→$FF、$00→$00、$A5→$A5。$FF75 は $FF→$FF、$00→$8F、$A5→$AF |
| hw=7 CGB-C / DMG カート | 書き込みが残る | **PASS**（同上） |
| hw=8 CGB-D / DMG カート | 書き込みが残る | **PASS**（同上） |
| hw=0 AUTO / DMG カート | 捨てられ、読みは $FF | **PASS** |
| hw=2 DMG / DMG カート | 捨てられ、読みは $FF | **PASS** |
| hw=1 DMG0 / DMG カート | 捨てられ、読みは $FF | **PASS** |
| hw=3 MGB / DMG カート | 捨てられ、読みは $FF | **PASS** |
| hw=4 SGB / DMG カート | 捨てられ、読みは $FF | **PASS** |
| hw=5 SGB2 / DMG カート | 捨てられ、読みは $FF | **PASS** |
| hw=6 CGB / CGB カート | 書き込みが残る（`g.cgb` 側） | **PASS**（同上） |
| hw=0 AUTO / CGB カート | 書き込みが残る（`g.cgb` 側） | **PASS**（同上） |
| hw=2 DMG / CGB カート | DMG モード強制で捨てられ、読みは $FF | **PASS** |
| hw=5 SGB2 / CGB カート | DMG モード強制で捨てられ、読みは $FF | **PASS** |

- 全 13 条件 × 20 項目 = **260 項目、FAIL 0**（プローブ終了コード 0）。
- リセット直後の `g.cgb72/73/75` は全条件で 0。古い値の残留なし。
- `$FF72` だけ書いても `$FF73` は変わらず、逆も同じ。レジスタ間の漏れなし。
- `$FF76`（PCM 読み）は全条件で書き込み前後で同一。CGB ハードでは $00、DMG/SGB ハードでは $FF（未マップ）のまま。`$FF71/$FF74/$FF4D/$FF4F` も全条件で不変。

## 3. 退行確認

| 項目 | 再確認結果（今回） | 前回（accuracy_recheck） | 判定 |
|---|---|---|---|
| STD マニフェスト | **152/8/3** | 152/8/3 | ログと行単位で完全一致、退行 0 |
| CGB マニフェスト | **151/9/3** | 151/9/3 | ログと行単位で完全一致、退行 0 |
| Mooneye（STD） | **94/105** | 94/105 | 一致 |
| Mooneye（CGB） | **93/105** | 93/105 | 一致 |
| Mooneye（意図した HW 別） | **95/105** | 95/105 | STD 94 ＋ CGB マニフェストで PASS する `vblank_stat_intr-C` |
| Mealybug DMG | **24/24** | 24/24 | 両マニフェストとも FAIL 0 |
| Mealybug CGB-C（HW=7） | **11/20** | 11/20 | ログ完全一致 |
| Mealybug CGB-D（HW=8） | **17/20** | 17/20 | ログ完全一致 |
| Blargg | **全合格** | 全合格 | 両マニフェストとも Blargg 系に FAIL なし |
| dmg-acid2 | **0px** | 0px | 両マニフェストとも `diff=0/23040` |
| cgb-acid2 | **0px** | 0px | 単体 probe の PPM md5 `e92a903cf5b2c547395ab703f76442f0` が、再確認時の訂正後出力 `cgb_acid2_cc0.ppm` と完全一致 |
| コアセルフテスト | **PASS** | — | 合成 ROM `serial='OK'`、sram=8192、A000=42。ステート往復 cycles/pc/fb すべて OK。CGB 合成 color=1 dbl=1 |
| fuzz | **bad=0** | — | ランダム ROM 200 本 × 20 フレーム、異常状態 0。600 フレーム 1.07 秒（562 fps） |

- `unused_hwio-C` は STD マニフェストで PASS、CGB マニフェストで FAIL のまま。CGB マニフェストでは CGB カート構成で動かすため `$FF4D=$7E` で FAIL するのが正しい（構成の問題で、バグではない）。`boot_hwio-C` も同じ。
- `#38`（intr_2_mode0_timing_sprites）は両マニフェストで FAIL のまま。触っていない。
- Mealybug 残り 3 本（tile_sel 8px、tile_sel_win 8px、obj_size 10px）の PPM は、保存済みの lcdcPrev モデル PPM と HW=7・HW=8 とも md5 完全一致。新しい手がかりなし。

## 4. 見つかった変な挙動

**なし。** 確認した範囲では、意図しない発火・レジスタ間の漏れ・隣接レジスタへの影響・リセット時の残留・退行はすべて 0 だった。

## 5. 未解決事項と次の調査方針

- CGB マニフェスト TSV の model 変更提案（`boot_hwio-C`・`unused_hwio-C` を CGB→AUTO にし、CGB 153/7/3 とする）は、リコの判断待ちのまま。今回は TSV を変更していない。
- `#38` は未解決の FAIL のまま。SameBoy を実際にビルドしてケースごとの L を測る調査が、別途進行中。
- PPU ツリーの `#ifdef FIFO_PROBE` / `#ifdef FETCH_PROBE` はリリース前に除去が必要。今回の作業では触っていない。
- 注意：`/tmp` が満杯で `probe_cgb_acid2` の初回ビルドが失敗した。`TMPDIR=$HOME/workspace/.tmp` でビルドし直したら通った。`/tmp` は小さい tmpfs のため、大きなコンパイル時は TMPDIR をワークスペース下にすること。

## 6. リコへの報告文

リコ、unused_hwio-C の修正コードが変な挙動をしていないか、確認したよ。

- 書き込みパスが発火するのは、DMG カートを CGB ハードで動かすときだけだよ。CGB カートは従来の `g.cgb` 側で処理されるし、DMG ハード・SGB モードでは書き込みは捨てられて読みは $FF のままだよ。13 通りの条件を全部測って、260 項目、FAIL 0 だったよ。
- `$FF72/$FF73/$FF75` に書いた値は、読み返した値と一致したよ。`$FF75` は `$00`→`$8F`、`$A5`→`$AF` のマスク通りだよ。`$FF76` や `$FF4D` など隣のレジスタは、書き込みで変わらなかったよ。リセットすれば値は 0 に戻るよ。
- 退行も 0 だよ。STD 152/8/3、CGB 151/9/3、Mooneye 95/105 は維持されてるよ。Mealybug も Blargg も acid2 も変わらず、コアのセルフテストと fuzz（bad=0）も通ったよ。
- 変な挙動は見つからなかったよ。直すところはないよ。
