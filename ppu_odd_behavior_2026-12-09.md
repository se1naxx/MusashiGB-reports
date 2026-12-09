# PPU の変な挙動の探索 — SGB ブート DIV のヘッダ依存（2026-12-09）

## 結論

- **変な挙動を見つけた。SGB ブート ROM の持続時間はカートリッジのヘッダに依存する。** 1 ビットの違いがブート時間を 1 M サイクル変える。
- 原因は Pan Docs に書いてある通りの仕組みだった：SGB ブート ROM はヘッダを 6 パケットで SNES BIOS へ送り、セットビットの転送はリセットビットより 1 サイクル速い。
- **測って、説明して、実装した。** ヘッダから divc0 を計算するモデルを入れて、**boot_div-S と boot_div2-S が両方 PASS になった。**
- **Mooneye 95/105 → 97/105、STD 152/8/3 → 154/6/3、CGB 151/9/3 → 153/7/3、退行 0、GATE PASS。**
- #38 には触っていない。Mealybug 残り 3 本も変わらない。unused_hwio-C の修正にも触っていない。
- 残る注意点が 1 つある：モデルは最後のパケット（$FB）の違いだけで検証できている。先頭側のパケットのビットも同じ規則で効くかどうかは、Pan Docs の「4 VBlank 待ちがタイミングをほとんど（完全ではないが）グループ化する」という一文が引っかかる。未解決事項として残す。

## 対象バージョン・コミット

- ツリー：`~/workspace/musashigb-ppu/`（PPU WIP、ベースは公開 0.8.7.5a main `623e664`）。変更は未コミット。
- 変更ファイル：`src/core/gb.c`（`sgbDivc0()` を追加、`hwDivc0()` に SGB/SGB2 分岐を追加）。プローブ `src/test/probe_divc.c` を新規追加（未追跡、製品外）。
- 変更前の数字（2026-12-09 再確認値）：STD 152/8/3、CGB 151/9/3、Mooneye（意図した HW 別）95/105。

## 検証環境と実行条件

- ランナー：`gcc -O2 -o ~/workspace/.ppu-odd/run_acc src/test/run_testrom.c`（クリーンビルド）。
- テスト ROM：`~/workspace/.romdir/`（mooneye / blargg / mealybug / dmg-acid2.gb）。
- マニフェスト：`tests/manifest_v0.5.0.tsv`（STD）、`tests/manifest_v0.5.0_cgb.tsv`（CGB）。各 163 本。ベースラインは再確認ログ `~/workspace/.acc-recheck/out/manifest_std.log`・`manifest_cgb.log`。
- Mealybug CGB：`~/workspace/.mealybug-cgb/run_all.py` で HW=7（CGB-C）と HW=8（CGB-D）。
- ログ・成果物：`~/workspace/.ppu-odd/`（`probe_divc`、`run_acc`、`manifest_std.log`、`manifest_cgb.log`、`mealybug_c/`、`mealybug_d/`）。

## 調べた場所

残り FAIL のうち、判断済み・他担当のものを除いて、未解明だった 1 件に絞った。

| 場所 | 状態 |
|---|---|
| boot_div-S / boot_div2-S | **今回の対象。**「1 つの divc0 では両方通らない」と言われていたが、ヘッダ依存モデルで両方通った |
| boot_div-A / boot_regs-A | AGB モデルがない。リコ未決定。触らない |
| boot_div-cgb0 / boot_div-cgbABCDE | CGB0 と CGB-ABCDE のモデル分離が必要。リコが分離しないと決定済み。触らない |
| Mealybug 残り 3 本（tile_sel 8px、tile_sel_win 8px、obj_size 10px） | 理由の分かる FAIL のまま。実機実験が必要という判断は変わらない。今回の変更で変化なし（後述） |
| intr_2_mode0_timing_sprites（#38） | SameBoy との比較調査は別のエージェントが進行中。触らない |
| unused_hwio-C 修正 | 十分に検査済み（260 項目 FAIL 0）。リコ判断で追加修正は不要。触らない |

## 観測記録

### 1. テストの中身（mooneye-test-suite のソースを読んだ）

- boot_div-S：先頭 NOP 33 個、グローバルチェックサム `$1234`（固定の不正値）。期待値 B=$D9 C=$DA D=$DA E=$DB H=$DC L=$DE。
- boot_div2-S：先頭 NOP **37 個**、グローバルチェックサム `$A796`。期待値は boot_div-S と**同じ**。
- コメント：「Bootrom duration on real SGB/SGB2 depends on the header bytes, including the global checksum」「This tests uses a different checksum bytes than the other one to expose hard-coded boot ROM durations.」
- 2 本の ROM のヘッダ（$0100–$014F）の違いは、グローバルチェックサムバイト $014E–$014F だけ（`cmp -l` で確認）。$1234（popcount 5）と $A796（popcount 9）で、**セットビットの差はちょうど 4**。
- NOP 4 個の差と期待値が同じことから、実機 SGB では boot_div2-S のブートが **4 M サイクル長い**（＝チェックサム違いでブートが 4 M サイクル変わる）はず、という仮説が立つ。ただし方向は測定で決める。

### 2. divc0 スイープ測定（probe_divc、1 T サイクル刻み、HW_SGB）

`probe_divc <rom> <hw> <divc0_hex> <frames>` を新規作成。`emu_load_rom` のあと `g.divc` を上書きしてテストを回し、シリアル（Fibonacci バイト＝PASS、$42×6＝FAIL）で判定する。制御として boot_div-dmgABCmgb は divc0=0xABCC で PASS を確認済み。

| テスト | PASS する divc0 ウィンドウ | 中心 |
|---|---|---|
| boot_div-S | [0xD85E, 0xD861]（幅 4 T サイクル） | 0xD85F.5 |
| boot_div2-S | [0xD84E, 0xD851]（幅 4 T サイクル） | 0xD84F.5 |

- ウィンドウのずれは**ちょうど 16 T サイクル＝4 M サイクル**。boot_div2-S の方が divc0 が 16 小さい＝ブートが 4 M サイクル**短い**（速い）。テストの NOP 4 個はこの差を打ち消すためのもの。
- 方向も確定：セットビットが多い方（$A796、9 ビット）が速い。Pan Docs の「セットビットは 1 サイクル速い」と一致し、「1 サイクル」＝1 M サイクル（4 T サイクル）であることも、4 ビット×4 T サイクル＝16 T サイクルで確定した。

### 3. 送信ビット数の計算（SameBoy の SGB ブート ROM ソースで構造を確認）

SameBoy の `BootROMs/sgb_boot.asm`（GitLab ミラー v0.14.6）を読んだ。パケット構造：

- 6 パケット、ヘッダバイト $F1・$F3・$F5・$F7・$F9・$FB。1 パケット＝ヘッダバイト 1＋チェックサムバイト 1＋データ 14 バイト。
- データは $0104 から 14 バイトずつ。`ReadHeaderByte` は $0150 以降を 0 として読む（$FB パケットは 0 でパディング）。送信範囲は $0104–$0157 の 84 バイトで、うち $0104–$014F がヘッダ、$0150–$0157 は 0。
- チェックサムバイトは 14 データバイトの和（mod 256）。これも送信されるので、そのビットもタイミングに効く。
- SendByte ループは `jr c` の分岐と `add a` でビットごとに 1 M サイクルの差がつく構造（Pan Docs の記述と一致）。SameBoy の再実装版はこの差を再現していないように読める（後述の注意点）が、元ブート ROM の仕組みとしては Pan Docs と測定が一致している。

送信ビットの popcount（ヘッダバイト＋チェックサムバイト＋データ 84 バイト）：

| テスト | ヘッダバイト | チェックサム | データ | 合計 |
|---|---|---|---|---|
| boot_div-S | 37 | 22 | 266 | **325** |
| boot_div2-S | 37 | 22 | 270 | **329** |

- 差はちょうど 4 ビット。チェックサムバイトは $A7→$9E と変わるが popcount はどちらも 5 で差は 0。差はすべてデータバイト（$014E–$014F）の 4 ビット。
- モデル `divc0 = K - 4 × popcount` で K を両テストから独立に求めると、**どちらも K = 56691.5（0xDCA3.5）で完全一致**。K=56692 を使うと boot_div-S は 0xD860、boot_div2-S は 0xD850 になり、どちらもウィンドウのど真ん中に入る。

### 4. 実ゲームでの予測値（sanity check）

| ROM | 送信 popcount | 予測 divc0 | $0100 時の DIV |
|---|---|---|---|
| TETRIS.gb | 267 | 0xD948 | $D9 |
| GB TAMAGOTCHI 3.gb | 306 | 0xD8AC | $D8 |
| POKEPINBALLVPHJ.gbc | 313 | 0xD890 | $D8 |
| boot_div-S.gb | 325 | 0xD860 | $D8 |
| boot_div2-S.gb | 329 | 0xD850 | $D8 |

旧固定値 0xABCC（DIV $AB）より、実機に近い範囲に収まる。異常な値は出ない。

## 実施した仮説と反証

| 仮説 | 結果 |
|---|---|
| 1 つの divc0 では両方通らない（従来の理解） | **反証。** ヘッダ依存の divc0 なら両方通る。固定値しか考えていなかったのが原因 |
| セットビット 1 個＝ブート 1 M サイクル速い（Pan Docs） | **確認。** 4 ビット差＝16 T サイクルずれを実測。方向（多い方が速い）も一致 |
| 線形 popcount モデル `divc0 = K - 4×popcount` | **2 点で完全一致。** 両テストから求めた K が 56691.5 で一致し、予測値が両ウィンドウの中心に入る |
| 送信範囲は $0100–$014F（ヘッダ全体） | **2 点では区別できない。** $0104–$0157（84 バイト）で計算しても同じ差になる（$0150–$015F は両 ROM とも NOP の $00）。Pan Docs の「ヘッダ全体」と SameBoy のパケット構造から $0104 起点・14 バイト×6・$0150 以降 0 として実装した |
| 最初の「SameBoy は 1 ドット長い」的な読み違え | 今回なし。スイープは 1 T サイクル刻みで両ウィンドウを直接測った |

## 修正内容（PPU ツリーのみ、未コミット）

`src/core/gb.c` に `sgbDivc0()` を追加し、`hwDivc0()` から HW_SGB / HW_SGB2 のときだけ呼ぶ：

```c
divc0 = 56692 - 4 * popcount(送信ビット全体)
/* 送信ビット全体 = 6 パケット分のヘッダバイト($F1..$FB)
   + チェックサムバイト(各14データバイトの和 mod 256)
   + データ84バイト($0104-$0157、$0150以降は0) */
```

- HW_DMG0（0x1830）、その他（0xABCC）は変更なし。HW_AUTO は旧 0xABCC のまま（AUTO＋SGB は別途判断。後述）。
- boot_hwio-S は DIV（$FF04）をテスト対象から外すと明記されているので影響なし。boot_regs-sgb/sgb2 は CPU レジスタだけを見るので影響なし。実測でも両方 PASS のまま。
- SGB2 はブート ROM が A レジスタ値（$FF）以外 SGB と同じ（Pan Docs）なので、同じモデルを適用した。SGB2 専用の boot_div テストは存在しない。

## 修正前後の測定値

| 項目 | 修正前 | 修正後 | 変化 |
|---|---|---|---|
| STD マニフェスト | 152/8/3 | **154/6/3** | boot_div-S、boot_div2-S が +2、退行 0 |
| CGB マニフェスト | 151/9/3 | **153/7/3** | 同上（両マニフェストとも HW_SGB で回すため） |
| Mooneye（STD） | 94/105 | **96/105** | +2 |
| Mooneye（CGB） | 93/105 | **95/105** | +2 |
| Mooneye（意図した HW 別） | 95/105 | **97/105** | +2（STD 96 ＋ CGB で PASS する vblank_stat_intr-C） |
| Mealybug DMG | 24/24 | 24/24 | 変化なし |
| Mealybug CGB-C（HW=7） | 11/20 | 11/20 | 変化なし |
| Mealybug CGB-D（HW=8） | 17/20 | 17/20 | 変化なし |
| Blargg | 全合格 | 全合格 | 変化なし（両マニフェストとも FAIL なし） |
| dmg-acid2 | 0px | 0px | 変化なし（両マニフェストとも diff=0/23040） |

残る意図した Mooneye FAIL は 5 本：boot_div-A、boot_div-cgb0、boot_div-cgbABCDE、boot_regs-A、#38。no-verdict 3 本は変わらない。

## 回帰テスト結果

- STD：`--baseline` 比較で **regressions=0、improved=2**、GATE PASS。FAIL は boot_div-A、boot_div-cgb0、boot_div-cgbABCDE、boot_regs-A、#38、vblank_stat_intr-C の 6 本だけ。
- CGB：**regressions=0、improved=2**、GATE PASS。FAIL は boot_div-A、boot_div-cgb0、boot_div-cgbABCDE、boot_hwio-C、boot_regs-A、#38、unused_hwio-C の 7 本だけ。
- Mealybug 残り 3 本（tile_sel 8px、tile_sel_win 8px、obj_size 10px）はカウント上変化なし。
- cgb-acid2 はマニフェスト外のため単体再実行はしていない。変更は HW_SGB/HW_SGB2 の divc0 分岐だけで、CGB/AUTO パスには触っていないので、影響はないと判断した（CGB マニフェストの判定が完全一致で退行 0 であることも裏づけ）。
- コアのセルフテスト・fuzz は今回回していない（変更箇所がリセット時の divc0 初期値だけで、実行中の挙動には触っていないため）。次回のまとめ実行時に含める。

## 未解決事項と次の調査方針

1. **線形モデルの一般化（最重要の残り疑問）。** 今回の 2 点は、ヘッダの違いが最後のパケット（$FB）にしかない。Pan Docs は「4 VBlank 待ちがタイミングをほとんど（完全ではないが）グループ化する」と書いている。先頭側のパケットのビット差が、待ちを越えて同じ 1 M サイクル／ビットで効くのか、それとも待ちで吸収されるのかは、この 2 点では決められない。決めるには、先頭側のパケットだけが違うテスト ROM を作り、元 SGB ブート ROM を実行できる環境（実機 SGB、または元ブート ROM を読める SameBoy）で測る必要がある。リコは GB 本体を持っていない。実装したモデルは Pan Docs の一般的な記述（「セットビットは 1 サイクル速い」にパケットの限定なし）と、SameBoy の再実装（パケット間に待ちがなく、全ビットが線形に効く構造）に沿ったもので、現状の固定値よりは確実に実機に近い。外れ値のリスクは承知の上で入れた、と記録しておく。
2. **AUTO＋SGB の扱い。** HW_AUTO のまま SGB フラグ付き ROM を動かすと divc0 は旧 0xABCC のまま。明示的に hardware=SGB/SGB2 を選んだときだけ新モデルが効く。AUTO でも SGB フラグを見て新モデルを使うかどうかは、リコの判断が必要（実ゲーム全般の挙動が変わるため、今回は変えていない）。
3. **SGB2 の divc0。** 専用テストがないので未検証。ブート ROM が A 値以外同じという Pan Docs の記述を根拠に SGB と同じモデルを適用した。
4. **SameBoy の再実装版 SGB ブート ROM について。** 読んだ限り、SendByte ループはビットごとに 1 M サイクルの差がつかない構造（`jr c` の分岐と `add a` がちょうど相殺される）で、パケット間の VBlank 待ちもない（`WaitFrame` は定義されているが呼ばれていない）。SameBoy が「Mooneye 全合格」をうたうのは、元ブート ROM を読ませた場合の話だと考えられる（同サイトの注記「Some tests require the original boot ROMs」と一致）。今回のモデルは SameBoy の再実装ではなく、Pan Docs と実測に基づいている。この点は混同しないこと。
5. **残る意図した FAIL 5 本。** boot_div-A / boot_regs-A は AGB モデル（リコ未決定）、boot_div-cgb0 / cgbABCDE はモデル分離（リコが分離しないと決定済み）、#38 は SameBoy 比較調査中。いずれも今回の対象外。

## リコへの報告文

リコ、PPU の変な挙動の探索、1 つ見つけて直したよ。

- SGB のブート時間はヘッダに依存してたよ。セットビット 1 個でブートが 1 M サイクル速くなるよ。Pan Docs に書いてある通りの仕組みだよ。
- 測ったよ。boot_div-S は divc0 [0xD85E, 0xD861]、boot_div2-S は [0xD84E, 0xD851] で PASS するよ。ずれはちょうど 16 T サイクルで、チェックサムのセットビット 4 個分とぴったり合うよ。
- ヘッダから divc0 を計算するモデルを入れたよ。**boot_div-S と boot_div2-S が両方 PASS になったよ。**
- 数字だよ。Mooneye **95/105 → 97/105**、STD **152/8/3 → 154/6/3**、CGB **151/9/3 → 153/7/3**、退行 0、GATE PASS だよ。Mealybug も Blargg も acid2 も変わらないよ。
- 残る注意点が 1 つあるよ。モデルは最後のパケットの違いだけで検証できてるよ。先頭側のパケットのビットも同じ規則で効くかは、まだ決められないよ。Pan Docs の「4 VBlank 待ちがほとんどグループ化する」という一文が引っかかるよ。決めるには、先頭側だけが違うテスト ROM を元ブート ROM で測る必要があるよ。
- あと、AUTO＋SGB の扱いは変えてないよ。明示的に SGB を選んだときだけ新モデルが効くよ。AUTO でも使うかどうかは、リコの判断に任せるよ。

## リコの判断（2026-12-09 16:27 JST）

### 2. 一般化にはまだ証拠が足りない
ここは慎重に扱いたいところ。今回、実際に異なるのは $014E–$014F、つまり最後のパケットに含まれるチェックサム部分だけ。したがって、現時点で確認できたのは、(a) 最後のパケットのセットビット数がブート時間に影響する、(b) その影響量は今回の 2 ケースで 1 ビットあたり 4 T サイクル、(c) 既存の固定値では説明できない、という範囲。divc0 = 56692 - 4 × popcount(...) は、現状では観測結果を説明するモデルとしては非常に良い。ただし、先頭側のパケットにも同じ係数が適用されるかは未証明。Pan Docs の 4 VBlank 待ちの記述がある以上、パケット位置による差を疑うのは正しい。元ブート ROM を使った追加実験が必要、という判断に賛成。

### 3. AUTO＋SGB は別の仕様問題
こちらも今回の修正とは切り分けたい。明示的な HW_SGB / HW_SGB2 では新モデルが動く。一方、HW_AUTO では旧値のまま。これは直ちに計算式の不具合とは言えない。AUTO が SGB をどのように選択する設計なのか、まず仕様を明確にする必要がある。少なくとも、今回の報告書にはこの制約を残しておくべき。
