# MusashiGB 修正報告書

MusashiGB の調査・修正報告書を置く場所。メインのリポジトリ（[MusashiGB](https://github.com/se1naxx/MusashiGB)）とは別の枠。

「性格悪く、正確に。」— 数字は飾らず、PASS も FAIL も理由つきで載せる。

## 報告書一覧

| 日付 | ファイル | 内容 |
| --- | --- | --- |
| 2026-12-08 | [mooneye_14fail_investigation_2026-12-08.md](mooneye_14fail_investigation_2026-12-08.md) | Mooneye 14 FAIL の調査 |
| 2026-12-08 | [sgb_system_menu_plan_2026-12-08.md](sgb_system_menu_plan_2026-12-08.md) | SGB システムメニュー計画（第 1〜2 段）※隠しコマンドの詳細は省略 |
| 2026-12-08 | [ppu_timing_plan_2026-12-08.md](ppu_timing_plan_2026-12-08.md) | PPU タイミング計画 |
| 2026-12-08 | [muppi_ui_spec_2026-12-08.md](muppi_ui_spec_2026-12-08.md) | Muppi（GB メモリカートリッジ書き込みツール）UI 仕様 |
| 2026-12-09 | [muppi_concept_2026-12-09.md](muppi_concept_2026-12-09.md) | Muppi 構想（Loppi 型 GB カートリッジ書き込みプラグイン） |
| 2026-12-08 | [gb_operator_volunteer_ask_2026-12-08.md](gb_operator_volunteer_ask_2026-12-08.md) | GB Operator プラグイン調査の協力依頼文案 |
| 2026-12-09 | [mealybug_cgb_2026-12-09.md](mealybug_cgb_2026-12-09.md) | Mealybug CGB 測定と改善（DMG 24/24、CGB-C 11/20、CGB-D 17/20） |
| 2026-12-09 | [mooneye_95_2026-12-09.md](mooneye_95_2026-12-09.md) | Mooneye 95 を目指した PPU 修正（94/105、残り 1 本は理由の分かる FAIL） |
| 2026-12-09 | [mooneye_fifo_drain_2026-12-09.md](mooneye_fifo_drain_2026-12-09.md) | FIFO ドレイン調査（#38 は理由の分かる FAIL のまま、修正なし） |
| 2026-12-09 | [accuracy_next_2026-12-09.md](accuracy_next_2026-12-09.md) | unused_hwio-C 修正：Mooneye 95/105 達成 |
| 2026-12-09 | [accuracy_recheck_2026-12-09.md](accuracy_recheck_2026-12-09.md) | 全スコア再確認（STD 152/8/3・Mooneye 95/105・退行 0） |
| 2026-12-09 | [mooneye_sameboy_2026-12-09.md](mooneye_sameboy_2026-12-09.md) | Mooneye #38：SameBoy ソース読み調査 |
| 2026-12-09 | [unused_hwio_check_2026-12-09.md](unused_hwio_check_2026-12-09.md) | unused_hwio-C 修正コードの挙動確認（変な挙動なし、260 項目 FAIL 0） |
| 2026-12-09 | [mooneye_sameboy_build_2026-12-09.md](mooneye_sameboy_build_2026-12-09.md) | Mooneye #38：SameBoy ビルド測定（105 全 PASS、差は 4 ケースのみ） |
| 2026-12-09 | [ppu_odd_behavior_2026-12-09.md](ppu_odd_behavior_2026-12-09.md) | SGB ブート DIV のヘッダ依存：Mooneye 97/105 達成 |
| 2026-12-09 | [mooneye_pixel_trigger_2026-12-09.md](mooneye_pixel_trigger_2026-12-09.md) | Mooneye #38：6 ドットの正体は画素遅延＋終了ゲートの組み合わせ |
| 2026-12-09 | [mooneye_pixel_trigger_evidence_2026-12-09.md](mooneye_pixel_trigger_evidence_2026-12-09.md) | Mooneye #38：画素出力・終了ゲートの実機資料による根拠調査 |
| 2026-12-09 | [ppu_test_rerun_2026-12-09.md](ppu_test_rerun_2026-12-09.md) | PPU WIP 全テスト回し直し：基準値とすべて一致、退行 0 |
| 2026-12-09 | [mooneye_pixel_trigger_next_2026-12-09.md](mooneye_pixel_trigger_next_2026-12-09.md) | Mooneye #38：SameBoy obj_size と初フェッチ測定、設計案 D1（実装なし） |
| 2026-12-09 | [terry_color_088_2026-12-09.md](terry_color_088_2026-12-09.md) | 0.8.8 テリーの色の調査：イントロまでは再現せず、原因未特定 |
| 2026-12-09 | [terry_color_088_video_2026-12-09.md](terry_color_088_video_2026-12-09.md) | 0.8.8 テリーの色の再調査（動画比較）：「自動だけオレンジ」は再現せず、起動遅れを発見 |
| 2026-12-09 | [gemini_mean_tests_2026-12-09.md](gemini_mean_tests_2026-12-09.md) | Gemini の 5 つの意地悪なテスト：クラッシュ 0、再現した問題 4 件、修正案 9 件 |
| 2026-12-09 | [terry_color_088_log_2026-12-09.md](terry_color_088_log_2026-12-09.md) | 0.8.8 テリーの色の原因特定：MLT_REQ による SGB 検出、AUTO は実機にない組み合わせ |
| 2026-12-10 | [arrival_checklist_2026-12-10.md](arrival_checklist_2026-12-10.md) | カートリッジ・水晶到着時の確認リスト |
| 2026-12-10 | [riko_owned_roms_2026-12-10.md](riko_owned_roms_2026-12-10.md) | リコの持っているソフト 12 本（日本語版）とカートリッジの種類 |
| 2026-12-10 | [apu_plan_2026-12-10.md](apu_plan_2026-12-10.md) | APU 調査・修正計画書（samesuite APU 41 本、CH1・CH2 共通原因から調査） |
| 2026-12-10 | [cartridge_dump_2026-12-10.md](cartridge_dump_2026-12-10.md) | カートリッジ吸い出し結果（桃太郎コレクション 2 は電撃 2 のみ、HuC1・HuC3 はファームウェア対応待ち） |
| 2026-12-10 | [pokemon_trade_setup_2026-12-10.md](pokemon_trade_setup_2026-12-10.md) | ポケモンクリスタル（日本語版）交換テスト：JP クリスタル同士の交換が成立（§18）＋ Windows 手動交換の動画 |
| 2026-12-11 | [special_cart_dump_boot_2026-12-11.md](special_cart_dump_boot_2026-12-11.md) | 特殊カート 3 本（HuC1・HuC3・MMM01）の吸い出しと起動：実機で ROM・セーブとも読めた、MusashiGB で起動した |
| 2026-12-11 | [gbmem_hidden_map_2026-12-11.md](gbmem_hidden_map_2026-12-11.md) | GB メモリカートリッジの隠れた地図（256 バイト）の読み取りと 10 バイトの調査：意味は未解決、書き込みの門は 3 つ |
| 2026-12-12 | [muppi_w1_progress_2026-12-12.md](muppi_w1_progress_2026-12-12.md) | Muppi 進捗：GB メモリカートリッジへの試し書き 1 が実機で成功 |
| 2026-12-12 | [muppi_w1_complete_2026-12-12.md](muppi_w1_complete_2026-12-12.md) | Muppi W1 完成：GB メモリカートリッジの空きブロックへゲーム 1 本（32 KB）を全部書けた ※手順の詳細は省略 |
| 2026-12-13 | [apu_investigation_2026-12-13.md](apu_investigation_2026-12-13.md) | APU調査記録（Group C / D/F / G、調査用のみ・HOLD維持） |
| 2026-12-13 | [apu_loop_2026-12-13_0338.md](apu_loop_2026-12-13_0338.md) | APU調査ループ 03:38回（3班） |
| 2026-12-13 | [apu_loop_2026-12-13_0353.md](apu_loop_2026-12-13_0353.md) | APU調査ループ 03:53回（3班） |
| 2026-12-13 | [apu_loop_2026-12-13_0418.md](apu_loop_2026-12-13_0418.md) | APU調査ループ 04:18回（3班：lf依存補償で部分両立、F-f改善信号、G-k比例で2/64） |
| 2026-12-13 | [apu_loop_2026-12-13_0434.md](apu_loop_2026-12-13_0434.md) | APU調査ループ 04:34回（3班：経過時間分離で退行ゼロ両立、F-f等価形、G-n/G-oで1/64） |
| 2026-12-13 | [apu_loop_2026-12-13_0500_c.md](apu_loop_2026-12-13_0500_c.md) | APU調査ループ 05:00回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0515_c.md](apu_loop_2026-12-13_0515_c.md) | APU調査ループ 05:15回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0530_c.md](apu_loop_2026-12-13_0530_c.md) | APU調査ループ 05:30回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0545_c.md](apu_loop_2026-12-13_0545_c.md) | APU調査ループ 05:45回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0615_c.md](apu_loop_2026-12-13_0615_c.md) | APU調査ループ 06:15回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0645_c.md](apu_loop_2026-12-13_0645_c.md) | APU調査ループ 06:45回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0730_c.md](apu_loop_2026-12-13_0730_c.md) | APU調査ループ 07:30回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0800_c.md](apu_loop_2026-12-13_0800_c.md) | APU調査ループ 08:00回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0815_c.md](apu_loop_2026-12-13_0815_c.md) | APU調査ループ 08:15回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0845_c.md](apu_loop_2026-12-13_0845_c.md) | APU調査ループ 08:45回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0900_c.md](apu_loop_2026-12-13_0900_c.md) | APU調査ループ 09:00回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0915_c.md](apu_loop_2026-12-13_0915_c.md) | APU調査ループ 09:15回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0930_c.md](apu_loop_2026-12-13_0930_c.md) | APU調査ループ 09:30回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0945_c.md](apu_loop_2026-12-13_0945_c.md) | APU調査ループ 09:45回（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_1000_c_summary.md](apu_loop_2026-12-13_1000_c_summary.md) | APU調査ループ総評 10:00（第1系統 Group C） |
| 2026-12-13 | [apu_loop_2026-12-13_0505_df.md](apu_loop_2026-12-13_0505_df.md) | APU調査ループ 05:05回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0520_df.md](apu_loop_2026-12-13_0520_df.md) | APU調査ループ 05:20回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0605_df.md](apu_loop_2026-12-13_0605_df.md) | APU調査ループ 06:05回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0635_df.md](apu_loop_2026-12-13_0635_df.md) | APU調査ループ 06:35回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0720_df.md](apu_loop_2026-12-13_0720_df.md) | APU調査ループ 07:20回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0805_df.md](apu_loop_2026-12-13_0805_df.md) | APU調査ループ 08:05回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0820_df.md](apu_loop_2026-12-13_0820_df.md) | APU調査ループ 08:20回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0835_df.md](apu_loop_2026-12-13_0835_df.md) | APU調査ループ 08:35回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0850_df.md](apu_loop_2026-12-13_0850_df.md) | APU調査ループ 08:50回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0905_df.md](apu_loop_2026-12-13_0905_df.md) | APU調査ループ 09:05回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0920_df.md](apu_loop_2026-12-13_0920_df.md) | APU調査ループ 09:20回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0935_df.md](apu_loop_2026-12-13_0935_df.md) | APU調査ループ 09:35回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0950_df.md](apu_loop_2026-12-13_0950_df.md) | APU調査ループ 09:50回（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_1005_df_summary.md](apu_loop_2026-12-13_1005_df_summary.md) | APU調査ループ総評 10:05（第2系統 Group D/F） |
| 2026-12-13 | [apu_loop_2026-12-13_0510_g.md](apu_loop_2026-12-13_0510_g.md) | APU調査ループ 05:10回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0525_g.md](apu_loop_2026-12-13_0525_g.md) | APU調査ループ 05:25回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0540_g.md](apu_loop_2026-12-13_0540_g.md) | APU調査ループ 05:40回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0555_g.md](apu_loop_2026-12-13_0555_g.md) | APU調査ループ 05:55回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0610_g.md](apu_loop_2026-12-13_0610_g.md) | APU調査ループ 06:10回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0625_g.md](apu_loop_2026-12-13_0625_g.md) | APU調査ループ 06:25回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0640_g.md](apu_loop_2026-12-13_0640_g.md) | APU調査ループ 06:40回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0655_g.md](apu_loop_2026-12-13_0655_g.md) | APU調査ループ 06:55回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0725_g.md](apu_loop_2026-12-13_0725_g.md) | APU調査ループ 07:25回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0755_g.md](apu_loop_2026-12-13_0755_g.md) | APU調査ループ 07:55回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0810_g.md](apu_loop_2026-12-13_0810_g.md) | APU調査ループ 08:10回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0825_g.md](apu_loop_2026-12-13_0825_g.md) | APU調査ループ 08:25回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0840_g.md](apu_loop_2026-12-13_0840_g.md) | APU調査ループ 08:40回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0855_g.md](apu_loop_2026-12-13_0855_g.md) | APU調査ループ 08:55回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0910_g.md](apu_loop_2026-12-13_0910_g.md) | APU調査ループ 09:10回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0925_g.md](apu_loop_2026-12-13_0925_g.md) | APU調査ループ 09:25回（第3系統 Group G） |
| 2026-12-13 | [apu_loop_2026-12-13_0940_g.md](apu_loop_2026-12-13_0940_g.md) | APU調査ループ 09:40回（第3系統 Group G） |

| 2026-12-14 | [apu_loop_2026-12-14_0105_h2.md](apu_loop_2026-12-14_0105_h2.md) | APU調査ループ 01:05回 第2系統・仮説班2（Group C sweep判別：同時・無条件遅延は棄却、条件付きのみ残る、最大【+3】・期待【+2】・主張可能【+0】） |
| 2026-12-14 | [apu_loop_2026-12-14_0105_df3.md](apu_loop_2026-12-14_0105_df3.md) | APU調査ループ 01:05回 第2系統・解析班3（Group C判別セル数：DELAY-CONDはNR10=0ラウンド22セルのみ、CONDのみ整合、最大【+3】・期待【+2】・主張可能【+0】） |
| 2026-12-14 | [apu_loop_2026-12-14_0105_df4.md](apu_loop_2026-12-14_0105_df4.md) | APU調査ループ 01:05回 第2系統・解析班4（sweep停止経路4経路の棚卸し、消去はNR10=0のみ、最大【+3】・期待【+1】・主張可能【+0】） |
| 2026-12-14 | [apu_loop_2026-12-14_0110_c1.md](apu_loop_2026-12-14_0110_c1.md) | 250班B 01:10回 Group C残差班（期限+2は観測等価で分離不能、NR10=0純粋再計算単独は棄却、restart_2位相0は同一機構で説明可能・未証明、最大【+3】期待【+1〜+2】主張可能【+0】） |
| 2026-12-14 | [apu_loop_2026-12-14_0110_c2.md](apu_loop_2026-12-14_0110_c2.md) | 250班B 01:10回 最終1本候補班（latch-rtc-testが最有力【最大+1／条件付き期待+1／主張可能+0】、ローカルPASS／公式FAILの判定切り分け、時計HOLD接触確認、boot_divはモデル分離決定と衝突） |
| 2026-12-14 | [apu_loop_2026-12-14_0110_c3.md](apu_loop_2026-12-14_0110_c3.md) | 250班B 01:10回 数え方/退行面班（最大【+11】で250ちょうど余裕ゼロ、期待【+5】、主張可能【+0】、Group C最大【+3】は242確定の根拠にしない） |

| 2026-12-14 | [apu_loop_2026-12-14_0125_c1.md](apu_loop_2026-12-14_0125_c1.md) | 250班B 01:25回 Group C判別班（判別最小集合の下限証明、K0欠落、交差観測の節約1セルと循環の代償、最大【+3】・期待【+2〜+3】・主張可能【+0】） |
| 2026-12-14 | [apu_loop_2026-12-14_0125_c2.md](apu_loop_2026-12-14_0125_c2.md) | 250班B 01:25回 最終1本候補班（latch-rtc切り分け5分岐、strikethroughは7px差、最大【+1】・期待条件付き【+1】・主張可能【+0】） |
| 2026-12-14 | [apu_loop_2026-12-14_0125_c3.md](apu_loop_2026-12-14_0125_c3.md) | 250班B 01:25回 台帳照合班（計画11行はFAIL25内数・重複なし、sgb-ext前提疑いで制約下最大【+10】→249、期待【+5】・主張可能【+0】） |
| 2026-12-14 | [apu_loop_2026-12-14_0130_summary.md](apu_loop_2026-12-14_0130_summary.md) | APUループ班 01:30回 総括（250計画 第1陣duty・第2陣nrx2、合算隔離測定243/264・退行0、最大【+4】・期待【+3】・主張可能【+0】） |
| 2026-12-14 | [apu_loop_2026-12-14_0130_duty.md](apu_loop_2026-12-14_0130_duty.md) | APUループ班 01:30回 第1陣 duty（不一致[100][101]に局在、E2bで両CH PASS、最大【+2】・期待【+1】・主張可能【+0】） |
| 2026-12-14 | [apu_loop_2026-12-14_0130_nrx2.md](apu_loop_2026-12-14_0130_nrx2.md) | APUループ班 01:30回 第2陣 nrx2_speed_change（36/72は音量1段低い系統ずれ、V1で両CH PASS、最大【+2】・期待【+2】・主張可能【+0】） |

## 方針

- 数字は飾らない。測定条件と一緒に載せる。
- 説明できない PASS より、理由の分かる FAIL。
- 隠しコマンドのボタン順は載せない。
- 公開物には、リコ以外の個人名は載せない。
- ROM・セーブ・boot ROM・SGB1.sfc は入れない。

## 現在の精度（2026-12-10、PPU WIP）

- STD マニフェスト 154/6/3、CGB マニフェスト 153/7/3、GATE PASS、0 回帰
- Mooneye 97/105（意図したハードウェア構成で集計。残り intr_2_mode0_timing_sprites（#38）は理由の分かる FAIL のまま、未解決）
- Mealybug DMG 24/24、CGB-C 11/20、CGB-D 17/20
- Blargg 47/51（oam_bug 2・4・5・8 は既知の未実装のため FAIL）、dmg-acid2 0px、cgb-acid2 0px（色補正 OFF で再測定し MD5 完全一致を確認）

公開版 0.8.7.5a の数字は STD 147/13/3、CGB 146/14/3、Mooneye 89/105。WIP の数字と混同しないこと。
