# Mooneye FAIL 調査報告（2026-12-08）

## 測定結果：17 個ではなく 14 個

現行ソース（main `0b804ad`、v0.8.7.3）からランナーを再ビルドしてマニフェストを再実行した。

- **146 PASS / 14 FAIL / 3 no-verdict、GATE PASS、退行 0、改善 3**
- 改善 3 本は PR #19 の boot_regs-cgb／dmg0／mgb（ベースライン manifest_v086r3_std.txt 比）。
- つまりタスク時の「17 個」は 2026-12-06 時点の数字で、現在は 14 個。CGB マニフェストも同じ 146/14/3、同じ 14 本。
- 測定出力：`~/workspace/musashigb/tests/manifest_0873_std.txt`

## 14 FAIL の正確なリスト

| # | テスト | 期待値 | 実際の値 | ずれ |
|---|---|---|---|---|
| 1 | boot_div-A | B=$27 C=$28 D=$28 E=$29 H=$2A L=$2C | B=$AC C=$AD D=$AE E=$AF H=$B0 L=$B1 | DIV 値が $85 多い、位相もずれる |
| 2 | boot_div-S | B=$D9 C=$DA D=$DA E=$DB H=$DC L=$DE | B=$AC C=$AD D=$AE E=$AF H=$B0 L=$B1 | DIV 値が $2D 少ない、位相もずれる |
| 3 | boot_div-cgb0 | B=$29 C=$2A D=$2A E=$2B H=$2C L=$2E | B=$AC C=$AD D=$AE E=$AF H=$B0 L=$B1 | DIV 値が $83 多い、位相もずれる |
| 4 | boot_div-cgbABCDE | B=$27 C=$28 D=$28 E=$29 H=$2A L=$2C | B=$AC C=$AD D=$AE E=$AF H=$B0 L=$B1 | DIV 値が $85 多い、位相もずれる |
| 5 | boot_div2-S | B=$D9 C=$DA D=$DA E=$DB H=$DC L=$DE | B=$AC C=$AD D=$AE E=$AF H=$B0 L=$B1 | boot_div-S と同じ（チェックサム違い） |
| 6 | boot_hwio-C | $FF76=$00 | $FF76=$0F | CH1 のデューティ出力が 1（vol 15） |
| 7 | boot_regs-A | A=$11 B=$01 C=$00 D=$00 E=$08 H=$00 L=$7C | AGB モデルなし（DMG 値になる） | モデル自体がない |
| 8 | boot_sclk_align-dmgABCmgb | A=$12 B=$91 C=$90 D=$90 E=$90 | A=$14 B=$92 C=$92 D=$92 E=$92 | シリアル割り込みが 13 M サイクル遅い |
| 9 | hblank_ly_scx_timing-GS | LY 増分タイミング | B=$41 C=$13 D=$41 E=$42 | LY 増分が 1 ループ分ずれる |
| 10 | intr_2_mode0_timing_sprites | TEST #0A（10 スプライト X=7、N=15） | TEST #0A FAILED | モード 3 長（スプライトペナルティ） |
| 11 | lcdon_timing-GS | STAT LYC=0、Cycle $11（17）：$84 | $87（モード 3） | LCD オン直後のモード 0 が短い |
| 12 | lcdon_write_timing-GS | OAM write、Cycle $11（17）：$81 | $00 | LCD オン直後の OAM 書き込み不可 |
| 13 | unused_hwio-C | $FF72 R/W、$FF76/$FF77=$00 | $FF72 書き込みが効かない、$FF76=$0F | 互換パスの書き込み欠落＋CH1 位相 |
| 14 | vblank_stat_intr-C | round4 E=$00 | E=$01 | STAT 割り込みが数 T サイクル遅い |

3 no-verdict：bootrom_dumper（ブート ROM が要る）、mgb_oam_dma_halt_sprites（目視専用）、sprite_priority（目視専用）。いずれも判定不能であって不具合ではない。

## 原因ごとのグループ分け

### グループ A：ブート DIV 位相（#1〜#5、5 本）

- テストの仕組み：ブート直後に DIV を 6 回読む。NOP 数 57/56/57/57/58 の並びで、読みと DIV 増分の相対位相を 1 M サイクル単位でピン留めする。初回読みは増分直後（δ＜1 M サイクル）でなければならない。
- ムサシの現状：`hwDivc0()` は DMG0=0x1830、それ以外=0xABCC の 2 値だけ。だから全テストで初回読み $AC になる。期待値は機種ごとに違う（AGB $27、CGB0 $29、CGB-ABCDE $27、SGB $D9）。
- 根本原因：ブート ROM を実行しないため、機種ごとのブート時間（＝DIV の初期値と位相）を再現できていない。DMG0 と DMG-ABC は既に個別の divc0 で PASS にしたのと同じ方法が必要。
- 難しい点：
  - boot_div-S と boot_div2-S は 1 つの divc0 では両方通らない。チェックサム違いでブート時間が 4 M サイクル違い、NOP 数も 4 違う。テストのコメントに「hard-coded boot ROM durations を暴く」とある通り。両方通すにはヘッダ依存の divc0（SGB ブート ROM の持続時間をヘッダから計算）が必要で、SGB ブート ROM の調査が要る。
  - boot_div-cgb0 と boot_div-cgbABCDE は divc0 の上位バイトが違う（$28 と $26）ので、1 つの HW_CGB では両方通らない。CGB0 と CGB-ABCDE のモデル分離が必要。
  - boot_div-A は AGB モデル自体がない。

### グループ B：ブートレジスタ AGB（#7、1 本）

- boot_regs-A は AGB のブート後レジスタ値（A=$11、B=$01、C=$00、D=$00、E=$08、H=$00、L=$7C、SP=$FFFE）を期待する。ムサシに AGB モデルはないので、ランナーも「expected FAIL」と明記している。
- 期待値は CGB の DMG 互換パス（A=$11、D=$00、E=$08、H=$00、L=$7C）に近く、違うのは B=$01 と F=$00 だけ。HW_AGB を追加すれば PR #19 と同じ型で直せる。

### グループ C：ブート時の CH1 デューティ位相（#6、#13 の一部、2 本）

- boot_hwio-C は $FF76 だけが違う（期待 $00、実際 $0F）。$FF76 は CGB の PCM レジスタで、CH1 のデューティ出力を読む。ムサシはブートの「ba-ding」で CH1 を鳴らしたままにしている（NR52=$F1、Pan Docs 通り）。読みの瞬間にデューティが 1（vol 15）になっている。
- 実機では同じく CH1 はオンだが、読みの瞬間のデューティ出力は 0。ブート ROM がチャイムを鳴らした時刻から $0100 までの時間が違うため、位相が違う。
- 直すには、リセット時の CH1 デューティ位相（dutyPos）を実機の $0100 時点に合わせる。dutyPos は 0〜7 の 8 通りしかないので、試して通る値を探す形になる。
- unused_hwio-C も $FF76/$FF77=$00 を期待するので、同じ修正が必要。

### グループ D：DMG 互換パスの書き込み欠落（#13 の一部、1 本）

- unused_hwio-C を HW_CGB（DMG カート）で動かすと、$FF72 の書き込み $FF が効かない。読みは g.cgb72 を返す互換パスがあるが、書き込みは `if (g.cgb)` の中にしかなく、DMG 互換モードでは捨てられる。読み書きの非対称が原因。
- 直すには、書き込み側にも互換パス（$FF72/$FF73/$FF75）を追加する。小さい修正。
- ただしランナーが unused_hwio-C を HW_AUTO（DMG モード）にしているため、現状のマニフェストでは $FF72 は未使用扱いで最初のテストから失敗する。直すにはランナーの対応付け（HW_CGB）も必要。

### グループ E：シリアルクロックのアライン（#8、1 本）

- boot_sclk_align-dmgABCmgb は、ブート直後にシリアル転送を始め、割り込みまでのループ回数を数える。期待は 1010 M サイクル後、実際は 1023 M サイクル後で、13 M サイクル遅い。
- テストのコメント通り、シリアルクロックはリセット時から回る分周器にアラインする。ムサシは SC 書き込みからちょうど 1024 M サイクル後に割り込みを出す（serialTimer=1024）。実機は分周器の位相で 1011 M サイクルになる。
- 直すには、リセット時から回るシリアル分周器を実装し、$0100 時点の位相を機種ごとに合わせる。ブート時間に依存するため、グループ A と同じくブート持続時間のモデル化が絡む。

### グループ F：PPU タイミング 1〜4 T の端（#9〜#12、#14、5 本）

- hblank_ly_scx_timing-GS：LY 増分タイミングが 1 ループ分ずれる。v0.5 の読みストローブ移動の副作用（R=2 の回帰）として記録がある。
- intr_2_mode0_timing_sprites：TEST #0A（10 スプライト X=7）でモード 3 長が合わない。Pan Docs のスプライトペナルティ式だけでは説明できない箇所があり、フェッチャのステップ単位シミュレーションの較正が必要。gb-from-scratch の fifo_notes.md に分析がある。
- lcdon_timing-GS：LCD オン直後のライン 0 は「PPU が 2 T サイクル遅れる」（テストのコメント）。Cycle 17 でモード 0 を期待する所がモード 3 になっている。アクセス制限が STAT モードビットより約 4 ドット先行するように見える。LCD_ON_DOT=4 とモード 3 開始ドット 80 の見直しが絡む。
- lcdon_write_timing-GS：同じ LCD オン直後の OAM 書き込み可否。Cycle 17 で書き込みが通るはずが $00 になる。lcdon_timing-GS と同根の可能性が高い。
- vblank_stat_intr-C：round4 だけ E=$01（期待 $00）。STAT モード 2 割り込み（LY=144）が数 T サイクル遅い。CGB モードでも同じく失敗するため、ランナー対応付けの問題ではなく本物のタイミング差。

## 優先順位付きの修正プラン

リコの指示通り boot_regs／boot_hwio-C を最優先にする。

| 順位 | 内容 | 対象 | 見込みの手間 |
|---|---|---|---|
| 1 | boot_hwio-C：CH1 デューティ位相を合わせる（dutyPos を 0〜7 で試す） | #6 | 小。ただし unused_hwio-C（#13）の $FF76 も同時に直る |
| 2 | unused_hwio-C：書き込み側の互換パス追加＋ランナーを HW_CGB に | #13 | 小〜中。#1 と合わせると 2 本まとめて通る可能性 |
| 3 | boot_regs-A：HW_AGB 追加（レジスタ値だけ、PR #19 と同じ型） | #7 | 小〜中。UI に AGB 選択肢を出すかはリコの判断が必要 |
| 4 | boot_div-S／boot_div2-S：SGB の divc0 追加 | #2、#5 | 中。ただし両方通すにはヘッダ依存 divc0 の調査が別途必要。片方だけなら小 |
| 5 | boot_div-cgb0／cgbABCDE：CGB0 と CGB-ABCDE のモデル分離＋divc0 | #3、#4 | 中〜大。HW_CGB0／HW_CGBABCDE の新設、ランナー対応付け、divc0 調整 |
| 6 | boot_div-A：HW_AGB の divc0（#3 と同じモデルで対応） | #1 | #3 とセットで小〜中 |
| 7 | boot_sclk_align：シリアル分周器の実装＋位相合わせ | #8 | 中〜大。ブート持続時間のモデル化が絡む |
| 8 | lcdon_timing-GS／lcdon_write_timing-GS：LCD オン直後の 2 T 遅れ＋アクセス制限の 4 ドット先行 | #11、#12 | 中〜大。同根の可能性が高く、まとめて調査する |
| 9 | vblank_stat_intr-C：STAT 割り込みの数 T 遅れ | #14 | 中。PPU のモード遷移タイミングの微調整 |
| 10 | hblank_ly_scx_timing-GS：LY 増分タイミング（読みストローブ位置との関係） | #9 | 中〜大。v0.5 の回帰で、直すと他が壊れるリスクあり |
| 11 | intr_2_mode0_timing_sprites：モード 3 長の較正（スプライトペナルティ） | #10 | 大。フェッチャのステップ単位シミュレーションの較正、50 近いケースの総当たり |

## 直せない・直すべきでないもの

- なし。14 本すべてに修正の道筋がある。ただし以下は判断が必要：
  - **AGB モデル（#1、#7）**：ムサシに AGB（GBA の GB 互換モード）を入れるかどうか。リコの判断が必要。入れないならこの 2 本は「対象外」として残す。
  - **CGB0／CGB-ABCDE の分離（#3、#4）**：CGB のリビジョンをモデルとして分けるかどうか。UI とランナーに影響する。リコの判断が必要。
  - **SGB のヘッダ依存 divc0（#2 と #5 の両立）**：SGB ブート ROM の持続時間をヘッダから計算する調査が必要。片方だけ通すなら簡単だが、両方通すにはブート ROM の解析が要る。
  - **3 no-verdict**：bootrom_dumper はブート ROM 自体が要るので原理的に判定不能。mgb_oam_dma_halt_sprites と sprite_priority は目視専用。いずれも修正対象ではない。
