# 難所の公開資料調査（2026-12-14）

対象：Group C sweep、channel_4_freq_change、daid bgp、bully、strikethrough、latch-rtc、sgb-ext。
採用判定なし、主張可能+0。barred source（CartReader、sanni投稿、WriteBoy）は開いていない。iceboyは使っていない。

## 資料一覧

### Group C sweep（channel_1_sweep系3本）
- Pan Docs Audio Registers / Audio Details（gbdev.io）：sweep timer・enabled flag・shadow register、overflowでCH1無効、pace再読込条件、pace0でもoverflow停止。出典確か、再現条件はレジスタ手順として明記。ただし停止の遅延・条件付き再評価（NR10=0で取消等）は記載なし。証拠の強さ：仕様として強、難所の核心（受付と実停止の分離）には沈黙。
- SameSuite readme（二次引用経由）：CGB-Dはsweep_restart_2以外全APU PASS、CGB-E全PASS、SameBoy CGB-Eはchannel_4_freq_changeとsweep_restart_2のみFAIL。実機リビジョン別の結果で、期待表が実機由来である裏付け。証拠：実機由来として中〜強。ただし一次readme未確認（二次引用）。

### channel_4_freq_change
- Pan Docs：NR43 clock shift/divider、LFSR clock式。divisor変更の反映タイミング（境界整列）は記載なし。
- SameSuite readme二次引用：SameBoyでもFAILの残存行。難所であることの裏付け。機構の説明なし。

### daid ppu_scanline_bgp
- GBEmulatorShootout（gbdev.io）説明：DMGはprev/next/ORの3ケース、個体・ハード依存で一貫しない個体あり。GBCはnext。期待画像3枚（DMG）・1枚（GBC）。出典はテスト作者側の説明で、再現条件（mid-scanline BGP変更）明記。証拠：強。ただし16ライン伸び・位相の説明なし。
- 第三者devlog（doozleb）：実機写真と12ドット差、他テストと矛盾。単独の主張で未検証。証拠：弱、仮説材料のみ。

### bully / strikethrough（Ashiepaws）
- BullyGB・strikethrough.gbリポジトリ存在（Coffee GB README経由で確認、DMG/CGB 2ケースPASS・pixel-perfectの他実装結果）。作者一次資料の内容は未確認。
- 第三者devlog：strikethroughはOAM DMAとobject scanの競合、実機は40個中1個だけ描画。未検証の単独主張。証拠：弱。
- which.gb（jbshelton）：OAM DMA bus conflictがリビジョンで異なる、LIJI32発見と明記。bully DMGの競合読みの傍証。証拠：中（実機検出ROMの公開記録）。

### latch-rtc
- Pan Docs MBC3：$00→$01でlatch、再latchまで不変、アクセス間4µs推奨。単発$01形には沈黙（既知の通り）。証拠：仕様として強、条件形の選択には不足。

### sgb-ext
- Pan Docs SGB Command Packet：JOYP bit4/5両0で受信回路リセット開始、bit符号化、pulse 5M・gap 15M、packet構造、60ms待ち。armed解除・マルチパケット継続の未確定2点には直接記載なし。証拠：仕様として強、未確定点には沈黙。

## 判定
- 新規に難所を解く一次資料は見つからなかった。Pan Docsは仕様の土台として有効だが、難所の核心（停止遅延、境界整列、位相、armed解除）にはいずれも沈黙。
- SameSuite readmeの実機リビジョン別結果は期待表の実機由来性を補強する。一次確認が次の手。
- 第三者devlogは仮説材料のみ、採用しない。
- 最大・期待・主張可能は不変。主張可能+0、HOLD維持。

リコポイント+1、低評価保持（新規一次資料なし、二次引用と沈黙の確認に留まるため）。
