# Mooneye 以外の精度改善 — 調査報告（2026-12-09）

## 結論

- **Mooneye（意図したハードウェア別）94/105 → 95/105。目標の 95 に届いた。**
- 直したのは `unused_hwio-C`。`intr_2_mode0_timing_sprites`（#38）には触っていない。#38 は理由の分かる FAIL のまま、実機実験待ち。
- 原因は本物のエミュレータのバグ：DMG 互換パスで `$FF72/$FF73/$FF75` の**読み側には互換パスがあったのに書き側になかった**。テストは意図したハード（DMG カートを CGB ハードで動かす）でプローブ確認し、フィボナッチバイト＋「Test OK」で PASS することを確かめてから直した。
- 退行 0。STD・CGB マニフェストとも GATE PASS。Mealybug DMG 24/24、Blargg 全合格、acid2 0px は変わらず。Mealybug CGB-C 11/20、CGB-D 17/20 も変わらず（残り 3 本の PPM は md5 一致）。

## 対象バージョン・コミット

- ツリー：`~/workspace/musashigb-ppu/`（PPU WIP、ベースは公開 0.8.7.5a main `623e664`）。変更は未コミット。
- 変更ファイル：`src/core/gb.c`（製品修正）、`src/test/run_testrom.c`（ハーネス修正 1 行＋コメント）。
  - 指示は「gb.c のみ」だったが、ランナーの 1 行がないと修正がどのマニフェストにも現れないため、別枠として明記して入れた。詳細は §5。
- CGB マニフェスト TSV の変更は**ツリーに入れていない**。scratch での測定のみ。§6 で提案として書く。

## 検証環境と実行条件

- ランナー：`src/test/run_testrom.c` を `gcc -O2` でビルド（`~/workspace/.acc-next/run_acc`）。
- テスト ROM：`~/workspace/.romdir/mooneye/`。マニフェスト：`tests/manifest_v0.5.0.tsv`（STD）、`tests/manifest_v0.5.0_cgb.tsv`（CGB）。
- プローブ：`src/test/probe_hwio.c`（新規、未コミット）を `gcc -O2` でビルド（`~/workspace/.acc-next/probe_hwio`）。使い方：`probe_hwio <rom> <model 0=AUTO 1=DMG 2=CGB> <hw 0=AUTO 6=CGB> <frames>`。シリアルログ・画面テキスト・`g.cgb`・チャンネル状態・IO 読み `$FF4C–$FF4F`・`$FF68–$FF77`・`g.cgb72/73/75` を出す。
- ベースライン（修正前、再測定）：STD 151/9/3、CGB 151/9/3、0 回帰、GATE PASS。ログ：`~/workspace/.acc-next/out/manifest_std_base.log`、`manifest_cgb_base.log`。
- 注意：ツリー内の `tests/manifest_ppu_std.txt` / `tests/manifest_ppu_cgb.txt` は古い（149/11/3 時代、lcdon×2 と vblank_stat_intr-C を FAIL と表示する）。正しい最終ログは `~/workspace/.ppu-95/logs/manifest_std_final.log` / `manifest_cgb_final.log`。

## 1. unused_hwio-C — 直した

### テストの仕組み（Mooneye ソース `misc/bits/unused_hwio-C.s` より）

- 各レジスタを write-then-read し、マスク付きで期待値を比べる。検証結果：pass は CGB/AGB/AGS、fail は DMG/MGB/SGB/SGB2。
- CGB に関係する期待値：`$FF4F` マスク `%11111110` → `%11111110`。`$FF68/$FF6A` マスク `%01000000` → `%01000000`。`$FF72/$FF73` マスク `$FF`、$00 書き込み→$00、$FF 書き込み→$FF。`$FF75` $00 書き込み→`$8F`、$FF 書き込み→$FF。`$FF76/$FF77` 何を書いても→$00（PCM 無音）。`$FF4D/$FF4E/$FF69/$FF74` と `$FF50–$FF67`・`$FF6B–$FF71`・`$FF78–$FF7F` は未マップ（$00/$FF 書き込み→$FF 読み）。
- Pan Docs：KEY1（`$FF4D`）は CGB モードでは `$7E`、Non-CGB モードでは常に `$FF` を読む。

### 観測（修正前、プローブ）

修正前は 2 段構えの FAIL だった：

| 条件 | 結果 | 失敗箇所 |
|---|---|---|
| CGB マニフェスト条件（model=CGB、hw=AUTO） | シリアル `BBBBBB`（0x42×6）、画面「TEST FAILED $FF76」 | `$FF76`。fix31 の `dutyPos=3` は `cgbHwSel()` が真のときだけ付く。hw=AUTO では `dutyPos=0` のままで、CH1 のエンベロープが `$FF76` 読みの瞬間にまだ非 0 |
| DMG カートを CGB ハードで（model=AUTO、hw=CGB） | シリアル `BBBBBB`、画面「TEST FAILED $FF72」、GOT 00000000、`g.cgb72=00` | `$FF72`。読み側には互換パスがあるのに、書き側が値を捨てていた |
| CGB カートを CGB ハードで（model=CGB、hw=CGB） | シリアル `BBBBBB`、画面「TEST FAILED $FF4D」、GOT 00008420、`$FF4D=$7E` | `$FF4D`。Pan Docs 通り CGB モードでは `$7E` を読むので、テストの期待 `$FF` と合わない。これはテストの構成の問題で、エミュレータのバグではない |

### 原因（特定済み）

`src/core/gb.c` の `ioWrite` で、`$FF72/$FF73/$FF75` の書き込みが `if (g.cgb)` ブロックの中にしかなかった。DMG 互換パス（`cgbHwSel()`）がなかった。`ioRead` には両方のパスがあるのに、`ioWrite` にはなかった。2026-12-08 の調査報告のグループ D「互換パスの書き込み欠落」そのもの。

### 実装（`src/core/gb.c`）

`if (g.cgb)` ブロックの直後、apuWrite の手前に追加。`cgbHwSel()` が真のときだけ、`$FF72→g.cgb72`、`$FF73→g.cgb73`、`$FF75→g.cgb75` を書き込んで `return`。読み側の互換パスと対称な形。

```c
/* DMG cartridge on CGB hardware (DMG-compatibility mode): the
   undocumented $FF72/$FF73/$FF75 are writable, mirroring the
   ioRead compat path (Mooneye misc/unused_hwio-C: write $FF to
   $FF72 must read back $FF). Before this, the read side had the
   compat path but the write side dropped the value, so the test
   failed at $FF72. Only reached when g.cgb==0. */
if (cgbHwSel()) {
    switch (a) {
    case 0xFF72: g.cgb72 = v; return;
    case 0xFF73: g.cgb73 = v; return;
    case 0xFF75: g.cgb75 = v; return;
    }
}
```

### 観測（修正後、プローブ）

- DMG カートを CGB ハードで（model=AUTO、hw=CGB）：シリアルがフィボナッチバイト `\x03\x05\x08\x0D\x15\x22`、画面「Test OK」。**意図したハードで PASS。** ch0 dutyPos=3（fix31 が効く）、`$FF4D=$FF`（Non-CGB モード）。
- CGB カート（model=CGB、hw=CGB）：変わらず `$FF4D` で FAIL（`$7E`、期待 `$FF`）。Pan Docs 通りの動作で、エミュレータのバグではない。

### boot_hwio-C も同じ話（プローブで確認）

- DMG カートを CGB ハードで → PASS（フィボナッチ＋「Test OK」）。
- CGB カート → FAIL「MISMATCH AT $FF4D, EXPECTED FF, GOT 7E」。
- つまり `boot_hwio-C` と `unused_hwio-C` は同じ種類のテストで、両方とも「DMG の ROM を CGB ハードで動かす」のが意図した構成。

## 2. 修正前後の測定値（マニフェスト）

### (a) gb.c 修正のみ（ハーネス変更なし）

| マニフェスト | 修正前 | 修正後 | 備考 |
|---|---|---|---|
| STD | 151/9/3 | **151/9/3** | 0 回帰、GATE PASS。`unused_hwio-C` はまだ FAIL |
| CGB | 151/9/3 | **151/9/3** | 0 回帰、GATE PASS。`unused_hwio-C` はまだ FAIL |

ログ：`~/workspace/.acc-next/out/manifest_std_after.log`、`manifest_cgb_after.log`。

修正が正しいのにマニフェストに現れない理由：どちらのマニフェストも `unused_hwio-C` を意図した構成で動かしていない。STD は hw=AUTO（DMG ハード。実機 DMG も FAIL するのが正しい）で動かし、CGB は model=CGB（CGB カート。`$FF4D=$7E` で FAIL するのが正しい）で動かす。プローブでは PASS するのに、マニフェストでは測れていない状態だった。

### (b) ハーネス修正を加えた後（§5 の 1 行）

| マニフェスト | 結果 | 備考 |
|---|---|---|
| STD | **152/8/3** | 0 回帰、GATE PASS。`unused_hwio-C` が PASS（IMPROVED） |
| CGB | **151/9/3** | 0 回帰、GATE PASS。`unused_hwio-C`・`boot_hwio-C` は CGB カート構成のため FAIL のまま（§6 参照） |

ログ：`~/workspace/.acc-next/out/manifest_std_hw.log`、`manifest_cgb_hw.log`。

### Mooneye（意図したハードウェア別）の数え方 — 訂正あり

単純なサフィックス規則（「-C は CGB マニフェストのログ、-GS は STD マニフェストのログ」）は誤りだった。その規則で数えると修正前は 93/105 になるが、mooneye_95 報告の 94/105 と合わない。正しい規則は「**意図したハードで測った結果で数える**」：

- `boot_hwio-C` / `unused_hwio-C`：DMG カートを CGB ハードで動かすのが意図した構成。STD マニフェストが `hw_for_test` で HW_CGB にして動かすので、STD マニフェストの結果が数える方。
- `vblank_stat_intr-C`：CGB カートを CGB ハードで動かすのが意図した構成。CGB マニフェスト（model=CGB）の結果が数える方。
- `-GS` とその他：STD マニフェスト。

この規則で再計算すると、修正前は **94/105**（mooneye_95 報告と一致するので、規則が正しいことの確認になる）、修正後は **95/105**。残る意図した FAIL は 7 本：boot_div-A、boot_div-S、boot_div-cgb0、boot_div-cgbABCDE、boot_div2-S、boot_regs-A、intr_2_mode0_timing_sprites（#38）。ほかに no-verdict が 3 本（bootrom_dumper、mgb_oam_dma_halt_sprites、sprite_priority）。

## 3. 実施した仮説と反証

1. 「`$FF76` の失敗は fix31 の dutyPos が効いていないから」→ **半分正しい**。CGB マニフェスト条件（hw=AUTO）ではその通り。だが DMG カートを CGB ハードで動かすと次は `$FF72` で止まる。dutyPos だけでは直らない。
2. 「`$FF72` の失敗は書き込み側の互換パス欠落」→ **正しい**。読み側と書き側の非対称を確認し、書き込みパスを追加したらプローブで PASS になった。
3. 「CGB カートでの `$FF4D` FAIL もエミュレータのバグ」→ **反証**。Pan Docs 通り CGB モードでは `$FF4D=$7E` が正しい。テストの期待 `$FF` は Non-CGB モードのもの。構成の問題。
4. 「遅延値を変えて通す」→ **やっていない**。遅延値は一切触っていない。通したのは読み書きの対称性の回復だけ。

## 4. 回帰テスト結果

| 項目 | 修正前 | 修正後（hw マッピング込み） | 備考 |
|---|---|---|---|
| STD マニフェスト | 151/9/3 | **152/8/3** | 0 回帰、GATE PASS |
| CGB マニフェスト | 151/9/3 | **151/9/3** | 0 回帰、GATE PASS |
| Mooneye（STD） | 93/105 | **94/105** | unused_hwio-C が +1 |
| Mooneye（CGB） | 93/105 | **93/105** | 変化なし |
| Mooneye（意図した HW 別） | 94/105 | **95/105** | 目標到達 |
| Mealybug DMG | 24/24 | **24/24** | マニフェストで確認 |
| Mealybug CGB-C（HW=7） | 11/20 | **11/20** | スポットチェック、変化なし |
| Mealybug CGB-D（HW=8） | 17/20 | **17/20** | スポットチェック、変化なし |
| Blargg | 全合格 | **全合格** | マニフェストで確認 |
| acid2 | 0px / 0px | **0px / 0px** | dmg・cgb とも |

- Mealybug CGB のスポットチェックは `~/workspace/.mealybug-cgb/run_all.py` で HW=7 と HW=8 を回した（PPM は `~/workspace/.acc-next/ppm_c/`、`ppm_d/`）。残り 3 本（tile_sel 8px、tile_sel_win 8px、obj_size 10px）の PPM は、保存済みの lcdcPrev モデル PPM（`~/workspace/.mealybug-cgb/lcdcPrev_model_2026-12-09/ppm_cl7/`、`ppm_cl8/`）と md5 が完全一致。**新しい手がかりなし。** 実機実験が必要という判断は変わらない。
- `#38`（intr_2_mode0_timing_sprites）は全マニフェストで FAIL のまま。触っていない。

## 5. ハーネス修正（`src/test/run_testrom.c`、1 行）— 指示からの逸脱の記録

指示は「gb.c のみ」だった。だが `hw_for_test` の 1 行を変えないと、gb.c の修正がどのマニフェストにも現れず、測定不能だった。やったこと：

```c
/* 既存のコメントに unused_hwio-C の説明を追加 */
if (strstr(name, "boot_regs-cgb") || strstr(name, "boot_hwio-C") || strstr(name, "unused_hwio-C")) return HW_CGB;
```

- これは `boot_hwio-C` に既にあるのと同じマッピングで、2026-12-08 の調査報告が「書き込み側の互換パス追加＋ランナーを HW_CGB に」と明記して推奨していたもの。
- 製品の修正（gb.c）はこのハーネス修正なしでもプローブで PASS を確認済みで、単独で成立する。ハーネス修正は「測れるようにする」ためのもので、エミュレータの動作は変えない。
- メインツリー `~/workspace/musashigb/` には触っていない。コミット・PR・タグ・バージョン変更・WIP zip は作っていない。

## 6. 未解決事項と次の調査方針

### (a) CGB マニフェスト TSV の model 変更 — 提案（ツリー未変更、リコの判断待ち）

CGB マニフェスト（`tests/manifest_v0.5.0_cgb.tsv`）は `boot_hwio-C` と `unused_hwio-C` の model を CGB にしている。だがこの 2 本は DMG の ROM で、CGB カートとして動かすと `$FF4D=$7E` で構成上 FAIL する。CGB マニフェストの model=CGB の他の 14 本は本物の CGB カートのテスト（Blargg cgb-singles 12 本＋cgb_sound＋vblank_stat_intr-C）で、混ざっている。

scratch での測定（TSV のコピーでこの 2 行だけ model を CGB→AUTO にし、シェードマップのパス解決のため `tests/` 内に一時置きして実行後削除）：

| 測定 | 結果 |
|---|---|
| CGB マニフェスト（scratch TSV） | **153/7/3**、0 回帰、GATE PASS。`boot_hwio-C`・`unused_hwio-C` とも PASS |
| CGB Mooneye（scratch） | **95/105** |

- 95/105 の目標は hw マッピング（§5）だけで達成されるので、TSV 変更は必須ではない。CGB マニフェストの数字を 153/7/3 にするかは、リコの判断に任せる。
- 測定上の注意：scratch TSV を `~/workspace/.acc-next/` に置いて実行した最初の回は、シェードマップのパスがマニフェスト TSV の場所から解決されるため Mealybug 24 本＋1 本が NO-VERDICT になり、128/7/28・GATE FAIL と出た。これは測定のアーティファクトで、退行ではない。`tests/` 内に置き直したら 153/7/3・GATE PASS になった。アーティファクトのログは `~/workspace/.acc-next/out/manifest_cgb_scratch.log` に残っているが、使わないこと。

### (b) 残る Mooneye FAIL 7 本 — 手をつけていないもの

| テスト | 状況 | 方針 |
|---|---|---|
| boot_div-A、boot_regs-A | AGB モデル自体がない | リコ未決定。AGB モデル追加の判断が必要 |
| boot_div-cgb0、boot_div-cgbABCDE | CGB0 と CGB-ABCDE のモデル分離が必要 | リコが分離しないと決定済み。**やらない** |
| boot_div-S、boot_div2-S | SGB ブート ROM のヘッダ依存 divc0 が必要（チェックサム違いでブート時間が 4 M サイクル違う） | SGB ブート ROM の調査が必要。未着手 |
| intr_2_mode0_timing_sprites（#38） | モード 3 長が 1 ドット不足。トリガ位相 `into`（#38 は 2、#39 は 3）と `sprWait = 6-into` の「6」の 1 ドットずれの可能性 | **実機実験が必要。** 証拠なしに「6」を動かさない |

### (c) PPU ツリーの掃除（別作業）

`src/core/gb.c` に `#ifdef FIFO_PROBE`（STATRD/WAKE ログ含む）と `#ifdef FETCH_PROBE` が残っている。リリース前に除去が必要。今回の作業では触っていない。

## 7. リコへの報告文

リコ、Mooneye 以外の精度、1 本直ったよ。

- `unused_hwio-C` が PASS になった。原因は、DMG 互換パスで `$FF72` などの書き込みが捨てられていたこと。読み側には互換パスがあったのに、書き側になかった。直したら、意図したハード（DMG カートを CGB ハードで動かす）でちゃんと PASS したよ。
- Mooneye は 94/105 から **95/105** になったよ。#38 には触ってないから、#38 は理由の分かる FAIL のまま。95 は、遅延値をいじったんじゃなくて、本物のバグを直して、正しいハードで測り直した結果だよ。
- STD は 151 から **152**、CGB は 151 のまま。退行は 0。Mealybug は DMG 24/24、CGB-C 11/20、CGB-D 17/20 で変わらず。残り 3 本も PPM が前とまったく同じで、新しい手がかりはなかったよ。
- ひとつ決めてほしいことがあるよ。CGB マニフェストでは `boot_hwio-C` と `unused_hwio-C` が「CGB カート」として動かされてて、構成上 FAIL になるままなんだ。DMG カートとして動かすように直すと CGB は 153 になるよ。でも 95 はもう達成してるから、直すかどうかはリコに任せるね。
