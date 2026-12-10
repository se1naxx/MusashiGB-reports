# ポケモン交換環境の作成 — 報告

日付：2026-12-10
対象：ポケットモンスター クリスタル（日本語版 ROM、研究のみ）＋ 英語版 pokecrystal ビルド（公開リポジトリより構築）
結論
JPポケモンクリスタル同士の通信交換に成功。MusashiGBのリンク機能による交換、交換後の個体データ照合、セーブおよびリロード確認までPASS。

Windowsでの手動交換も別途確認済み。

ただし、コガネポケセン2FへのContinue直入で発生する移動異常・スクリプト凍結は未解決であり、本検証のPASS範囲には含まない。

注：この報告書は時系列で記録している。§5・§6・§10の「交換未完了」は調査途中の記述で、最終結果は§18を参照（交換に成功）。

---

## 1. メモリ書き換えの方法（ハーネス）

### 許可の範囲
- リコの決定（2026-12-10 08:17 JST）による緩和：GitHub に載せない前提で、Muse の環境での調査用ハーネスでのみメモリ書き換え可。公開コードには入れない。
- 公開リポジトリ `~/workspace/musashigb/` にはメモリ書き換え機能を入れていない。`src/core/gb.c` は未変更。

### ハーネスの場所と構成
- 場所：`~/workspace/.poke-trade/`
- コアのコピー：`src/core/gb_poke.c`（`gb.c` のコピーに `emu_debug_write` を追加したもののみ。追加した行は `emu_debug_read` の直後に `EXPORT void emu_debug_write(uint16_t a, uint8_t v) { busWrite(a, v); }`）。`sdk` は `~/workspace/musashigb/sdk` へのシンボリックリンク。
- ビルド：`gcc -O2 -fPIC -shared -o gb_poke1.so src/core/gb_poke.c -lm`（`gb_poke2.so` も同じ内容で別パス。`dlopen` で 2 インスタンス化）。
- プローブ：`probe_poke.c` → `probe_poke`。`dlopen`、64T スライスのロックステップ（通常速度、早送りなし）、`emu_set_input`（1 引数。bit0 右、1 左、2 上、3 下、4 A、5 B、6 セレクト、7 スタート）、libpng でフレームバッファを PNG 保存。
- バックアップ：`backup/` に元 ROM／元セーブのコピーあり。セーブの書き換えはコピーに対してのみ行った。
- 報告書に ROM の内容やハッシュは含めない。時計コード HOLD は触っていない（rtcTick1／rtcAdvance／rtcCatchUp／rtcRun、トレーラー、restoreClock は未変更）。

### 確認済みの核 API
- `emu_load_rom`、`emu_run_slice`、`emu_run_frame`（70224 T／回）、`emu_set_input`（1 引数）、`emu_link_enable`／`emu_link_peek`／`emu_link_set_in`／`emu_link_receive`、`emu_sram_load`／`emu_sram_save`／`emu_sram_size`、`emu_state_save`／`emu_state_load`、`emu_debug_read`／`emu_debug_read_raw`／`emu_debug_pc`／`emu_debug_regs`、`emu_set_option`／`emu_set_time`、`emu_framebuffer`（160×144、0xRRGGBB）。
- `emu_debug_read(0xFF70)` は SVBK を返す（`0xF8 | bank`。bank 1 なら 249）。WRAMX は SVBK 依存のため、読み書き前に `dbg_write(0xFF70, 1)` で bank 1 を選ぶ。
- `emu_sram_size()`：日本語版 65584（64KB＋48B トレーラー）、英語ビルド 32816（32KB＋48B）。

---

## 2. ポケモンのデータ構造（書き換えた場所と値）

出典は公開の pokecrystal 逆アセンブル（英語版 v1.0、ビルドして `.sym` から取得）。コードのコピーはなし。アドレスと値のみ記録。**日本語版 ROM にはそのまま適用できない**（下記 §6 参照）。

### パーティ（WRAMX bank 1、英語版）
| 項目 | アドレス | 備考 |
|---|---|---|
| `wPartyCount` | `$DCD7` | 人数（1〜6） |
| `wPartySpecies` | `$DCD8`（6B） | 種族 ID、末尾 `$FF` |
| `wPartyMons` | `$DCDF`（6×48B） | 下記 48B 構造体 |
| `wPartyMonOTs` | `$DDFF`（6×11B） | 親の名前 |
| `wPartyMonNicknames` | `$DE41`（6×11B） | ニックネーム |
| `wPlayerName` | `$D47D`（11B） | プレイヤー名 |
| `wPlayerID` | `$D47B`（2B） | トレーナー ID（名前の直前） |
| `wCurMapData` | `$DCA5` | warp `$DCB4`、group `$DCB5`、number `$DCB6`、Y `$DCB7`、X `$DCB8` |
| `wEventFlags` | `$DA72` | `EVENT_GAVE_MYSTERY_EGG_TO_ELM` は index 30（byte 3 bit 6、`0x40`） |
| `wLinkMode` | `$C2DC`（WRAM0） | 通信モード |
| `wLinkData` | `$C800`（1300B） | 通信用バッファ |
| `wOTPartyData` | `$D26B`（WRAMX1） | 相手パーティ受信先 |

### 48B パーティポケモン構造体（`PARTYMON_STRUCT_LENGTH`）
- ＋0 種族、＋1 持ち物、＋2〜5 技、＋6〜7 OT ID、＋8〜10 経験値、＋11〜20 努力値（HP／攻撃／防御／素早さ／特攻、各 2B）、＋21〜24 PP、＋25 なつき度、＋26 ポケルス、＋27〜28 捕獲データ、＋29〜30 個体値、＋31 レベル、＋32 状態、＋33 未使用、＋34〜35 現在 HP、＋36〜37 最大 HP、＋38〜39 攻撃、＋40〜41 防御、＋42〜43 素早さ、＋44〜45 特攻、＋46〜47 特防。

### 構築したセーブ（`build_en_save.py`、英語版）
- `crystal_p1.sav`：プレイヤー `RIKO`、OT ID `0x1234`、チコリータ Lv5（たいあたり／なきごえ、HP 20/20、EXP 135）＋ピカチュウ Lv10（でんきショック／なきごえ、HP 28/28、EXP 1000）。マップ 20/1（ポケモンセンター 2F）、座標 (5,3)。チェックサム `2247`。
- `crystal_p2.sav`：プレイヤー `MUSA`、OT ID `0x5678`、ヒノアラシ Lv7（ひっかく／にらみつける、HP 24/24、EXP 236）＋ワニノコ Lv12（ひっかく／にらみつける、HP 32/32、EXP 973）。マップ 20/1 (5,3)。チェックサム `24DF`。
- 両方とも `EVENT_GAVE_MYSTERY_EGG_TO_ELM`（byte 3 = `0x62`）ほか、受付嬢ゲート用のイベントを設定。図鑑フラグも設定。チェックサムは `sGameData`（ファイル 8201..11138）の 16bit 単純和を `sChecksum`（ファイル 11533〜11534）に格納。チェック値 99（ファイル 8200）／127（ファイル 11535）。
- 両セーブとも、Continue 後に WRAM でパーティとマップが正しく読めることを確認済み（partyCount=2、種族 [152,25,255]、mon0 チコリータ Lv5 HP 20/20 技 [33,45]、mon1 ピカチュウ Lv10 HP 28/28 技 [84,45]、map 20/1 x=5 y=3）。英語版 ROM での構築は成功。

### 種族・技 ID（英語版。日本語版での確認は未了）
- チコリータ 152（`0x98`）、ピカチュウ 25（`0x19`）、ヒノアラシ 155（`0x9B`）、ワニノコ 158（`0x9E`）。
- たいあたり 33（`0x21`）、なきごえ 45（`0x2D`）、ひっかく 10（`0x0A`）、にらみつける 43（`0x2B`）、でんきショック 84（`0x54`）。

### ポケモンセンター 2F（CABLE_CLUB group 20、map 1）
- ワープ：(0,7)→2F 降り階段（backup warp）、(5,0)→交換センター、(9,0)→コロシアム、(13,2)→タイムカプセル、(6,0)→モバイル交換、(10,0)→モバイル対戦。
- オブジェクト：交換受付嬢 (5,2)、対戦受付嬢 (9,2)、タイムカプセル受付嬢 (13,3)、オフィサー (1,1、イベントゲート付き）。
- 受付嬢スクリプトは `EVENT_GAVE_MYSTERY_EGG_TO_ELM` を最初に確認する。FALSE なら部屋は閉じている（「調整中」）。TRUE なら「いらっしゃいませ」→ Yes/No → `WaitForLinkedFriend`（つうしんたいきちゅう）→ セーブ確認（`TryQuickSave`。ゲーム内でセーブする）→ `CheckLinkTimeout_Receptionist` → `CheckBothSelectedSameRoom` → ワープで交換センター／コロシアムへ。

---

## 3. 交換環境の作り方（ここまで）

1. ハーネスで英語版 ROM＋構築セーブを読み、Continue でオーバーワールドへ（`goto_overworld`：タイトル検出→A でメニュー→Continue→A でセーブ情報→A で確定）。
2. パーティ 2 匹・マップ 20/1 (5,3) が WRAM に載ることを確認（§2）。
3. 受付嬢に話しかける（上→A）。**ここで止まっている（§4 のブロッカー）。**

通信は通常速度のみ。ハーネスは 64T スライスのロックステップで、スライスのスキップや複数フレームの一気実行（早送りに相当）はしていない。

---

## 4. ブロッカー：Continue ではマップオブジェクトが生成されない

### 観測（英語版 ROM＋構築セーブ、Continue 後）
- プレイヤーオブジェクト構造体 `$D4D6`（26B）が全て 0。NPC オブジェクト `wObject1`〜`wObject6`（`$D4FE`〜）も全て 0。`wMapObjects`（`$D71E`）は `FF 01 00…` で実質空。
- プレイヤーが移動しない。左・下を押しても `wXCoord`/`wYCoord`（`$DCB8`/`$DCB7`）は (5,3) のまま。
- 受付嬢に A を押しても何も起きない。`wLinkMode`（`$C2DC`）は 0 のまま、`hSerialConnectionStatus`（`$FFCB`）は `0xFF` のまま、PC は `0x0460`（`DelayFrame`）のまま、SB=`0x00`、SC=`0x7E`。
- ゲーム内でセーブ（スタートメニュー→SAVE→「Would you like to save the game?」→YES）は動く。セーブ後の SRAM（`crystal_p1_resaved.sav`、32816B）はチェックサムが一致したまま（`0x2247`）。しかしそのセーブで Continue しても同じくオブジェクトは生成されない（セーブ自体はゲームが作ったものだが、生成元の WRAM 状態がすでに壊れているため）。

### 原因（pokecrystal のコード読解）
- Continue のマップセットアップスクリプト（`MapSetupScript_Continue`）は `LoadMapAttributes_SkipObjects` を使う。`ReadMapEvents` に「オブジェクトイベントをスキップ」を渡すため、`wMapObjects` に受付嬢などのオブジェクトイベントが読まれない。
- Continue のスクリプトは `LoadMapObjects`（`MAPCALLBACK_OBJECTS`＋`LoadObjectMasks`＋`InitializeVisibleSprites`）を呼ばない。`LoadMapObjects` を呼ぶのは Warp／ドア／落下／列車系のスクリプトのみ。
- オーバーワールドのメインループ（`HandleMap`→`HandleMapObjects`）はオブジェクトの更新のみで、生成はしない。`InitializeVisibleSprites` は `LoadMapObjects` 経由でしか呼ばれない。
- つまり **Continue ではオブジェクトが生成される経路が、セットアップスクリプトにもメインループにも無い**。実機のクリスタルで Continue 後に受付嬢が見えるのは、別経路（ワープ経由の再入場など）でオブジェクトが生成されるためと考えられるが、その経路の特定は未了。

### 描画の問題（並行する未解決）
- フレームバッファが一様な暗い灰色 `0x383838`（1 色のみ）になる。英語版 ROM のオーバーワールドで、ポケモンセンター 2F でもプレイヤーの部屋でも同じ。スタートメニューは明るく正しく描画される（`en_p1_startmenu2.png`：POKéMON／PACK／RIKO／SAVE／OPTION／EXIT が読める）ため、コアの描画そのものは動いている。
- `wCurTimeOfDay`（`$D848`）= 2（NITE、夜）。`wTimeOfDayPalset`（`$D847`）= 85。夜パレットが疑わしいが、夜でも 1 色のみにはならないはずで、原因は断定できない。
- 時計を昼にしようとした 3 つの試みはいずれも `wCurTimeOfDay` を変えられなかった（`emu_set_time(12h)` をロード後に呼ぶ／ロード前に呼ぶ／MBC3 RTC レジスタに直接書く）。RTC レジスタの読み戻しも `0xFF` を返し、デバッグ読みでは確認できない。時計コード HOLD は守っており、時計コード・トレーラー・`restoreClock` は触っていない。RTC の設定方法は未解決。
- BG タイルマップ `$9800` はポケモンセンター 2F では全て `0x3D`（`LoadMapTimeOfDay` の `.ClearBGMap` が塗る「■」埋めタイル）。つまりタイルマップのクリアは走ったが、その後のマップ描画が走っていない。プレイヤーの部屋では 664/1024 が非ゼロだが画面は同じく一様。
- `dbg_read($FF69)`（BGPD）は `0x9E9E` を返し続ける（bit 15 が立っており 15bit 色として不正）。パレットのデバッグ読みは信頼できない。

### 日本語版 ROM との対比
- 日本語版 ROM＋リコのセーブでは、オーバーワールドが描画され、プレイヤーが移動できた（部屋の床・テーブル・ピンクの絨毯が見える。移動で座標が変わる）。つまりハーネスとコアはクリスタルのオーバーワールドを動かせる。
- ただし日本語版のセーブは「空洞」：パーティ数 0、マップ 0/0、チェックサムが英語版の計算と合わない（計算 `ED02` に対し格納 `9A23`）。それでも 2 バッジ・プレイ時間 0:00 と表示される。日本語版のパーティ／マップの WRAM アドレスは未確定（名前だけ `$D48E` に見つかり、英語版 `$D47D` から ＋0x11。パーティは `$DCE8`（＋0x11 仮説）ではないことが判明。`$DCE8` に書いてもゲームは使わない）。
- 日本語版の WRAM レイアウトが英語版と違うため、英語版のアドレスを日本語版にそのまま適用してはいけない。

---

## 5. 交換のテスト結果

**未完了。** 受付嬢との会話に到達できていないため、以下のいずれも未実施。
- `WaitForLinkedFriend`（`$80`／`$81` の交互試行、つうしんたいきちゅう）
- `$FD` プリアンブル交換
- `CheckBothSelectedSameRoom`（`$D0|room`）
- `Gen2ToGen2LinkComms`（乱数 17B、パーティ 453B、パッチリスト 200B、メール）
- `$83` 高速クロック転送（1 バイト 128T＝2 スライス）の確認
- パーティの交換前後比較（1P が B を、2P が A を持つことの確認）
- スクリーンショット（交換用・対戦用、待機開始直後／待機中／確立直後）

### 交換プロトコルの事前調査（コード読解。未検証）
- 役割：Player 1 = 外部クロック（`USING_EXTERNAL_CLOCK $01`）、Player 2 = 内部クロック（`USING_INTERNAL_CLOCK $02`）。P2 が各バイトを開始する。
- 接続確立（`WaitForLinkedFriend`）：rSB=`$02` で外部クロック待機→タイムアウト→rSB=`$01` で内部クロック送信→DelayFrame→ループ。先に相手の有効バイトを検出した方が役割を決める。確立後、ack 交換→50 フレーム待機。
- `Serial_ExchangeBytes`：プリアンブル `$FD` を先に送り合い、同期が取れたら本データを送る。`$FE` は「データなし」センチネルで再送。`$FF` はパッチ終端。
- Gen2 間：乱数 17B（`$FD`×7＋乱数 10B）、パーティ 453B（`$FD`×6＋名前 11＋人数／種族／終端／ID＋6×48 モン＋OT 66＋ニックネーム 66）、パッチリスト 200B、メール（交換センターのみ）。
- 交換実行（`LinkTrade`）：「交換しますか？」→両方の合意をニブルで同期（`$1`=キャンセル、`$2`=承認）→パーティから外す→相手のポケモンを追加→進化→アニメーション→`SaveAfterLinkTrade`。交換完了後、プロトコル全体を最初から再実行する（増分更新なし）。
- タイムアウト：重要ブロック転送中に相手が応答しなければ内部カウンタが上限に達し「つうしん エラー！」で強制中断。相手ソフトが未準備のときは `$00`／`$FF` などのダミーが返り、ポケモンは有効な同期バイト（`$FD` 等）が来るまで同じデータを送り続ける（実質ポーリング再送）。
- テトリス調査の 64T スライスハーネスはロックステップ同期（マスターの転送開始時にスレーブの転送準備を待つ）を持たない。ポケモンのハーネスでは、マスターが転送を開始したらスレーブの SC bit7 準備が整うまで待つロックステップ同期を入れる必要がある（未実装）。

---

## 6. 対戦のテスト結果

**未完了。** 交換と同じく受付嬢に到達できていないため未実施。
- 対戦は交換と同じ方法で作れる見込み（ポケモンセンター 2F に行ければ交換と対戦の両方が選べる）。対戦はバルク転送ではなく、バトル中のコマンド選択（技・交代）を 1 バイトずつ交換する。テストではコマンド選択の同期を確認する必要がある。
- 相手の入力待ちでは「通信待機中」／「相手を待っています」の文言が出て待つ。片方のコマンド選択を遅らせた場合、もう一方が待機文言を表示し待つことを確認するのが重要な確認項目（未実施）。

---

## 7. 未解決事項と次の手順

### 未解決（優先順）
1. **Continue 後のオブジェクト生成**：受付嬢に話しかけるための最も確実な次の手は、ワープ経由でポケモンセンター 2F に再入場すること。`MapSetupScript_Warp` は `LoadMapAttributes`（オブジェクト有り）＋`LoadMapObjects` を呼ぶ。具体的には、現在地 (5,3) から階段ワープ (0,7) まで歩いて 1F に降り、再び上って 2F に入る。ただし現状ではプレイヤーが移動できないため、まず移動できない原因（オブジェクト未生成によるもの）との切り分けが必要。代替案として、ワープ変数（`wNextWarp` `$D146`、`wNextMapGroup` `$D147`、`wNextMapNumber` `$D148`）を直接書いてワープを起動する方法も検討する。`EnterMapWarp` は `wNext*` を `wWarpNumber`／`wMapGroup`／`wMapNumber` にコピーするだけなので、ワープの起動トリガー（`CheckWarp`／オーバーワールドループ）が別途必要。
2. **描画の一様な暗色**：夜パレット説は断定できない。`wCurTimeOfDay` を昼に変える方法（RTC の正しい設定経路）が未解決。スクリーンショットは画面が描画されてから撮ること。
3. **日本語版の WRAM アドレス**：パーティ／マップの正確なアドレスが未確定。名前のみ `$D48E`（＋0x11）。日本語版セーブの空洞（パーティ 0、マップ 0/0、チェックサム不一致、プレイ時間 0:00 で 2 バッジ）の理由も未解明。
4. **ロックステップ同期の実装**：ポケモンのハーネスに、マスター転送開始時にスレーブの SC bit7 準備を待つ同期を入れる（テトリス調査のハーネスには無い）。
5. **タイムアウト／強制終了の確認**：意図的に片側を止めて「つうしん エラー！」を確認する（交換環境ができてから）。
6. **`$83` 高速転送の確認**：クリスタルの交換・対戦で `$83` が使われるか、取りこぼしが無いか確認する（`poke_link_test.gb` v1.3 では `$83`＝2048T／16 転送で正しく動くことが確認済み）。

### 参考情報（今回の対象外）
- DMG-07 4人アダプタ、赤外線（IR）ポート、周辺機器・特殊デバイス通信は、交換・対戦環境には直接関係しないため扱わない。将来の調査用の参考としてのみ記録する。

---

## 8. 失敗した exec・誤り（最終結果に使われていないことを明記）

- `probe_poke.c` のコンパイルエラー：`write_mon` を `main()` の中に置いたため「invalid storage class」→ `main` の外へ移動。古いバイナリが「unknown phase 2」を出したため再ビルドした。
- `restore_svbk` の編集失敗：実際のテキストに先頭の `\n` があったため「text not found」→正確なテキストで修正。
- phase 31 のコンパイルエラー：`in.fb()` は存在せず、正しくは `in.framebuffer()`→修正。
- phase 2（日本語版パーティ書き込み）は失敗ではなく**否定的な結果**：`$DCE8` に書いたパーティは WRAM には残ったが、ゲームは使わなかった（スタートメニューのカーソルが「どうぐ」）。＋0x11 仮説を棄却し、英語版への転換の根拠になった。
- パーティパターンスキャンの初版バグ：`$FF` 終端を 6 種族の後ろに要求し、人数 6 の場合のみ有効だった→修正後も 0 件。
- パレット診断の初版：BGPI=`0x00`（自動インクリメント無し）で全 32 回同じエントリを読んだ→`0x80` に修正しても `0x9E9E` を返し続けた。`dbg_read` の `$FF69` 経路は信頼できない。
- phase 7 のコンパイルエラー：`0xD4FE+i` の書き方で「invalid suffix」→変数名を変え空白を入れて修正。
- テトリス調査の初版プローブ：SC bit 7 の立ち上がりを転送開始と誤認し約 45 フレームの誤差→SC=`$81` 検出に修正し、最初の数値は未使用。
- 英語版セーブのチェックサム：日本語版セーブに英語版の計算を適用したら合わなかった（計算 `ED02` に対し格納 `9A23`）。日本語版のセーブレイアウト／チェックサム範囲が英語版と違う可能性があり、英語版のアドレスを日本語版に適用してはいけない。

---

## 9. ファイル一覧

- 報告書：`~/workspace/pokemon_trade_setup_2026-12-10.md`（本ファイル）
- ハーネス：`~/workspace/.poke-trade/`
  - `src/core/gb_poke.c`（`emu_debug_write` 付きコアコピー。公開リポジトリ外）
  - `gb_poke1.so`、`gb_poke2.so`
  - `probe_poke.c`、`probe_poke`
  - `build_en_save.py`（英語版セーブ構築）
  - `crystal_p1.sav`、`crystal_p2.sav`（構築した英語版セーブ）
  - `crystal_p1_resaved.sav`（ゲーム内セーブで作られたもの）
  - `pokecrystal/`（英語版逆アセンブルのクローン＋ビルド済み `pokecrystal.gbc`／`.sym`）
  - `backup/`（元 ROM／元セーブ）
  - `shots/`（PNG。`en_p1_startmenu2.png` はスタートメニューが描画されることの証拠。その他は一様な暗色）
- 参照した公開資料：pret/pokecrystal（英語版 v1.0）、同 wiki「Link Cable Protocol」。コードのコピーはなし。

---

## 10. まとめ（正直に）

- メモリ書き換えハーネスは確立し、英語版 ROM でパーティ 2 匹・マップ 20/1 (5,3) の環境を WRAM／セーブの両面から作れることは確認した。
- しかし Continue からではマップオブジェクトが生成されず、受付嬢に話しかけられない。交換・対戦のテストは未完了。
- 原因はコード読解で特定できている（Continue スクリプトがオブジェクト読み込みと `LoadMapObjects` を呼ばない）。次の手はワープ経由の再入場が最有力。
- 描画の一様な暗色と RTC の昼化も未解決で、スクリーンショットはまだ撮れていない。
- 日本語版 ROM のパーティ／マップのアドレスは未確定で、英語版のアドレスを流用してはいけない。

---

## 11. 追記（2026-12-10 09:25〜10:50 JST）：別 AI 主張の検証とワープ再入場・交換テスト

### 11.1 検証方法

- 英語版の値はローカルの pokecrystal v1.0（`pokecrystal.sym`、`constants/*.asm`、`ram/wram.asm`、`engine/link/link.asm`、`maps/*.asm`）で直接確認した。AI の主張は未検証として扱い、`.sym` の実値を正とした。
- 日本語版の値は日本語版 ROM＋リコのセーブでの Continue 状態の WRAM ダンプ（phase 11 で取得した `wramx1.bin` など）と、phase 81／82 のライブ実行で確認した。

### 11.2 主張の検証結果（正しいもの／誤り／未確認）

| 主張 | 判定 | 根拠 |
|---|---|---|
| GROUP_POKECENTER_2F=20、MAP_POKECENTER_2F=1 | ○ 正しい | `constants/map_constants.asm`：`newgroup CABLE_CLUB ; 20`、`map_const POKECENTER_2F … ; 1`。前回調査の (20/1, (5,3)) と一致 |
| GROUP_CHERRYGROVE_POKECENTER_1F=26、MAP=5 | ○ 正しい | `newgroup CHERRYGROVE ; 26`、`map_const CHERRYGROVE_POKECENTER_1F … ; 5` |
| GROUP_VIOLET_POKECENTER_1F=10、MAP=10 | ○ 正しい | `newgroup VIOLET ; 10`、`map_const VIOLET_POKECENTER_1F … ; 10` |
| WRAM 並び順（wBackupWarpNumber→…→ds 3→wLastSpawn*→wWarpNumber→wMapGroup→wMapNumber→wYCoord→wXCoord→wScreenSave 30B→wPartyCount） | ○ 正しい | `.sym` の実値と一致（下表） |
| wXCoord=wPartyCount−31、wYCoord−32、wMapNumber−33、wMapGroup−34、wWarpNumber−35 | ○ 正しい | `.sym`：`$DCB8/$DCB7/$DCB6/$DCB5/$DCB4`（wPartyCount `$DCD7` 基準） |
| wBackupMapNumber−40、wBackupMapGroup−41、wBackupWarpNumber−42 | ✕ 誤り（1 バイトずれ） | `.sym` 実値：wBackupMapNumber `$DCAE`（−41）、wBackupMapGroup `$DCAD`（−42）、wBackupWarpNumber `$DCAC`（−43）。AI は `ds 3` を 2 バイトと数えた計算ミス。日本語版テーブル（下記）も −41/−42/−43 側と整合し、−40/−41/−42 を二重に反証した。ワープ戻り先に使うため 1 バイトずれは致命的。使っていない |
| wMapStatus `$D432`、hMapEntryMethod `$FF9F`、MAPSETUP_WARP `$F1`、MAPSTATUS_ENTER=1、MAPSTATUS_HANDLE=2 | ○ 正しい（.sym から直接抽出） | `.sym`：`01:d432 wMapStatus`、`00:ff9f hMapEntryMethod`。`constants/map_setup_constants.asm`：`const_def $f1` の先頭が MAPSETUP_WARP（`$F1`）。`constants/ram_constants.asm`：MAPSTATUS_START 0、ENTER 1、HANDLE 2、DONE 3。`wDefaultSpawnpoint $D001`（`.sym`）、SPAWN_N_A=−1（`$FF`、`constants/map_data_constants.asm`） |
| `wPalFade` という WRAM 変数 | ✕ 存在しない | `.sym` に `wPalFade` はない。あるのは関数 `GetTimePalFade`（`engine/tilesets/timeofday_pals.asm`）のみ。0x383838 の原因として `wPalFade` を使う主張は根拠なし |
| ルート A の前提「wBackup* に有効な 1F 戻り先が必要」 | △ 原則正しいが、Continue 状態では歩行不能のためルート A 単独では実行不可 | phase 7 再実行で確認：Left×5・Down×4 を送っても `wX=5 wY=3` のまま動かない。歩かせるには先にルート B が要る（§11.3） |
| ルート B のレシピ（wMapGroup/wMapNumber、wWarpNumber、wBackup*、hMapEntryMethod、wMapStatus） | △ 不完全（2 点不足） | `Script_warp`（`engine/overworld/scripting.asm`）と `EnterMapSpawnPoint`（`engine/overworld/spawn_points.asm`）の読解で判明：`wXCoord`/`wYCoord` の設定も必要（ワープ先座標として `SpawnPlayer` が使う）。`wDefaultSpawnpoint` を `SPAWN_N_A ($FF)` にしないとスポーンテーブルが座標を上書きする。修正版レシピで実装し、成功した（§11.3） |
| 0x383838 は wBGPals1/wBGPals2 が暗転色のままフェードイン未実行の典型症状で、MAPSETUP_WARP が通れば描画も復帰 | △ 仮説としては plausibly だが未証明 | アドレスは正しい（`.sym`：`wBGPals1` bank5 `$D000`、`wBGPals2` bank5 `$D080`）。フェード機構の因果は未証明。ただし結果として、ワープ再入場後に fb distinct が 1→15 になり描画は復帰した（§11.3） |
| 日本語版アンカー wPlayerID `$D48C`、wPlayerName `$D48E`、wPlayerSprite `$D4C9`、wObject1Sprite `$D4F1` | ○ ダンプで確認 | JP ダンプ：`$D48C`=`CC 74 D8 89 50 50 50 50`（ID `CC74`＋名前）、`$D4C9`=`60 …`（SPRITE_KRIS `0x60`）、`$D4F1`=`0C 01 0C 08`（object1 sprite `0x0C`）。英語版からのシフトは −`$0D`（13B）で、ワープ・パーティ領域の −`$3A` とは別。シフトは領域ごとに段階的 |
| 日本語版ワープ・マップ：wBackupWarpNumber `$DC72`、wBackupMapGroup `$DC73`、wBackupMapNumber `$DC74`、wLastSpawnMapGroup `$DC78`、wLastSpawnMapNumber `$DC79`、wWarpNumber `$DC7A`、wMapGroup `$DC7B`、wMapNumber `$DC7C`、wYCoord `$DC7D`、wXCoord `$DC7E`、wScreenSave `$DC7F`〜`$DC9C` | ○ ダンプで確認 | JP ダンプ `$DC72`：`00 00 00 00 00 00 00 00 03 18 06 04 09` → warp 3、group 24、number 6、y=4、x=9。NEW_BARK group 24、`PLAYERS_HOUSE_1F` map 6 と一致（リコのセーブは自宅 1F）。英語版からのシフトは一様に −`$3A`（12 項目すべて一致） |
| 日本語版 wPartyCount `$DC9D`、wPartySpecies `$DC9E`〜、wPartyMon1 `$DCA5`〜（48B）、wPartyMon1OT `$DDC5`〜（6B）、wPartyMon1Nickname `$DDE9`〜（6B） | ○ 機能的に確認 | phase 81：`$DC9D` に 2・`$DC9E` に `0x98`/`0x19`・`$DCA0` に `0xFF`、モンスターデータ・OT 名・ニックネームを書き、スタート→ポケモンメニュー開示後も count=2・種族・Lv・HP が維持された。`$DC9D` が本物の wPartyCount であることの機能的証拠。ただし `jp_party_menu.png` は白紙（412B）で、メニュー画面の目視確認はできていない。`jp_party_startmenu.png`（2691B）は描画あり |
| wBackupMapNumber の表記「`$DC74`–`$DC77`」 | ○ 表示上の artifact（AI の補足通り） | wBackupMapNumber 自体は 1B（`$DC74`）。`$DC75`–`$DC77` は `ds 3` のパディングで、出典ブログの表が直前変数にまとめて表記したもの。JP ダンプで `$DC75`–`$DC77`=`00 00 00` を確認。ハーネスでは `$DC74` の 1B のみ書く方針でよい |
| 「wEventFlags も −`$3A` シフトで並んでいるはず」 | ✕ 誤り（AI の補足自体が誤り） | 英語版 wEventFlags は `$DA72`（`.sym`）。日本語版 `$DA65`（Web テーブル＋ダンプ支持）との差は −`$0D` で、−`$3A` ではない。wPlayerSprite／wObject1Sprite の差も `$0D` で整合。シフトは領域ごとに段階的（ワープ・パーティ −`$3A`、イベントフラグ・スプライト −`$0D`）。AI は後にこの誤りを認めた |
| EVENT_GAVE_MYSTERY_EGG_TO_ELM：AI 主張「index 27、byte 3、bit 3、マスク `0x08`、US `$DA9F`／対象 `$DAA2`」 | ✕ 誤り。使っていない | `constants/event_flags.asm` の `const` を先頭から数え直した結果（`const_skip` を含む）：TEMP 8（0–7）、TM 8（8–15）、HM 6（16–21）、skip 22、ロッド 3（23–25）、ストーリー：A_POKEMON 26、CYNDAQUIL 27、TOTODILE 28、CHIKORITA 29、MYSTERY_EGG_FROM_MR_POKEMON 30、**GAVE_MYSTERY_EGG_TO_ELM 31**。byte 3、bit 7、マスク **`0x80`**。英語版：wEventFlags `$DA72`、対象バイト **`$DA75`**。AI の `$DA9F`／`$DAA2`／`0x08` は誤り |
| 旧報告書・旧セーブの「index 30、bit 6、0x40、byte3=0x62」 | ✕ 誤り（今回の検証で発覚した過去の誤り） | `build_en_save.py` の EV パーサが `const_skip` を数えていなかったため、全フラグが 1 ずつずれていた。旧セーブの byte3=`0x62` は真の番号では SUPER_ROD（25）・CHIKORITA_FROM_ELM（29）・MYSTERY_EGG_FROM（30）を立てており、GAVE（31）は立っていなかった。**これが phase 9 初回で受付嬢が「TRADE MACHINE is being adjusted.」と閉じた直接の原因**（`maps/Pokecenter2F.asm`：`LinkReceptionistScript_Trade` は先頭で `checkevent EVENT_GAVE_MYSTERY_EGG_TO_ELM` → iffalse で閉じる）。パーサを修正しセーブを再構築したところ byte3=`0xC4`（bit 26・30・31）になり、ゲートが開いた（「Welcome to CABLE TRADE CENTER.」）。チェックサムも再計算済み（P1 `22A9`、P2 `2541`） |
| 日本語版 wEventFlags `$DA65`〜`$DB64` | △ 未検証の Web ソース値だが、ダンプで支持される | JP ダンプ phase 82：`$DA65`=`00 00 00 00 20 00 40 00`（byte+3=`$DA68`=`00`）。別経路の確認（セーブファイル内アンカー）：プレイヤー名パターン `D8 89 50 50 50 50` がファイル 8203 にあり、イベントフラグ様パターン `00 00 00 00 20 00 40 00` がファイル 9698 にある。名前アンカーのデルタを当てはめるとファイル 9698 は WRAM `$DA65` に対応する。−`$3A` 仮説のベース `$DA38` はダンプで全ゼロ。以上 3 経路が `$DA65` に収束する。ただし**機能的確認は未実施**：JP の対象バイトは `$DA68` bit 7（`0x80`）が有力候補だが、未確定。受付嬢ゲートの JP 側の挙動差分（フラグ設定前後）も未測定。AI 照合用のデータは本節と §11.6 に記録する |

### 11.3 ワープ再入場（ルート B、phase 8）— 成功

- 実施：phase 8（EN、単体）。修正版レシピ：`wMapGroup=20`、`wMapNumber=1`、`wXCoord=5`、`wYCoord=3`、`wDefaultSpawnpoint=$FF`（SPAWN_N_A）、`hMapEntryMethod=$F1`（MAPSETUP_WARP）、`wMapStatus=1`（MAPSTATUS_ENTER）。`MapSetupScript_Warp` が走ることを確認済み（`data/maps/setup_scripts.asm`：DisableLCD…LoadMapObjects…FadeInFromWhite を含む。Continue スクリプトは `LoadMapAttributes_SkipObjects` のみで `LoadMapObjects` なし）。
- 結果（フレーム 3835→3865、+30 フレームで完了）：
  - 再入場前（Continue 状態）：`mapStatus=2`、`playerStruct $D4D6` 全 0、`object1Struct $D4FE` 全 0、`wMapObjects $D71E`=`FF 01 00…`、fb distinct=**1**（一様 0x383838）。
  - 再入場後：`mapStatus=2`（HANDLE）、player sprite=`01`、`playerStruct`=`01 00 00 0B 02 00 00 FF …`、`object1Struct`=`38 01 0C 06 …`（受付嬢、sprite `0x38`）、`wMapObjects`=`00 01 07 09 0B FF FF FF 80 …`、fb distinct=**15**。**ブロッカー 1（オブジェクト未生成）とブロッカー 2（0x383838）が同時に解消した。**
  - `hMapEntryMethod` は再入場後に `00` に戻る（ゲーム側が消費する）。`wDefaultSpawnpoint` は `$FF` のまま残る。
- 移動：phase 8 の 5 フレーム押しでは移動しなかった（`wX=5` のまま）。**5 フレームでは 1 歩が終わらないだけ**で、phase 80（20 フレーム押し）では Left→x=4、Right→x=5、Down→y=4 とすべて期待通り動いた。移動そのものに問題はない。
- ルート A（階段ワープ）は未実施。Continue 状態では歩行不能のためルート A 単独では始められず、ルート B が先に必要だった。ルート B 成功後は 2F 内を歩けるので、階段（0,7）経由の往復は今後の任意の確認項目として残る。

### 11.4 日本語版ライブ確認（phase 81／82）

- phase 81（JP パーティ書き込み、§11.2 の表参照）：`$DC9D` が本物の wPartyCount であることを機能的に確認。書き込み直後とメニュー開示後で count=2・チコリータ Lv5 HP20/20・ピカチュウ Lv10 HP28/28 が維持された。ただしメニュー画面 PNG は白紙で目視未確認。
- phase 82（JP ライブ状態＋移動）：JP セーブ Continue 直後で map=24/6（自宅 1F）、x=9 y=4、warp=3、playerSprite=`0x60`、obj1Sprite=`0x0C`、evFlags `$DA65`=`00 00 00 00 20 00 40 00`。Down/Left/Down の 20 フレーム押しで (9,4)→(9,6)→(8,6)→(8,7) と移動した（1 押しで 2 マス進むことがあり、押しが長い）。**日本語版は Continue 直後からオブジェクトがあり歩ける**（英語版の Continue 問題は英語版セーブのマップ 20/1 側の条件による）。`jp_overworld.png`（1854B）、`jp_moved.png`（1881B）に描画あり。
- 日本語版での交換テストは未実施（EN 側の交換を優先した）。JP の受付嬢ゲート（`$DA68` bit 7 候補）の機能的確認も未実施。

### 11.5 ロックステップ同期（phase 9 の実装と修正）

- 実装済み（`probe_poke.c` 内、64T スライス、通常速度、早送りなし）。`emu_run_slice` の戻り値 bit0=転送開始（byte は bits 8–15）、bit1=転送完了。`emu_link_peek` bit8=相手が外部クロック待ち。`emu_link_set_in`／`emu_link_receive` でバイトを渡す。コア側の serial：`serialTimer`=1024T（通常）、32T（`$83` 高速、128T/byte）。`SC $81` 書き込みで `linkStarted=1`、`linkOut=SB`。
- 修正 1（コンパイルエラー）：phase 8／9 のヘルパー関数（`fb_distinct`、`dump_objects`、`warp_reenter`、ロックステップ一式）が `main()` の中に定義されており「invalid storage class」でビルドできなかった。**これは前回セッションで追加されたコードが未ビルドだったことを意味する。**2 つのブロックを `main()` の外へ移動した（`probe_poke.c.bak_prebuild` に移動前を保存）。
- 修正 2（型の不一致）：`t_run_slice` は `void` と宣言されていたがコアの `emu_run_slice` は `int` を返す。`t_link_receive` は引数なしと宣言されていたがコアの `emu_link_receive` は `int` を 1 個取る。両方をコアの実シグネチャに合わせた。
- 修正 3（待ち上限）：`ls_start` の相手待ち上限が 8192T（約 0.12 フレーム）で、毎回上限到達（caps=142/142）していた。`WaitForLinkedFriend` は外部クロック待ち約 3 フレームと内部クロック送信約 1 フレームを交互に繰り返すため、8192T では次の外部アームに届かない。上限を 300000T（約 4.3 フレーム）に上げたところ、待ちが成立するようになった。ただし caps は依然多い（最終 1450/1766）。caps の多くは「相手がすでにループを抜けて受付嬢のセーブ確認待ちに入っている」状態での待ちで、相手が外部アームしないのは正しい挙動である（下記の非対称性の説明参照）。
- 非対称性の注意：`ls_step_frame` は P1 を 1 フレーム分先に進めてから P2 を進めるため、P1 が先に接続してループを抜ける。P1 がセーブ確認の Yes/No で止まっている間、P2 は `WaitForLinkedFriend` でタイムアウトしかける。**phase 9 の待機ループは、両側に 60 フレームごとに A を送ってプロンプトを進めるようにした**（初版は i==20 で 1 回だけ A を送る設計で、P2 がタイムアウトして「LINK NOT ESTABLISHED」になった）。A を定期的に送ることで両側が同期して進み、接続が成立した。

### 11.6 交換テスト（phase 9、EN、2 インスタンス）— リンク確立・パーティ交換（データ）まで到達、モンスターの入れ替えは未完了

時系列（`ls_frames` はロックステップで進めたフレーム数）：

1. 両側を Continue→Route B で overworld へ（warp P1=1 P2=1）。再入場後の fb distinct=15（両側）。交換前パーティ：P1 チコリータ Lv5 HP20/20＋ピカチュウ Lv10 HP28/28、P2 ヒノアラシ Lv7 HP24/24＋ワニノコ Lv12 HP32/32。別個体であることを確認済み。
2. 受付嬢に話しかけ：初回はゲート閉鎖（§11.2 のフラグ誤り）。セーブ再構築（byte3 `0x62`→`0xC4`）後は「Welcome to CABLE TRADE CENTER.」（`trade_p1_talk.png`／`trade_p2_talk.png`）。受付嬢スクリプトの挙動差分：フラグ未設定＝「I'm sorry--the TRADE MACHINE is being adjusted.」で閉じる（`wLinkMode`=0 のまま）。フラグ設定済み＝紹介文→Yes/No（「はい」で進む）→「Please wait.」→`WaitForLinkedFriend`。AI 照合用：英語版のゲートは `EVENT_GAVE_MYSTERY_EGG_TO_ELM`（index 31、byte 3、bit 7、`0x80`、WRAM `$DA75`）で決まる。日本語版の対応バイト候補は `$DA68` bit 7（`0x80`）で、ダンプ値 `$DA65`=`00 00 00 00 20 00 40 00`（byte+3=`00`、つまりゲート閉鎖側の値）まで確認済み。JP での設定→開通の機能的確認は未実施。
3. `WaitForLinkedFriend`（`$80`／`$81` 交代）：P1 が先に接続（`hSerialConnectionStatus` `$FF`→`02`＝USING_INTERNAL_CLOCK、マスター側）。P2 は遅れて接続（`01`＝USING_EXTERNAL_CLOCK、スレーブ側）。初期のシリアルイベント（ログ先頭 40 件）：f=419 で P1 out=`00` in=`FF`、P2 out=`01` in=`01`。その後 P2 の内部送信 `01` が毎フレーム続く（相手の準備待ちのポーリング再送と一致）。**`$FD` プリアンブルはこの段階では 0 件**（`$FD` は `Gen2ToGen2LinkComms` の `Serial_ExchangeBytes` で使うもので、受付嬢の待機段階では出ない）。
4. セーブ確認：P1 は「Link, you must save your game.」Yes/No で待機（`trade_p1_waiting.png`。P2 も同画面）。A を定期送信することで両側が Yes→`TryQuickSave`→`CheckLinkTimeout_Receptionist`→`CheckBothSelectedSameRoom` と進んだ。**`wLinkMode` が両側とも 2 になった**（`linked=1`、ls_frames=3200 付近）。`wLinkMode=2` は `LINK_TRADECENTER` 相当（`CheckBothSelectedSameRoom` で `wChosenCableClubRoom+1` を `wLinkMode` に書く。`LINK_TRADECENTER` の定数値そのものは未照合だが、部屋一致後の設定であることはコードで確認済み）。
5. ワープ：両側とも map 20/1→**20/2（TradeCenter）**、座標 (4,7) に入った。`trade_p1_room.png`／`trade_p2_room.png`（入室直後は描画あり。後の `LinkCommunications` 中は白紙になる）。
6. コンソール操作（`maps/TradeCenter.asm` の読解が必要だった）：コンソールの bg_event は (4,4) が BGEVENT_RIGHT、(5,4) が BGEVENT_LEFT。つまり正面（4,5）から A を押しても発火しない。**横の空きマスに立ってコンソール向きに顔を向ける必要がある。**P1（内部クロック側）は (3,4) で右向き、P2（外部クロック側）は (6,4) で左向き。座標ポーリング付きで歩かせた結果、P1 (3,4)・P2 (6,4) に到達（`trade_p1_console.png`／`trade_p2_console.png`）。A で `special TradeCenter`→`LinkCommunications` が走り始めた（`trade_p1_console_talk.png`／`trade_p2_console_talk.png` は白紙＝ClearScreen 直後）。
7. `Gen2ToGen2LinkComms`（`Serial_ExchangeBytes`）：P1→P2 バイト数が 910→**2021** に増加（コンソール後に +1111 バイト）。**`$FD` を P1 が 21 回送信**（RN プリアンブル 7B＋再送を含むとみられる。`SERIAL_RN_PREAMBLE_LENGTH`=7、`SERIAL_RNS_LENGTH`=10）。**`$83` 高速転送：P1 164 回、P2 61 回**（3 スライス以内＝192T 以内に完了した転送を高速と数えたもの。`$83` 書き込みそのもののカウントではないため、参考値）。P2→P1 のカウントは 1007 のまま増えないが、これはスレーブ側の転送完了が自コアの `linkDone` として数えられないためで、データ自体は届いている（下記）。
8. **パーティデータの交換を確認**（`wOTPartyData $D26B`、先頭 16B）：
   - P1 側：`8C 94 92 80 50 50 50 50 50 50 50 78 56 50 50 50` ＝ 名前「MUSA」（EN 文字コード `8C 94 92 80`）＋ OT ID `78 56`（`0x5678`、P2 の ID）。P2 のパーティ情報が P1 に届いた。
   - P2 側：`91 88 8A 8E 50 50 50 50 50 50 50 34 12 50 50 50` ＝ 名前「RIKO」（`91 88 8A 8E`）＋ OT ID `34 12`（`0x1234`、P1 の ID）。P1 のパーティ情報が P2 に届いた。
   - 交換するパーティ（RN 17B＋パーティ 453B＋パッチリスト 200B＋メール）の一部として受信できたことは確認できた。ただし自分のパーティ自体はまだ変わっていない（P1：チコリータ／ピカチュウ、P2：ヒノアラシ／ワニノコのまま）。これは正常で、モンスターの入れ替えはこの後の交換メニュー操作で行う。
9. **未完了：交換メニューでのモンスター入れ替え。** 観察を 7200 フレーム（ls_frames 14980）まで延ばしても、バイト数は 2021/1007 のまま増えず、両側は `LinkCommunications` の白紙画面（`trade_p1_room.png` は 412B の白紙）のまま止まった。最終 PC：P1=`0946`、P2=`675E`（バンク不明のため `.map` では特定できず）。P2 は `Serial_ExchangeBytes` 内とみられるが、P1 はそこを抜けているように見える。パッチリスト／メール交換の途中で止まっているか、P1 側が次の入力待ちに入っているかは切り分けられていない。**交換（モンスターの入れ替え）は未完了。** 次の手：交換中の `wScriptVar`／`wLinkByteTimeout`／`hSerialReceive` のサンプリング、P1 の PC `0946` のバンク特定、P2 の `Serial_ExchangeBytes` での待機理由の切り分け。
10. セーブ：`TryQuickSave` で作られた `crystal_p1_traded.sav`／`crystal_p2_traded.sav`（各 32816B）はワープ前の状態（map 20/1 (5,3)、パーティ交換前、ev byte3=`0xC4`）で、交換後のセーブではない。交換が完了していないため、交換後セーブは存在しない。

### 11.7 対戦テスト — 未実施

- 対戦（コロシアム）の受付嬢・コマンド同期・待機文言の確認は行っていない。交換のモンスター入れ替えが先。対戦用のスクリーンショットもない。

### 11.8 スクリーンショット一覧（今回追加・更新、すべて `~/workspace/.poke-trade/shots/`）

- 交換用（通信待機中のタイミングを含む）：
  - `en_p1_prewarp.png`（412B、白紙＝0x383838 の 1 色画面。ブロッカー 2 の証拠）
  - `en_p1_postwarp.png`（3295B、ワープ再入場後。描画復帰、fb distinct=15）
  - `en_p1_postwarp_moved.png`（3261B）
  - `trade_p1_postwarp.png`／`trade_p2_postwarp.png`（各 3295B。同一内容。2 インスタンスのフレームバッファは別ファイルで、競合・上書きなし。md5 は別々に確認できるが、内容が同一なのは両側が同じ状態だからで、上書きではない）
  - `trade_p1_talk.png`／`trade_p2_talk.png`（各 3355B。「Welcome to CABLE TRADE CENTER.」）
  - `trade_p1_waiting.png`（3134B）／`trade_p2_waiting.png`（3143B。「Link, you must save your game.」Yes/No。通信待機中のタイミング）
  - `trade_p1_console.png`（2388B）／`trade_p2_console.png`（2501B。コンソール横の立ち位置。P1 は Chris が右、P2 は Chris が左と、表示が左右で違う＝別インスタンスである証拠）
  - `trade_p1_console_talk.png`／`trade_p2_console_talk.png`（各 412B、白紙。`LinkCommunications` の ClearScreen 直後）
  - `trade_p1_room.png`／`trade_p2_room.png`（各 412B、白紙。`LinkCommunications` の「Please wait」画面。入室直後の描画ありの版は上書きされたため残っていない）
- 対戦用：なし（未実施）。
- 日本語版：
  - `jp_party_startmenu.png`（2691B、描画あり）、`jp_party_menu.png`（412B、白紙。メニュー画面の目視未確認）
  - `jp_overworld.png`（1854B）、`jp_moved.png`（1881B。自宅 1F、移動あり）
- 注意：`trade_p1_room.png` など 412B の白紙 PNG は「撮れていない」のではなく、`LinkCommunications` が画面を消した状態そのものを写している。白紙であること自体が状態の証拠になるが、入室直後の描画ありの版は上書きで失われた。次回はファイル名を分けること。

### 11.9 失敗した exec・ビルドエラー（最終結果に使われていないもの）

- `probe_poke.c` のビルドエラー（2 件）：(a) ヘルパー関数を `main()` 内に定義した「invalid storage class」（§11.5 修正 1）。(b) `t_run_slice`／`t_link_receive` の型不一致（§11.5 修正 2）。いずれもビルド時のエラーで、修正後に再ビルドした。古いバイナリ（2026-12-10 00:09 版）では phase 8／9 は「unknown phase」になっていたはずで、**前回セッションの phase 8／9 は未実行だった**（実行結果は今回が初めて）。
- phase 9 の初回実行（フラグ誤り）：受付嬢が閉じ、1800 フレーム待っても `linked=0`、バイト数 0。原因はセーブのイベントフラグ誤り（§11.2）で、コアやリンクの問題ではない。この実行結果は使っていない（ゲート閉鎖の証拠としてのみ記録）。
- phase 9 の 2 回目実行（A 送信不足）：P1 だけ接続（hSer=`02`）し、P2 がタイムアウトして overworld に戻った。原因はスクリプトが A を送らなかったこと（§11.5）。この実行結果は使っていない（非対称性の証拠としてのみ記録）。
- phase 9 の 3 回目実行（観察ループがワープで break）：map 20/2 へのワープ直後に break し、`LinkCommunications` が走る前に終わった。結果は「ワープ成功」までしか使っていない。
- phase 9 の 4 回目実行（コンソール正面から A）：(4,5) から A を押したが発火せず、3600 フレーム変化なし。原因は bg_event の向き条件（§11.6 手順 6）。この実行結果は使っていない（向き条件の証拠としてのみ記録）。
- `grep` の失敗：`grep -n "40AD" pokecrystal.map` などで PC の特定を試みたが、`.map` はバンクごとに同じアドレスが並ぶため PC だけでは特定できない。結果には使っていない。
- JP `wEventFlags` のセーブファイル内アンカー計算（§11.2）は、名前パターンのファイルオフセットからの推定で、WRAM ダンプ（phase 82）とは別経路の支持証拠である。単独では確定証拠にしないこと。

### 11.10 未解決事項（次回）

1. 交換メニューでのモンスター入れ替えの完了（最優先）。`LinkCommunications` がパーティ交換後に止まる理由の切り分け（P1 pc `0946` の特定、P2 の待機理由、パッチリスト／メール交換の進捗確認）。
2. 対戦（コロシアム）テスト：受付嬢、コマンド同期、待機文言、対戦用スクリーンショット。
3. 日本語版での交換テスト：JP 受付嬢ゲート（`$DA68` bit 7 候補）の機能的確認、JP パーティメニューの目視確認（白紙 PNG の再取得）。
4. ルート A（階段ワープ）の往復確認（任意。ルート B で十分な場合は不要）。
5. ロックステップの caps（1450/1766）が多い点の整理：大半は相手がループ外にいる間の待ちだが、交換中のデッドロックとの区別がつきにくい。交換中の待機では caps を切り分けて記録すること。
6. スクリーンショットの上書き防止：状態ごとにファイル名を分けること（`trade_p1_room.png` の描画あり版を失った）。
7. AI への照合依頼データ（§11.2・§11.6 手順 2）：JP `wEventFlags` 周辺バイト列 `$DA65`=`00 00 00 00 20 00 40 00`（byte+3=`$DA68`=`00`）、英語版ゲートの正しい値（index 31、byte 3、bit 7、`0x80`、WRAM `$DA75`）、受付嬢の挙動差分（フラグ未設定＝「TRADE MACHINE is being adjusted.」で閉じる／設定済み＝「Welcome to CABLE TRADE CENTER.」→Yes/No→「Please wait.」→`WaitForLinkedFriend`）。

### 11.11 まとめ（正直に）

- ブロッカー 1・2 は解消した。ワープ再入場（ルート B）でオブジェクト生成と描画復帰を確認し、移動も確認した。
- 日本語版の主要アドレス（ワープ・マップ・パーティ・スプライト・イベントフラグ領域）はダンプとライブ実行で確認した。ただし JP の受付嬢ゲートは機能的には未確認。
- 交換はリンク確立・受付嬢通過・同室確認・ワープ・コンソール起動・RN プリアンブル（`$FD`）・パーティデータ交換（両方向、名前＋OT ID で確認）・`$83` 高速転送まで到達した。**モンスターの入れ替えそのものは未完了。** 対戦も未実施。
- 過去の誤りを 2 つ正した：(a) wBackup* の相対オフセット −40/−41/−42 は 1 バイトずれで、正しくは −41/−42/−43（`$DCAE/$DCAD/$DCAC`）。(b) イベントフラグは index 31・bit 7・`0x80` で、旧セーブの index 30・bit 6・`0x40`（byte3=`0x62`）は `const_skip` の数え漏れによる誤りだった。旧セーブで受付嬢が閉じたのはこの誤りが原因で、コアやリンクの問題ではない。
- 公開リポジトリは変更していない。メモリ書き換えはハーネスのみ。通信中は早送りなし（64T スライス、通常速度）。

## §12 交換完了（2026-12-10、フェーズ 14〜21）

### 結論
- **モンスターの入れ替えが完了した。** P1 はチコリータを出しヒノアラシを受け取り、P2 はヒノアラシを出しチコリータを受け取った。個体（OT・EXP・技・レベル・HP）がそのまま入れ替わった。
- 交換前：P1 [チコリータ Lv5, ピカチュウ Lv10]、P2 [ヒノアラシ Lv7, ワニノコ Lv12]。
- 交換後：P1 [ピカチュウ Lv10, ヒノアラシ Lv7]、P2 [ワニノコ Lv12, チコリータ Lv5]。
- 受け取った個体の照合（交換後セーブのパーティ構造体を直接読んだ結果）：
  - P1 のヒノアラシ：OT 0x5678・EXP 236・技 0x0A/0x2B・Lv7・HP 24/24。P2 の元のヒノアラシと一致。
  - P2 のチコリータ：OT 0x1234・EXP 135・技 0x21/0x2D・Lv5・HP 20/20。P1 の元のチコリータと一致。
  - ピカチュウ（OT 0x1234・EXP 1000・Lv10・HP 28/28）とワニノコ（OT 0x5678・EXP 973・Lv12・HP 32/32）はそれぞれ手元に残り、OT・EXP・技も元のまま。
- 交換後セーブ：`crystal_p1_posttrade.sav` / `crystal_p2_posttrade.sav`（32,816 バイト）。セーブ内のパーティ種族列は P1 [25, 155]、P2 [158, 152]。バックアップ側には交換前 [152, 25] / [155, 158] が残る（ゲームの 2 スロットセーブの仕様）。
- 通信待機スクリーンショット（`~/workspace/.poke-trade/shots/`）：
  - `t16_p1_waiting.png`：P1 に「WAITING..!」表示（ニブル同期で P2 を待つところ）。P2 は同時刻にサブメニュー（`t16_p2_waiting.png`）。
  - `t18_p1_confirm.png` / `t18_p2_confirm.png`：「Trade CHIKORITA for CYNDAQUIL?」/「Trade CYNDAQUIL for CHIKORITA?」の確認プロンプト（TRADE/CANCEL、カーソルは TRADE）。
  - `t19_p1_trading.png` / `t19_p2_trading.png`：交換アニメーション（2 台のゲームボーイをケーブルがつなぎ、モンスターボールが移動中）。
  - `t19_p1_after_trade.png` / `t19_p2_after_trade.png`：交換完了後（リストに戻っている）。

### 経過（フェーズ 14〜21）
- フェーズ 14：ビッグエンディアン修正後、停止は消え、メニュー描画を確認（fbDistinct 7/9、cursorY=1）。ただし盲目的な A 連打で両側のメニュー状態がずれた（P1 はステータス画面、P2 はリスト）。
- フェーズ 15：A（5 フレーム保持）ではサブメニュー（filter 0x13）に届かず。2D メニューのポーリング周期に対して保持が短いか、押した瞬間にメニューループに入っていなかったか。
- フェーズ 16：PC サンプリングでずれを特定。P1 はサブメニュー（13:0460、filter 0x13）、P2 はリスト（5B:09xx/0Axx、filter 0xC1）。30 フレーム保持の A は P2 でサブメニューに届いたが、P1 ではステータス画面を開いてリストに戻った。両側を同じ前提で押す駆動は破綻すると判明。→ 片側ずつ状態確認しながら進める方式に変更。
- フェーズ 17：リプレイの観察ループに「メニュー出現で盲目 A を止める」を入れたが、判定に fbDistinct>5 を使ったため 2F の部屋（14 色）で誤検出し、観察が 30 フレームで打ち切られた。部屋にいるのにメニュー操作を試み、両者は階段ワープで 20/2 へ移動してしまった。**fbDistinct だけではメニュー検出にならない。** → 判定を「マップ 20/2 かつ filter 0xC1」に修正。
- フェーズ 18：片側駆動で STEP1（A→サブメニュー filter 0x13）、STEP2（RIGHT→TRADE filter 0x23）、STEP3（A→.try_trade、ニブル同期）を両側で完了。curTrade=0、linkAction=0、otherMode=00、curOTTrade=0。同期後、画面は「Trade CHIKORITA for CYNDAQUIL?」の確認プロンプト（TRADE/CANCEL）に進んだ。ここで A を押さずに観察したため交換は進まなかったが、確認プロンプトの存在とその filter（PAD_A|PAD_B = 0x03）を特定した。
- フェーズ 19：STEP4 の A を確認プロンプト出現前に押したため、両側とも取りこぼした（.try_trade 後の DelayFrames(100)＋検証の間は入力をポーリングしない）。結果、両側とも確認プロンプトで待機したまま 7200 フレームが過ぎた。
- フェーズ 20：STEP3b 後に filter==0x03 を両側で待ってから A を押した。STEP4a で P1 の linkAction=2、STEP4b で P2 の linkAction=2。直後に交換開始を検出（mon0 が 25/158 に変化＝出したモンスターが外れた）。ただし完了直後の読み取りはパーティ数 1 で、アニメーション途中の状態だった。
- フェーズ 21：交換完了まで観察を延長。交換アニメーションは約 3630 フレーム（約 60 秒）かかった。完了条件は「パーティ数 2 かつ受け取った種族がスロット 1 にあること」（P1 [25,155]、P2 [158,152]）。受け取ったモンスターはスロット 0 ではなく末尾（スロット 1）に追加される。フェーズ 20 の完了直後の読み取り（count=1）はアニメーション途中の状態で、交換の失敗ではない。なおフェーズ 20 の `crystal_*_posttrade.sav` はアニメーション途中のダンプだったため、フェーズ 21 の完了後ダンプで上書きした（元は `crystal_*_t19.sav` として残っている）。

### 別の AI の分析の検証（pokecrystal ソースで確認）
- パッチリストの終端は $FF（`SERIAL_PATCH_LIST_PART_TERMINATOR`）で、$FE ではない。$FE は `SERIAL_NO_DATA_BYTE`。`FixDataForLinkTransfer` はパーティデータ中の $FE だけを $FF に置換し、その位置をパッチリストに記録する。$FD はパーティデータ中では置換対象ではない。確認すべきは「パッチリストに $FF の終端が 2 つ（2 パート分）正しくあるか」。フェーズ 10 のダンプで両側とも `wOTPatchLists` の $FF=2、`wPlayerPatchLists` の $FF=2 を確認済み。
- $20 は終端ではなくプリアンブル（開始の目印）。`Link_PrepPartyData_Gen2` はメール内容と関係なく 5 バイトの $20 を `wLinkSendMailPreamble` に必ず書く。受信側 `.find_mail_preamble` は `wLinkReceivedMail` から $20 を探す上限なし・タイムアウトなしのループ。フェーズ 10 では受信メールバッファに $20 が 0 個だったが、これは「メール未初期化が原因」とは断定できない。送る側は必ず $20 を書くので、受信バッファに $20 がなければメール転送そのものの失敗（タイムアウトで $FE 埋め、転送の途中切断など）の可能性が高い。PC だけで原因を 100% とは書かない。切り分けは (a) PC の位置（`pokecrystal.sym` 照合）、(b) 受信バッファに $20 があるか、(c) 転送バイト数がメールブロックの固定長（390 バイト）に達しているか、の 3 点。
- メールのパッチセットの終端 $FF は 1 つ（`.mail_metadata_patch_loop` は $FF 1 つで終わる）。2 つの $FF はパーティのパッチリストのもの。メール転送の完了はバイト数（`wLinkSendMailEnd - wLinkSendMail` の固定長 390）で判断する。
- フェーズ 10 の停止の最終的な原因は、メールではなく **ComputeHPBarPixels からの Divide のゼロ除算**だった（§11 参照）。P1 の最終 PC 0946 は `UpdateJoypad`（バンク 0、VBlank からの割り込み）で、メインループの状態を示さない。P2 の最終 PC 675E は `_Divide.loop`（バンク 01）。両者とも、PC だけを見て「P1 はシリアルを抜けた」と読んだ当初の解釈は誤りだった。
- 構築したセーブのパーティデータ中の $FE は 0 個。`sPartyMail` は全ゼロ。送る側はメール内容と関係なく $20 を付けるため、メール内容のゼロだけでは停止しない。
- `wLinkMode` / `wLinkData` / シリアルログ：フェーズ 21 完了時の `wLinkMode`=2（両側）、SB=00、SC は P1 7F / P2 FE。リンクバイトは P1→P2 3405、P2→P1 1007。FD（$FD プリアンブル、P1）42、fast（$83）P1 229 / P2 61。waits=1766、caps=1450（ロックステップの上限、フェーズ 10 から変化なし）。collisions=109。P2→P1 のカウンタは 1007 のまま増えないが、OT パーティデータ（名前＋OT ID）は両方向で交換済みで、ValidateOTTrademon も通っているため、カウンタの数え方の非対称とみる。タイムアウト／エラー文言（「つうしん エラー！」）は出ていない。
- 観察フレームとロックステップ caps：フェーズ 21 は交換完了まで 7200 フレーム観察し、caps（1450）はフェーズ 10 から変化なし。caps はロックステップの上限回数で、通信の停止とは別物。

### 通信の数値（フェーズ 21、完了時）
- リンクバイト：P1→P2 3405、P2→P1 1007。FD（P1）42、fast（$83）P1 229 / P2 61。waits=1766、caps=1450。collisions=109。
- 交換中のバイト増加：ニブル同期で P1→P2 が 2021→2146（+125）。交換完了までに P1→P2 が 2271→3405（+1134）。
- 交換完了までの時間：STEP4b（確認で A）から約 3630 フレーム（約 60 秒）。アニメーションが長い。

### 対戦・日本語版（未実施）
- 対戦（コロシアム）は未実施。交換完了が最優先だったため。
- 日本語版の交換テストと JP 受付嬢ゲートの機能的確認（候補 `$DA68` bit 7 `0x80`）、`jp_party_menu.png` の再取得も未実施。
- 公開リポジトリは変更していない。メモリ書き換えはハーネスのみ。通信中は早送りなし（64T スライス、通常速度）。時計コード HOLD を守った。

## §13 対戦（コロシアム）と日本語版（2026-12-10、フェーズ 22〜40）

### 対戦（コロシアム）— 完了
- **対戦が成立し、1 ターン分のダメージまで確認した。** P1 のチコリータ（Lv5）と P2 のヒノアラシ（Lv7）が先発で出て、コマンド選択→技選択→両方にダメージが入った。
- 経過：
  - フェーズ 22：2F の部屋からバトル受付嬢（9,2）への直行は (7,3) の看板タイルが固体で止まった（(6,3) で停止）。リンク不成立。→ (5,4)→(9,4)→(9,3) と迂回する経路に修正。
  - フェーズ 22（再実行）：受付嬢に到達し、リンク成立（`wLinkMode`=3、LINK_COLOSSEUM）。コロシアム（20/3）にワープしたが、コンソール前の (3,4)/(6,4) には相手スプライト（CHRIS）がいて歩いて入れなかった。プレイヤーは (3,5)/(6,5) で止まった。
  - コロシアムのコールバック（`ColosseumSetWhichChrisCallback`）はリンクのマスター／スレーブ（内部クロック／外部クロック）で片方の CHRIS を隠す。今回の対戦では P1 が外部クロック（hSer=01）、P2 が内部クロック（hSer=02）になったため、隠れる側が交換時と逆になった。マスター／スレーブはインスタンス固定ではなく、リンク確立時のタイミングで決まる。
  - フェーズ 23：`wXCoord`/`wYCoord` だけのテレポートではスプライトが動かなかった（座標は (3,4) になるが画面は変わらない）。コンソール A は不発。
  - フェーズ 24：プレイヤー構造体（`wPlayerStruct` $D4D6）の MAP_X/MAP_Y（＝マップ座標＋4）、LAST_MAP_X/Y、FACING/DIRECTION も一緒に書くテレポートで、(3,4)/(6,4) に立ち、コンソール A が通った。パーティ交換のバイトが P2→P1 で 1040→1761（+721）に増えた。`StartBattle` に入った。
  - フェーズ 25：コマンドメニュー（filter 0x01、cursorY=1、FIGHT）に到達。A で技メニュー（filter 0xC3、TACKLE/GROWL）に進んだ。
  - フェーズ 26：技の PP が 0 で「There's no PP left for this move!」が出てターンが進まなかった。原因はセーブ構築のオフセット誤り：`MON_PP` は +23（`MON_DVS` が +21）なのに、ビルダーは PP を +21 に書いていた。PP 35/40 が DVs に入り、PP は 0 になっていた。HP のエンディアン誤り（フェーズ 10/11）と同じ種類のビルダー誤り。ビルダーを修正し（DVs を +21、PP を +23、しあわせ度を +27 に）、セーブを再構築した（旧セーブは `crystal_*_pre_pp_fix.sav` に保存。チェックサムは 22A9/2541 のまま）。
  - フェーズ 27：修正後のセーブで再実行。技選択（TACKLE）→ P1 だけ先に選ぶと「Waiting...!」表示（対戦の通信待機）→ P2 も選ぶとターン実行。**チコリータ HP 20→16、ヒノアラシ HP 24→21**（+420 フレーム）。次のターンのコマンドメニュー（FIGHT/PKMN/PACK/RUN）に戻った。
- 通信待機スクリーンショット（`~/workspace/.poke-trade/shots/`）：
  - `b6_p1_waiting.png`：P1 に「Waiting...!」表示（P1 が技を選んで P2 を待つところ）。
  - `b6_p1_after_turn.png`：ターン後、チコリータ HP 16/20、コマンドメニューに戻っている。
  - `b4_p1_battle_menu.png`：対戦画面（チコリータ vs ヒノアラシ、コマンドメニュー）。
- 通信の数値（フェーズ 27、ターン完了時）：リンクバイト P1→P2 785、P2→P1 1784。FD（P2）21、fast（$83）P1 101 / P2 95。waits=1624、caps=1219。`wLinkMode`=3（両側）。

### 日本語版 — 受付嬢ゲートの機能的確認：完了。交換テスト本体：未実施
- **JP 受付嬢ゲートは機能的に確認できた。候補 `$DA68` bit 7 `0x80` が正しい。**
  - フェーズ 28：JP ROM（BXTJ）＋リコのセーブのコピーで Continue し、WRAM ダンプを取った。マップは 24/6（PLAYERS_HOUSE_1F、ゲーム開始時の自宅）。プレイヤー ID 74CC、名前あり。パーティは 0（後述）。ゲートバイト `$DA68`=0x00（bit7=0）。
  - フェーズ 29：JP ワープ再入場を試みたが、画面が 2F にならなかった。`wMapStatus` の JP アドレスの推定（EN $D432 −$0D ＝ $D425）が誤りで、読んだ値は 4 だった。
  - フェーズ 30：JP WRAM $D400-$D4FF をダンプし、`$D423`=02（MAPSTATUS_HANDLE＝2）を見つけた。JP の `wMapStatus` は `$D423`（EN $D432 −$0F）。
  - フェーズ 40（フェーズ 31 と番号が重なったため 40 に変更）：`$D423` を `wMapStatus` としてワープ再入場し、20/1 (5,3) に到達（mapStatus=2）。**JP のワープ再入場が成立した。** JP アドレス：ワープ／マップ $DC7A-$DC7E、`wMapStatus` $D423、`hMapEntryMethod` $FF9F（HRAM、EN と同じ）、`wDefaultSpawnpoint` $D001（EN と同じで通った）。
  - ゲートの機能的確認：受付嬢に話しかけた。
    - bit7=0 のとき：受付嬢は「もうしわけ ございま…」（部屋が閉まっている趣旨）と返す（`jp_gate_closed_b.png`）。
    - `$DA68` に 0x80 を立てて（bit7=1）話しかけ直すと：受付嬢は「ポケモン つうしん クラ…」「こちらでは ともだちと ポケモンの こうかんが たのしめます」と返し、部屋が開く（`jp_gate_open_b.png` / `jp_gate_open_b2.png`）。
  - したがって **JP の `EVENT_GAVE_MYSTERY_EGG_TO_ELM` は index 31・byte 3・bit 7・`$DA68`・`0x80`** で、EN と同じ index。JP の `wEventFlags` ベースは `$DA65`（EN $DA72 −$0D）。
- JP パーティメニューの再取得：`jp_party_menu.png` を再取得した。前回は白紙（412B）だったが、今回はメニュー枠と「やめる」が描かれている（1703B）。ただしパーティ一覧は空（リコのセーブのパーティが 0 のため）。
- JP ダンプデータ（AI 照合用）：
  - `wEventFlags` 周辺（`$DA60-$DA80`）：`00 00 00 00 00 00 00 00 00 20 00 40 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00`。`$DA65-$DA70` は `00 00 00 00 20 00 40 00 00 00 00`。`$DA65-$DA84` の先頭 32B は `00 00 00 00 20 00 40 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 08`。
  - ゲートバイト `$DA68`=0x00（bit7=0）。`$DA69`=0x20、`$DA6B`=0x40 が立っている。
  - ワープ／マップ `$DC72-$DC7E`：`00 00 00 00 00 00 00 00 03 18 06 04 09`。マップ group=24、number=6、x=9、y=4、warp=3（PLAYERS_HOUSE_1F）。
  - パーティ `$DC9D`=0、種族 `$DC9E` は `255 0 0 0 0 0`。モンスター 0・1 は種族 0・Lv 0・HP 0/0。
  - プレイヤー ID `$D48C`=74CC、名前 `$D48E` は `D8 89 50 50 50 50`。`playerSprite $D4C9`=0x60、`object1Sprite $D4F1`=0x0C。
  - JP WRAM `$D400-$D4FF`（フェーズ 30、オーバーワールド静止時）：`$D423`=02、`$D425`=04、`$D443`=05、`$D456`=14、`$D458`=11、`$D459`=15、`$D463`=01、`$D465`=01、`$D48C` 以降に ID・名前あり。
  - 受付嬢の挙動：bit7=0 で「もうしわけ ございま…」（閉）、bit7=1 で交換の案内（開）。2F の画面（`jp_2f.png`）はポケセン 2F が描画されている。
- JP 交換テスト本体は未実施。理由：リコの JP セーブ 3 本（`PM_CRYSTAL.sav` / `__2` / `__3`）を全ファイル走査してもパーティ構造体が見つからず、**セーブ自体にパーティが入っていない**（ゲーム開始時の自宅にいるセーブで、まだポケモンを受け取っていない状態とみられる）。JP 交換には、パーティ 2 匹入りの JP セーブを別途構築する（JP セーブのファイルレイアウトの対応付けが必要）か、WRAM にパーティを直接入れる方法が必要。JP のリンク／メニュー用アドレス（`wLinkMode`、`wMenuJoypadFilter` など）も未特定。JP のワープ再入場とゲート確認はできたので、次は JP セーブ構築と JP リンクアドレスの特定が残る。
- 公開リポジトリは変更していない。メモリ書き換えはハーネスのみ。通信中は早送りなし（64T スライス、通常速度）。時計コード HOLD を守った。JP セーブはコピー（`~/workspace/.poke-trade/jp_crystal.sav`）で作業し、原本（`~/workspace/user/files/PM_CRYSTAL.sav`）は変更していない（md5 一致を確認済み）。

## §14 日本語版クリスタルセーブ 2 本の解析（2026-12-10）— 交換テストには使えない（パーティ空）。パーティ注入のレイアウトは判明

### 対象と方法
- リコから 2026-12-10 11:51 JST に届いた日本語版クリスタルセーブ 2 本（§13 の旧セーブ `PM_CRYSTAL.sav` とは別物。どちらもゲーム開始直後、ポケギア入手＋曜日設定まで）。
  - 女の子「リコ」のセーブ、男の子「むさし」のセーブ。各 65,584 バイト（65,536 SRAM＋48 バイトトレーラー）。
- 作業は `~/workspace/.poke-trade/` 内のコピーでのみ行い、原本は変更していない（コピー前後で原本のハッシュが一致することを確認済み。ハッシュ値は作業ログのみ）。
- 日本語版セーブ構造の導出：英語版ビルダー `build_en_save.py` のオフセットと、日本語版 WRAM アドレス（§11・§13）を照合し、セーブ内のバイト列と突き合わせて検証した。日本語版は名前が 6 バイト（英語版は 11 バイト）で、名前フィールド 5 つ分で 25 バイト短い。ファイルオフセットは線形モデル `file = 8201 + (JP WRAM − $D48C)` で導出でき、名前・時計・イベントフラグ・マップ・パーティ・チェックサムの各位置でバイト照合により確認済み。
- 時計コード HOLD を守った。コアの変更なし。通信中の早送りなし。

### チェックサム：両方とも有効
- 検証方法：ファイル 8201..11138（2,938 バイト）の 16 ビット和を計算し、ファイル 11533（LE 2 バイト）の格納値と比較。チェック値：ファイル 8200=`0x63`（99）、ファイル 11535=`0x7f`（127）。英語版と同じ位置・同じ値。
- 結果：**両セーブともチェックサム有効**。リコのセーブは計算値と格納値が一致（`0x9BC0`）、むさしのセーブも一致（`0x9A6D`）。セーブ自体は壊れていない、有効なゲーム開始直後のセーブ。
- バックアップセーブ（ファイル 29184、後述）も同じチェックサムで有効。

### 各セーブの抽出結果

| 項目 | リコのセーブ | むさしのセーブ |
|---|---|---|
| プレイヤー名（ファイル 8203、6B） | リコ（`D8 89 50 50 50 50`） | むさし（`D1 BB BC 50 50 50`） |
| トレーナー ID（ファイル 8201、LE 2B） | `0xB186` | `0x4541` |
| 母親の名前（ファイル 8209、6B） | おかあさん（`B5 B6 B1 BB DE 50`） | おかあさん（同じ） |
| パーティ数（ファイル 10266） | **0（空）** | **0（空）** |
| パーティ種族（ファイル 10267） | `0xFF`（終端子のみ） | `0xFF`（終端子のみ） |
| パーティの中身 | なし（モンスター 0 匹） | なし（モンスター 0 匹） |
| 現在地（ファイル 10231〜10235） | 自宅 1F（warp 3、group 24、map 6、y=4、x=9） | 自宅 1F（同じ） |
| 受付嬢ゲート（ファイル 9701＝WRAM `$DA68`） | `0x00`（bit 7＝0、**閉**） | `0x00`（bit 7＝0、**閉**） |
| イベントフラグ（ファイル 9698〜9705） | `00 00 00 00 20 00 40 00` | `00 00 00 00 20 00 40 00`（同じ） |
| 時計・曜日（wStartDay、ファイル 8235〜8238） | 木曜（day 4）11:43:30 | 木曜（day 4）11:46:33 |
| 現在時刻（wRTC、ファイル 8239〜8242） | 木曜（day 4）11:45:20 | 木曜（day 4）11:48:17 |
| DST（wDST、ファイル 8247、bit 7） | `0x21`（bit 7＝0、DST なし） | `0x1F`（bit 7＝0、DST なし） |
| プレイ時間（wGameTime、ファイル 8248〜8255） | 約 4 分（時 0・分 4） | 約 4 分（時 0・分 4） |
| 経過日数（wCurDay、ファイル 8256） | 0 日 | 0 日 |
| 図鑑（つかまえた／みつけた） | どちらも全て 0（未所持・未発見と一致） | どちらも全て 0 |

- **パーティが空なのは想定通り**（リコの訂正：2 本とも最初からで、モンスターはいない。時計と曜日までしか進んでいない）。不具合ではない。
- 時計・曜日は正しく設定されている。2026-12-10 は木曜で、wStartDay の day=4（木曜）と一致。wRTC は設定時刻の約 2 分後を示し、時計が進んでいる。DST は両方とも off。
- 現在地は自宅 1F で、§13 の WRAM ダンプ（フェーズ 82）と一致する。受付嬢ゲートは閉じたまま（ふしぎなタマゴをまだウツギ博士に渡していないので当然）。
- 両セーブの違いは、名前・トレーナー ID・時計設定時刻のみ。進行度・場所・ゲート・パーティは同一。

### バックアップセーブの発見（本体とバイト同一）
- ファイル 29184（バンク 3、オフセット 4608）に、本体セーブ（ファイル 8192）と**バイト同一（2,938 バイト中差分 0）のコピー**がある。チェックサムも有効で、本体と同じ値。両セーブとも同じ。
- これはゲームのバックアップセーブとみられる。英語版の配置はバンク 0・オフセット `0x1200` だが、このダンプではバンク 3・オフセット `0x1200`（ファイル 29184）にある。オフセット（`0x1200`＝4608）は英語版と一致するが、バンクが違う。日本語版の SRAM 配置が英語版と異なるか、ダンパーのバンク読み取り順によるものかは未特定。
- 一方、英語版ビルダーがバックアップとしていたバンク 2（ファイル 16384）は空（有効なバックアップなし。`0xFF` が 12 バイトあるだけ）。**英語版ビルダーの「バックアップはバンク 2（ファイル＋8192）」という前提は、このダンプでは成り立たない。** 実際のバックアップはファイル 29184。
- 含意：パーティ注入などでセーブを書き換える場合、**本体（ファイル 8192）とバックアップ（ファイル 29184）の両方を更新し、両方のチェックサムを再計算する必要がある**。片方だけ更新すると、ゲームがもう片方を読み込む可能性がある（本体のチェックサムが有効なら本体が優先されるはずだが、確実にするには両方更新する）。

### 結論：この 2 本だけでは交換テストはできない。パーティを入れる作業が残る
- **この 2 本だけでは交換テストはできない。** パーティが空で、交換に出すポケモンがいない。ゲートも閉じている。セーブ自体は有効なゲーム開始直後のセーブだが、交換の前提（パーティにポケモンがいること）を満たしていない。
- 2 本の違い（名前・トレーナー ID）は、交換の成否判定に使える。英語版の交換テスト（§12）と同じく、交換後に「相手のポケモンが自分のパーティに入り、OT（親の名前・ID）が相手のものになっているか」で判定できる。ただし、そのためにはまず両方のパーティにポケモンを入れる必要がある。

### 交換テストに使える状態にするには（2 つの道）
- **道 A：パーティ注入（セーブ編集）— 推す。** セーブファイルにパーティを直接書き込む。速く、制御しやすい。交換テストは通信（リンク）の検証が目的で、ゲームプレイ自体ではないので、注入で十分。必要な作業は下記の通り。
- **道 B：ゲームを進める。** セーブを読み込んでゲームをプレイし、ウツギ博士から最初のポケモン（チコリータ／ヒノアラシ／ワニノコ）をもらう。さらにふしぎなタマゴをもらって博士に渡し、ゲートを開け、コガネシティのポケセン 2F まで行く。確実だが時間がかかる（導入部だけでも 10〜15 分程度）。エミュレータでプレイするか、リコが実機でプレイして再ダンプするかになる。

### 道 A（パーティ注入）に必要な日本語版レイアウト — 今回の解析で判明したこと
- 日本語版パーティのファイルオフセット（検証済み。線形モデル `file = 8201 + (JP WRAM − $D48C)` で導出し、バイト照合で確認）：
  - パーティ数：ファイル 10266（1 バイト）
  - パーティ種族：ファイル 10267〜10273（7 バイト。6 匹分＋終端子 `0xFF`）
  - パーティモンスター：ファイル 10274〜10561（288 バイト。6 匹×48 バイト）
  - パーティモンスターの親の名前（OT 名）：ファイル 10562〜10597（36 バイト。6 匹×6 バイト）
  - パーティモンスターのニックネーム：ファイル 10598〜10633（36 バイト。6 匹×6 バイト）
  - チェックサム：ファイル 8201..11138 の 16 ビット和をファイル 11533（LE 2 バイト）に格納。
- **訂正：** 以前の要約で「OT 名ファイル 11074、ニックネーム 11110」とされていたが、**誤り**（算術ミス）。正しくは OT 名 10562、ニックネーム 10598。線形モデルで再計算し、パーティ構造（モンスター 288 バイト＝6×48、OT 名 36 バイト＝6×6）とも整合することを確認した。
- モンスター 1 匹の 48 バイト構造体は英語版と同じ：種族＋0、持ち物＋1、技＋2〜5、OT ID＋6〜7（LE 2 バイト）、経験値＋8〜10（BE 3 バイト）、努力値（ステータス経験値）＋11〜20（10 バイト）、個体値＋21〜22、PP＋23〜26、なつき度＋27、ポケルス＋28、捕獲データ＋29〜30、レベル＋31、状態異常＋32〜33、最大 HP・現在 HP・攻撃・防御・素早さ・特攻・特防＋34〜47（各 BE 2 バイト）。英語版ビルダー `build_en_save.py` の `mon()` と同じ。
- 日本語版の名前は 6 バイト（英語版は 11 バイト）。OT 名・ニックネームは 6 バイトで書く。日本語版文字コードは `pokecrystal/constants/charmap.asm` にある。OT 名はセーブ内のプレイヤー名バイト（リコ `D8 89 50 50 50 50`、むさし `D1 BB BC 50 50 50`）をそのままコピーできる。ニックネーム（ポケモン名）は charmap で符号化する必要がある。
- 注入時に一緒にやること：
  - 本体（ファイル 8192）とバックアップ（ファイル 29184）の**両方**に同じパーティを書き、両方のチェックサムを再計算する。
  - 受付嬢ゲートを開ける：ファイル 9701（WRAM `$DA68`）の bit 7 を立てる（`0x00`→`0x80`）。§13 で機能的に確認済み。
  - 現在地をコガネポケセン 2F にする：ファイル 10231〜10235（warp／group／number／y／x）を書き換える。英語版の交換テスト（§12）は group 20／map 1（y=3、x=5）を使った。日本語版もマップデータは共通のはずだが、JP での確認はまだ。§13 で JP のワープ再入場（20/1 に到達）は確認済み。
  - 図鑑「つかまえた」を立てる：ファイル 10656（JP の wPokedexCaught。種族 N→bit N−1）。交換自体には不要だが、ゲーム内の整合性のため。
  - 交換するポケモンは 2 本で別の個体にすること（§12 と同じ。リコの条件：交換するポケモンは別個体であること）。
- **訂正（英語版ビルダー）：** `build_en_save.py` の図鑑「つかまえた」のオフセット（ファイル 11047）は誤り。正しくは英語版でファイル 10791（WRAM `$DE99`）。256 バイトずれている。EN 交換テストのセーブは図鑑ビットを誤った位置に書いていたが、交換自体には影響しない（図鑑は通信に使われない）。今後の JP／EN ビルダーでは正しい位置を使うこと。JP の図鑑「つかまえた」はファイル 10656、「みつけた」はファイル 10688（どちらも 32 バイト）。

### 未特定のこと
- イベントフラグの byte 4＝`0x20`・byte 6＝`0x40`（WRAM `$DA69`・`$DA6B`）の対応する日本語版イベント名。英語版の一覧に当てはめると 37 番・54 番になるが、日本語版のイベント番号付けが英語版と異なる可能性があり、英語版の 37 番・54 番は中盤〜終盤のイベントなので、新規ゲームで立っているはずがなく、当てはめは誤りの可能性が高い。ゲート（byte 3 bit 7）には影響しない。
- プレイ時間の秒・フレーム・cap バイトの正確な対応。ファイル 8248（wGameTimeCap）の値 `0x10`（リコ）／`0x38`（むさし）とファイル 8253（wGameTimeFrames）の値 `0xFF` は、英語版の構造体（cap は 0、フレームは 0〜59）の想定と合わない。ただし「開始直後・プレイ約 4 分・0 日経過」という結論には影響しない。ファイル 8248 の値の差（0x38−0x10＝40）は、2 本のプレイ時間の差（約 40 秒）と一致するので、秒カウンタの可能性もあるが未確認。
- wDST（ファイル 8247）の下位ビット（`0x21`／`0x1F`）の意味。bit 7＝0 で DST なしは確定（`DST_F`＝bit 7、`pokecrystal/constants/ram_constants.asm`）。下位ビットは未特定。
- セーブ末尾トレーラー（48 バイト）の先頭 u32（リコ 55、むさし 50）の意味は未特定。オフセット 40 の 4 バイト LE 値は Unix 時刻で、ダンプ時刻（2026-12-10 11:45:29 JST／11:49:07 JST）と一致することは復号できた。
- バンク 2・バンク 3 にある `0xFF` の規則的なパターン（約 1354 バイト間隔）の意味は未特定。ボックスの空きマーカーの可能性もあるが、ボックス構造（英語版 1104 バイト、日本語版 906 バイト）の間隔とは合わない。
- バンク 0（メール・ふしぎなプレゼント領域）の 5 バイトだけの非ゼロ（ファイル 2897・2899＝`0xFF`、3216＝`0x01`、3217〜3218 は 2 本で値が違う）の意味は未特定。交換テストには影響しない。
- バックアップセーブがバンク 3 にある理由（英語版はバンク 0）。日本語版の SRAM 配置の違いか、ダンパーのバンク読み取り順によるものかは未特定。
- wRTC と wDST の間の 4 バイトゼロ領域（ファイル 8243〜8246、`ds 4`）の用途は未特定（英語版 `wram.asm` でも無名の 4 バイト）。
- 公開リポジトリは変更していない。メモリ書き換えはハーネスのみ。通信中は早送りなし。時計コード HOLD を守った。

## §15 JP クリスタルセーブ 2 本へのパーティ注入（2026-12-10）— 注入は完了、ただし 2F での移動にブロッカーあり

### 概要
- §14 の 2 本（ゲーム開始直後、パーティ空、ゲート閉、自宅 1F）に、EN 交換テスト（§12）と同じ設計のパーティを日本版の形式で注入した。JP ROM・JP セーブ・JP 文字コードのみ使用。EN の ROM・セーブ・データは混ぜていない（リコの注意 2026-12-10 12:20 JST：JP 版同士でしか交換できない）。
- 注入そのものは完了し、リコの検証 5 段はすべて実施した。ステップ 5 の主目的（セーブを読み込み、WRAM のパーティが読めること）は PASS。
- **ただし、交換テストの前にブロッカーが 1 件ある。** コガネポケセン 2F でプレイヤーの移動（方向キー）が正しく動かない。下だけ正しく進み、上・左・右は下方向に進んだり動かなかったりする。スポーン (5,6) から交換の受付嬢 (5,2) まで歩いて行けないため、現状のままでは交換テスト（受付嬢に話しかける）ができない。詳細は後述。

### 注入した内容（最終版）
- 作業は `~/workspace/.poke-trade/` 内のコピーでのみ行った。原本は変更していない（後述の検証で md5 を確認済み）。
- 注入スクリプト：`~/workspace/.poke-trade/build_jp_save.py`。本体（ファイル 8192）とバックアップ（ファイル 29184、バンク 3）の両方に同じ内容を書き、両方のチェックサムを再計算する。

| 項目 | P1（リコ、ID `0xB186`） | P2（むさし、ID `0x4541`） |
|---|---|---|
| ポケモン 1 | チコリータ Lv5 | ヒノアラシ Lv7 |
| 技・PP | たいあたり `0x21`・なきごえ `0x2D`、PP 35／40 | ひっかく `0x0A`・にらみつける `0x2B`、PP 35／30 |
| HP・ステータス | HP 20、攻 11／防 12／速 10／特攻 11／特防 12 | HP 24、攻 13／防 12／速 12／特攻 13／特防 12 |
| 経験値 | 135 | 236 |
| ポケモン 2 | ピカチュウ Lv10 | ワニノコ Lv12 |
| 技・PP | でんきショック `0x54`・なきごえ `0x2D`、PP 30／40 | ひっかく `0x0A`・にらみつける `0x2B`、PP 35／30 |
| HP・ステータス | HP 28、攻 17／防 14／速 22／特攻 18／特防 16 | HP 32、攻 20／防 18／速 16／特攻 17／特防 16 |
| 経験値 | 1000 | 973 |
| 共通 | 個体値 `0x88`／`0x88`、なつき度 70、OT 名＝プレイヤー名をそのままコピー | 同じ |
| 図鑑「つかまえた」 | ピカチュウ・チコリータ | ヒノアラシ・ワニノコ |
| チェックサム（両スロット） | `B2C4` | `B188` |
| 変更バイト数 | 154 バイト | 152 バイト |

- 受付嬢ゲート：ファイル 9701（WRAM `$DA68`）の bit 7 を立てた（`0x00`→`0x80`、OPEN）。§13 で機能的に確認済みの方法。
- 現在地：コガネポケセン 2F（group 20、map 1、warp 0）。y／x は下記のスポーンずれのため、最終的に **y=0、x=3** で注入した（下記参照）。
- ニックネーム（日本語版文字コード。`pokecrystal/constants/charmap.asm` と JP ROM の種族名テーブルで検証）：
  - チコリータ `90 89 D8 E3 8F 50`、ピカチュウ `41 85 90 AE 82 50`、ヒノアラシ `9A 98 80 A5 8B 50`、ワニノコ `A9 95 98 89 50 50`。
  - **リ＝`$D8`**。手元の charmap.asm（英語版ツリー）にはカタカナのリが無く、JP ROM の種族名テーブル（チコリータ＝`90 89 D8 E3 8F`）で確認した。ワ＝`$A9`、ュ＝`$AE` は charmap と一致（「標準は `$AA`／`$AF`」という想定は ROM に無かった）。
- OT 名はプレイヤー名バイトをそのままコピー（リコ `D8 89 50 50 50 50`、むさし `D1 BB BC 50 50 50`）。

### 検証 5 段（リコ決定、2026-12-10 12:19 JST）の結果

**第 1 段：注入前セーブを原本として保全 — PASS**
- 原本の md5 を注入前に確認し、プリスティンコピー `jp_p1_preinject.sav`／`jp_p2_preinject.sav` を作成。注入対象 `jp_crystal_p1.sav`／`jp_crystal_p2.sav` はそのコピー。
- 作業終了後に原本の md5 を再確認：リコ （省略）、むさし （省略）。**原本は変わっていない。**

**第 2 段：本体とバックアップの更新対象を照合 — PASS**
- 本体（ファイル 8192）とバックアップ（ファイル 29184、バンク 3）の両方を更新。バックアップのチェックサム格納位置はファイル 32525（29184＋3341）で、更新前の計算値＝格納値であることを確認。
- 更新前のチェックサムは §14 と一致（P1 `9BC0`、P2 `9A6D`、両スロット）。バックアップの更新前 warp／最終スポーンはすべて 0（原本のまま。EN ビルダーも設定していなかった）。
- 注入スクリプトは、意図した範囲（パーティ・OT 名・ニックネーム・ゲート・マップ・図鑑・チェックサム）以外に書き込みが無いことを assert で確認している。

**第 3 段：両方のチェックサムを独立検証 — PASS**
- ビルダーとは独立のスクリプト `verify_jp_save.py` で、4 つのチェックサム（P1・P2 × 本体・バックアップ）を再計算し、格納値と比較。**すべて一致**（P1 `B2C4`、P2 `B188`）。チェック値（ファイル 8200＝`0x63`、11535＝`0x7F`）も OK。原本の md5 もこの段で再確認済み。

**第 4 段：注入後のセーブを再解析 — PASS**
- 独立のパーサ `parse_jp_save.py` で、両セーブの両スロットを読み戻した。パーティ数 2、種族・レベル・HP・技・PP・EXP・OT ID・OT 名・ニックネーム、ゲート OPEN（`0x80`）、現在地 group 20／map 1／y=0／x=3、図鑑ビット、チェックサム、**本体＝バックアップ（領域＋9..＋2946 が同一）**。すべて正しい。

**第 5 段：MusashiGB（ハーネス）で読み込み確認 — 主目的は PASS、ただし移動に問題あり（下記）**
- プローブ `probe_poke.c` のフェーズ 41（JP ROM `backup/PM_CRYSTAL.gbc.orig`、md5 で JP ROM と同一確認済み）で、注入セーブを読み込み Continue した。
- **WRAM のパーティが正しく読めることを確認（主目的は PASS）：**
  - P1：パーティ数 2、種族 `[98 19]`（チコリータ・ピカチュウ）、チコリータ Lv5 HP 20/20 技 [33,45] OTID B186、ピカチュウ Lv10 HP 28/28 技 [84,45] OTID B186。ゲート `$DA68=80`、マップ 20/1。
  - P2：パーティ数 2、種族 `[9B 9E]`（ヒノアラシ・ワニノコ）、ヒノアラシ Lv7 HP 24/24 技 [10,43] OTID 4541、ワニノコ Lv12 HP 32/32 技 [10,43] OTID 4541。ゲート `$DA68=80`、マップ 20/1。
  - プレイヤー名・OT 名・ニックネームのバイトも WRAM で確認済み。パーティメニューを開く操作をしてもパーティ数は 2 のまま（破壊なし）。
- ただし、スタートメニューのスクリーンショットではメニューが開いているようには見えず（フィールド画面のまま）、パーティメニューのスクリーンショットもフィールド画面に見える。メニュー表示の目視確認はできていない。WRAM のパーティ読み取りが第 5 段の主目的であり、そちらは PASS。

### スポーン位置のずれ（注入座標の訂正）— 判明した仕様
- JP ROM は Continue 時に、セーブに書いた y／x そのままの位置ではなく、**注入値に (x+2, y+6) を足した位置**にプレイヤーを置く。3 点で確認：
  - 注入 (y=3, x=5) → スポーン (x=7, y=9)
  - 注入 (y=2, x=2) → スポーン (x=4, y=8)
  - 注入 (y=1, x=3) → スポーン (x=5, y=7)
- ポケセン 2F のマップは 16×8 タイル（`pokecrystal` の `map_const POKECENTER_2F, 8, 4`＝8×4 ブロック、1 ブロック＝2×2 タイル）。y の有効範囲は 0〜7。
- 最初の注入 (y=3, x=5) ではスポーン (7,9) がマップ外（y=9＞7）になったため、**注入座標を y=0, x=3 に変更して注入し直した**。最終的なスポーンは (5,6)＝マップ内の下から 2 行目。チェックサム・再解析・読み込み確認はすべて変更後のセーブでやり直し済み（上記の第 3〜5 段は最終版の結果）。
- このオフセットがあるため、交換の受付嬢 (5,2) の正面 (5,3) に Continue で直接スポーンさせることはできない（y=−3 が必要になる）。到達できる最も上のスポーンは y=6（注入 y=0）。

### ブロッカー：ポケセン 2F での移動が正しく動かない
- **現象（フェーズ 42・43、両セーブで同一、複数回再現）：**
  - スポーン (5,6) から、下を押すと下に 1 歩進む（正しい）。
  - 上を押しても上に進まない（動かないか、下に 1 歩進む）。
  - 左・右を押すと、右下方向に進む（例：左で (5,7)→(6,9)）か、動かない。同じ操作でも run ごとに結果が変わる（不安定）。
  - 画面はほとんど黒く、マップのタイルがほとんど表示されない（マップ外／ボイドを見ているように見える）。スタートメニューも開いているように見えない。
- **2F 固有であることの確認：** 同じプローブ・同じ操作パターンで、原本のセーブ（自宅 1F）では上・左・右がすべて正しく動く（上 2 回で y=4→1、左で x=9→8、右で x=8→9）。入力機構そのものは壊れていない。問題は 2F マップ（または JP ROM の 2F 扱い）に固有。
- **注入が原因ではないことの確認：** シーン ID 領域（WRAM `$D900`〜`$DA00`）は原本と注入後で同一（非ゼロは `$D94A=84`・`$D97B=01` のみ、両方同じ）。注入がシーン ID を壊したのではない。`wMapStatus`（JP `$D423`）＝2（通常のフィールド処理中）。プレイヤーオブジェクト構造体の署名（スプライト・移動タイプ＝PLAYER）も正しい。
- **原因は未特定。** スポーンのオフセット (x+2, y+6) との関連も不明。EN 交換テスト（§12）は同じプローブ・同じ入力で 2F の移動と交換ができたので、EN／JP での 2F 扱いの違いの可能性があるが、EN ROM との比較はしていない（JP 交換テストでは EN を混ぜない方針のため）。
- **影響：** スポーン (5,6) から受付嬢 (5,2) まで歩いて行けないため、**現状のままでは交換テスト（受付嬢に話しかける）ができない。** 交換テストの前に、この問題の解決が必要。

### 交換テストの前にまだ残っていること
1. **2F での移動・入力の問題の解決（ブロッカー）。** 原因調査（JP ROM の 2F マップ読み込み・シーン・カメラ／スクロールの扱い）と修正、または回避策の採用。回避策の案：ハーネス側で WRAM 書き込みによりプレイヤーを受付嬢の正面 (5,3) に直接置く（フェーズ 81 でパーティ書き込みに使ったのと同じ方法）。通信自体の検証が目的なら、これで十分な可能性があるが、採用はリコ／交換テスト担当の判断に任せる。
2. 受付嬢（交換担当、(5,2)）に話しかけられることの確認。
3. その後、交換テスト本体。JP ROM 同士、JP セーブ同士でやること。EN の ROM・セーブ・データは混ぜない。交換するポケモンは 2 本で別個体（本 §15 の注入は P1・P2 で別個体になっている）。
4. 交換テスト自体はこのタスクではやっていない。

### ファイル
- 注入セーブ（最終版、y=0／x=3）：`~/workspace/.poke-trade/jp_crystal_p1.sav`、`~/workspace/.poke-trade/jp_crystal_p2.sav`
- 注入前プリスティンコピー：`~/workspace/.poke-trade/jp_p1_preinject.sav`、`~/workspace/.poke-trade/jp_p2_preinject.sav`（原本と md5 一致）
- スクリプト：`~/workspace/.poke-trade/build_jp_save.py`（注入）、`~/workspace/.poke-trade/verify_jp_save.py`（第 3 段）、`~/workspace/.poke-trade/parse_jp_save.py`（第 4 段）
- プローブ：`~/workspace/.poke-trade/probe_poke.c`（フェーズ 41＝読み込み確認、42＝移動・スクリーンショット、43＝移動、44＝WRAM ダンプ）、`~/workspace/.poke-trade/probe_poke`
- スクリーンショット：`~/workspace/.poke-trade/shots/jp41_*`、`~/workspace/.poke-trade/shots/jp42_*`
- 原本（変更なし）：`~/workspace/user/files/PM_CRYSTALRIKO.sav`（md5 （省略））、`~/workspace/user/files/PM_CRYSTAL_Musashi.sav`（md5 （省略））
- 時計コード HOLD を守った。コアの変更なし。公開リポジトリは変更していない。

## §16 JP 交換テスト（2026-12-10）— 交換は成立しなかった。リンク未確立。原因は「去るスクリプト」の凍結

### 結論
- **交換は成立しなかった。** 受付嬢との会話が始まらず、リンクが確立しなかった（フェーズ 46）。したがってパーティの交換・照合・セーブは行っていない。posttrade セーブは作られていない。
- どこまで進んだか：Continue → ワープ再入場で (5,3) に配置（読み戻し確認済み）→ 受付嬢への会話試行（上＋A、挨拶 A×4）→ リンク待ち 3600 フレーム。ここで止まった。リンクモードは両方とも 0 のまま、シリアルは 1 バイトずつしか流れなかった。
- 原因は 2F の移動問題（§15 の問題 2）そのものではなく、その奥にあった**スクリプトの凍結**である。2F に Continue すると、リンク部屋から出る歩行スクリプト（`Script_LeftCableTradeCenter` → `Script_WalkOutOfLinkTradeRoom`）が `WAIT_MOVEMENT`（スクリプトモード 2）で止まり、すべての入力（移動・スタートメニュー・A 会話）をブロックする。ワープ再入場は描画とオブジェクト構造体を直すが、このスクリプトは消えない。スクリプトを消す実験では移動が（一時的に・不安定に）動いたが、スクリプトはすぐ再発し、A 会話はできなかった。
- **2F 移動は未解決のまま。交換テストが失敗しても、解決済みにはしない。** 以下、三つを分けて残す。

### (1) JP セーブ注入：検証 5 段すべて PASS（§15 のまま、変更なし）
- P1 リコ（ID `0xB186`）＝チコリータ Lv5＋ピカチュウ Lv10、P2 むさし（ID `0x4541`）＝ヒノアラシ Lv7＋ワニノコ Lv12。ゲート OPEN、コガネポケセン 2F、図鑑「つかまえた」も立てた。本体＋バックアップ（バンク 3）の両方を更新、チェックサム P1 `B2C4`、P2 `B188`。
- 原本・注入済みセーブは変更していない（作業後に md5 を再確認）：
  - 原本 `PM_CRYSTALRIKO.sav`＝（省略）、`PM_CRYSTAL_Musashi.sav`＝（省略）
  - 注入 `jp_crystal_p1.sav`＝（省略）、`jp_crystal_p2.sav`＝（省略）
  - 作業コピー `jp_trade_p1.sav`／`jp_trade_p2.sav` は注入セーブと md5 一致（変更なし）
- フェーズ 46 の開始時パーティも注入通りであることを再確認した：P1 `[152, 25]`（チコリータ Lv5 HP 20/20 技 `[33,45]`、ピカチュウ Lv10 HP 28/28 技 `[84,45]`、OTID `B186`、EXP 135／1000）、P2 `[155, 158]`（ヒノアラシ Lv7 HP 24/24 技 `[10,43]`、ワニノコ Lv12 HP 32/32 技 `[10,43]`、OTID `4541`、EXP 236／973）。

### (2) 2F 移動：未解決（原因が一段深くなった）
- §15 の現象（下だけ進む、上は進まないか下に進む、左・右は右下に進むか動かない、画面はほとんど黒い）は再現した。ただし今回の調査で、これは単なる「移動がおかしい」ではなく、**スクリプトがプレイヤーを勝手に動かしている＋入力がスクリプトにブロックされている**、という二層構造であることが分かった。
- **凍結の正体（フェーズ 46〜51 で特定）：**
  - Continue 直後から、スクリプト状態が `wScriptMode`（JP `$D428`）＝`02`（`WAIT_MOVEMENT`＝移動待ち）、`wScriptRunning`（`$D429`）＝`FF`、スクリプトバンク（`$D42A`）＝`$1D`、スクリプト位置（`$D42B`〜`$D42C`）＝`$76B0`、スタック（`$D42E`〜）＝`1D 0A 76`（戻り先 `$760A`）になっている。すべての状態（Continue 直後、自宅へのワープ後、2F へのワープ後）で同じ値。
  - JP ROM のバンク `$1D`、`$7607`〜を EN `pokecrystal` のスクリプト命令表で読むと、呼び出し元は `scall $769E`（`$7607`）→ `setscene 0`（`$760A`）→ `setmapscene 20, 2, 0`（`$760C`）→ `end`（`$7610`）で、EN の `Script_LeftCableTradeCenter`（リンク部屋から出るスクリプト：歩行を呼んでからシーンを戻す）と一致する。呼び出し先 `$769E` は `checkflag $009F` → `iftrue $76B1` → `applymovement` 連続（JP の `applymovement`＝`$68`）で、EN の `Script_WalkOutOfLinkTradeRoom`（受付嬢とプレイヤーを歩かせて部屋から出す）と一致する。現在の実行位置 `$76B0` は、3 番目の `applymovement`（オブジェクト 2、移動データ `$7850`）の直後で、この移動の完了を待っているところである。
  - つまりゲームは「トレード部屋から出る」歩行スクリプトを実行中で、その NPC の移動が終わらないため先に進めない。入力はスクリプト実行中は処理されないので、移動・スタートメニュー・A 会話がすべて無反応になる。画面は静止画のまま（3 枚のスクリーンショットがバイト一致）。
- **Continue 時のオブジェクト構造体が stale（フェーズ 51、JP オブジェクト構造体は 40 バイト刻み、プレイヤー `$D4C9` 起点）：**
  - Continue 直後のプレイヤー構造体：`mapx/mapy=FF/FF`（無効）、`action=02`、`stepframe=0A`（動作の途中）。MAP＝`(15,14)` で座標 `(5,6)` と食い違っている（＋4 ではなく ＋10／＋8）。
  - Continue 直後の NPC 構造体：NPC1（交換受付嬢の枠 `$D4F1`）のスプライトが `$0C`（受付嬢 `$38` ではない）、移動タイプ `$14`、`action=02`、`stepframe=06`（動作の途中）、MAP＝`(11,7)`。NPC2（`$D519`）のスプライトが `$2E`、`movtype=09`。NPC3・NPC4 は空。つまり **Continue では 2F の NPC が正しく読み込まれていない**（古い／ゴミの構造体が残っている）。
  - ワープ再入場後の NPC 構造体は正しい：NPC1＝スプライト `$38`、MAP＝`(9,6)`（＝(5,2)＋4）、NPC2＝スプライト `$38`、MAP＝`(13,6)`（＝(9,2)＋4）、どちらも `action=01`、`stepframe=00`（静止）。プレイヤーも MAP＝`(9,7)` で座標 `(5,3)` と一致する。ワープは描画と構造体を直すが、スクリプトは消えない。
- **同マップワープは原因ではない（フェーズ 48）：** 2F から自宅（24/6）へのワープでも凍結したまま（下・上・スタートが無反応、スクリプトモード `02` のまま）。自宅でも動かないので、2F 固有の描画問題ではなく、スクリプトの凍結が本体である。なお自宅 1F は Continue 直後（原本セーブ）では正常に動くので、凍結は「2F に Continue した注入セーブの状態」で起きている。
- **シーンは 0 なのに leave スクリプトが走る（未解明）：** ポケセン 2F のシーン変数 `wPokecenter2FSceneID`（JP `$D965`、JP ROM の `MapScenes` テーブル＝ファイル `0x4d012`、バンク 19 から特定：20/1→`$D965`、20/2→`$D966`、20/3→`$D967`）は Continue 直後 `0`（`CHECK_MYSTERY_GIFT`）で、`LEAVE_TRADE_CENTER`（1）ではない。シーンだけを見れば leave スクリプトは走らないはずなのに走っている。シーン選択ポインタ（JP `$DBEA`）も `0000`、カウント `00` で、シーン経由の起動を示していない。何が leave スクリプトを起動したかは未特定（遅延スクリプト／セーブ内の別状態／ゲート OPEN との関係などが候補だが、反証できていない）。**推測で断定しない。**
- **スクリプトクリアの実験（フェーズ 49・50、ハーネス限定の調査用書き込み。交換の配置補助には使っていない）：**
  - `$D428=0`・`$D429=0` に書くと、直後の 120 フレームでプレイヤーが入力なしに `(5,6)`→`(6,7)` へ動いた（スクリプトの `applymovement PLAYER` がプレイヤーを歩かせている）。その後の下入力で `(6,7)`→`(6,9)`（下 2 歩分、斜め気味）、上入力で動かず、スタートメニューも開かない。スクリプトモードはすぐ `02` に戻り、実行位置は `$76B0`→`$76AC` とわずかに動いた。つまり**クリアは一時的に入力をほどくが、スクリプトは再発する**。
  - クリア後にワープ再入場 (5,3) して上＋A を試しても、会話は始まらなかった（向きも変わらず、下向きのまま）。スクリプトが残っている限り、受付嬢への会話はできない。
  - クリア後の移動も §15 と同じく斜め・誤方向で不安定だった。§15 の「2F の移動がおかしい」は、スクリプトによる自動移動と D パッド入力のブロックが混ざった見え方だった可能性が高い。根本の移動処理そのものも、Continue 直後の 2F 状態では壊れている（構造体の食い違いがその証拠）。

### (3) 交換テスト：WRAM による配置補助を使用した条件で実施 — リンク未確立で失敗
- **実施条件（リコ承認 2026-12-10 12:48 JST）の遵守：**
  1. 注入済みセーブは変更していない。WRAM 操作はハーネスの実行時だけ。注入セーブ・作業コピーの md5 は作業前後で一致（上記 (1) 参照）。
  2. 配置の WRAM 書き込みは §15 の実測・解析済みの座標情報だけを使った（`jp_warp_reenter`：グループ `$DC7B`=20、番号 `$DC7C`=1、x `$DC7E`、y `$DC7D`、`defSpawn` `$D001`=`$FF`、`hMapEntry` `$FF9F`=`$F1`、`mapStatus` `$D423`=1）。未確認のアドレスを推測で使っていない。**診断用のスクリプトクリア（`$D428`／`$D429`、フェーズ 49・50）はハーネス限定の調査用書き込みで、交換テストの配置補助には使っていない。** 交換テスト本体（フェーズ 46）ではスクリプトクリアをしていない。
  3. 配置直後に読み戻し確認をした：両方ともマップ 20/1、座標 (5,3)、MAP＝(9,7)、向き＝下（`00`）。`PLACEMENT check: P1 (5,3)=1 MAP=(9,7) facing=00 | P2 (5,3)=1 MAP=(9,7) facing=00`。
  4. 受付嬢との会話開始から通信開始までを記録しようとしたが、会話自体が始まらなかった。試行と凍結の記録はある：スクリーンショット `shots/jp46_p1_placed.png`・`jp46_p2_placed.png`・`jp46_p1_talk.png`・`jp46_p2_talk.png`・`jp46_p1_waiting.png`・`jp46_p2_waiting.png`（3 時点ともバイト一致＝画面が完全に静止）、ログ `poke46.log`（`[after talk A]`〜`[after link wait]` のダンプ）。
  5. 交換に至らなかったので、交換後のパーティ照合はなし。セーブして再ロードした後の確認もなし。`jp_crystal_p1_posttrade.sav`／`jp_crystal_p2_posttrade.sav` は作られていない。
- **フェーズ 46（JP 交換）の経過：**
  - 両方とも Continue → ワープ再入場 (5,3)（`warp P1=1 P2=1`、配置確認 PASS）。描画は正しい（受付嬢の部屋、プレイヤーは受付嬢の正面 (5,3) に下向き）。
  - 会話試行：両方に上（5 フレーム保持）→ A（5 フレーム保持）。その後、挨拶 A を 4 回。`linkMode`（JP `$C2DC`）は 0 のまま。フィルタ（JP `$CF9C`）は `03` のまま。
  - リンク待ち 3600 フレーム（120 回×30 フレーム）：`linkMode P1=0 P2=0`、`hSer=FF`、転送バイト数 `1/1`（最初の 1 バイトだけで止まっている）、`waits=2`、`caps=2`。マップも 20/1 のまま変わらない。`linked=0`、`LINK NOT ESTABLISHED` で終了。
  - 画面は会話ボックスも出ず、プレイヤーの向きも変わらず、完全に静止していた。
- **交換の設計（EN §12 と同じ）は未実行：** P1 はチコリータ Lv5 を出し、ヒノアラシ Lv7 を受け取る。P2 はヒノアラシ Lv7 を出し、チコリータ Lv5 を受け取る。個体は交換で入れ替わること。会話→リンク→トレード部屋（20/2）→コンソール→STEP1〜4→交換、のいずれにも到達していない。
- **通信中は早送りしていない。** 通常速度のみ、64T スライスのロックステップ。時計コード HOLD を守った。コアの変更なし。公開リポジトリは変更していない。
- **JP アドレスの特定（今回の収穫。交換が動けばそのまま使える）：**
  - `wMenuJoypadFilter`（JP）＝`$CF9C`、カーソル Y＝`$CF9D`、カーソル X＝`$CF9E`。根拠：JP ROM のコードに `LD A,$13; LD [$CF9C],A`（バンク 10、`0x288a1`）、`LD A,$23; LD [$CF9C],A`（バンク 10、`0x288e8`）、`LD A,$03; LD [$CF9C],A`（バンク 1・10・20）があって、EN ROM の同じパターン（`$CFA8` への `C1`／`13`／`23`／`03`、バンク 10 に集中）と完全に一致する。`C1` の直接ストアは JP にはないが、13／23／03 の三つが同じアドレス `$CF9C` に集まることと、EN との対応で十分に強い。なお `$C2DC` への `LD A,$03` も JP・EN 両方にあり、JP の `wLinkMode`＝`$C2DC`（EN と同じ）も確認できた。
  - `wPokecenter2FSceneID`（JP）＝`$D965`（`MapScenes` テーブルから）。
  - スクリプト状態：モード `$D428`、実行中 `$D429`、バンク `$D42A`、位置 `$D42B`〜`$D42C`、スタックサイズ `$D42D`、スタック `$D42E`〜（EN `$D437`〜から −`$0F`）。
  - オブジェクト構造体：JP は 40 バイト刻み、プレイヤー `$D4C9` 起点。NPC1（交換受付嬢）`$D4F1`、NPC2（対戦受付嬢）`$D519`、NPC3 `$D541`、NPC4 `$D569`。MAP_X／Y は構造体＋16／＋17（＝座標＋4）。
  - フェーズ 46 のプローブはこれらの JP アドレスで動くようになっている（`jp_ls_dump`、`jp_party_full`、`jp_warp_to`、`jp_pos`）。フィルタ `$CF9C` が `C1`／`13`／`23`／`03` を取ることの実地確認は、メニューが開けなかったためできていない。交換が動いたときに初めて確認できる。

### 次の選択肢（リコの判断が必要）
- **案 C（推す）：1F 経由の正常遷移で 2F に入る。** Continue は自宅（正常に動く）で済ませ、コガネポケセン 1F にワープし、階段を歩いて 2F へ正常に入る。2F への入場をゲーム自身のワープイベントに任せれば、Continue 直後の stale なオブジェクト構造体と leave スクリプトの凍結を避けられる可能性がある。ワープ先 1F のグループ／番号／階段位置の特定と、階段歩行の確認が必要。ワープ自体は構造体を直すことが分かっている（フェーズ 47・48）。
- **案 B：スクリプトクリア＋オブジェクト再初期化を拡張配置補助として承認してもらう。** フェーズ 49・50 のクリアだけでは不十分（再発するし、A 会話ができない）なので、クリアに加えて NPC 構造体の再読み込み（ワープ）や、leave スクリプトの起動元の特定と停止が必要になる。条件 2（§15 の座標情報だけを使う）を超える介入なので、承認なしではやらない。
- **案 A：注入セーブの 2F 状態を修正する。** シーン／オブジェクト／ゲートなど、Continue 直後の 2F 状態を正す。ただし leave スクリプトの起動元が未特定のため、何を直せばよいかはまだ分からない。推測でのセーブ修正はしない。
- **共通の未解決事項：** leave スクリプトの起動元（シーンは 0 なのに走る理由）、2F の移動処理そのものの壊れ方（Continue 直後の構造体の食い違い）、スクリプトクリア後の再発の仕組み。いずれも未解決のまま記録する。交換テストが成功しても、2F 移動は解決済みにしない（§15 の問題 2 と同じ扱い）。

### ファイル
- 報告書：`~/workspace/pokemon_trade_setup_2026-12-10.md` §16（本節）
- プローブ：`~/workspace/.poke-trade/probe_poke.c`（フェーズ 45＝JP フィルタ特定、46＝JP 交換、47＝ワープ再入場、48＝他マップへのワープ、49＝スクリプトクリア、50＝シーン＋スクリプトクリア＋ワープ＋会話、51＝NPC 構造体ダンプ）、`~/workspace/.poke-trade/probe_poke`（ビルド済み）
- ログ：`~/workspace/.poke-trade/poke46.log`（交換、リンク未確立）、`poke47.log`（ワープ再入場）、`poke48.log`（他マップへのワープ）、`poke49.log`（スクリプトクリア）、`poke50.log`（シーン＋クリア＋ワープ＋会話）、`poke51.log`（NPC 構造体）
- WRAM ダンプ：`~/workspace/.poke-trade/jp48_0_continue.bin`・`jp48_1_continue.bin`（Continue 直後）、`jp48_0_poke2f.bin`・`jp48_1_poke2f.bin`（ワープ後）、`jp47_0/1_start.bin`・`jp47_0/1_list.bin`・`jp47_0/1_submenu.bin`・`jp47_0/1_trade.bin`（フェーズ 47 の各状態）
- スクリーンショット：`~/workspace/.poke-trade/shots/jp46_p1_placed.png`・`jp46_p2_placed.png`・`jp46_p1_talk.png`・`jp46_p2_talk.png`・`jp46_p1_waiting.png`・`jp46_p2_waiting.png`、`shots/jp47_post_warp.png`、`shots/jp48_home.png`・`jp48_poke2f.png`、`shots/jp49_menu.png`、`shots/jp50_menu.png`・`jp50_talk.png`・`jp50_talk2.png`
- 作業コピー（変更なし）：`~/workspace/.poke-trade/jp_trade_p1.sav`・`jp_trade_p2.sav`
- 交換後セーブはなし（`jp_crystal_p1_posttrade.sav`／`jp_crystal_p2_posttrade.sav` は作られていない）

---

## §17 案 C（1F 経由の正常遷移）— チェックポイント到達（2026-12-10）

**結論：チェックポイントに到達した。両プレイヤーとも受付嬢 (5,2) の正面 (5,3) に立ち、話す直前で止めた。会話は試みていない。2F に正常入場したあと、去るスクリプトは再発しなかった。移動・START メニューとも正常。§16 の凍結は、Continue で 2F に直接入ったときのものだった。**

### 17.1 JP ROM から確認した 1F・2F のマップ ID とワープ座標

JP ROM（`~/workspace/.poke-trade/backup/PM_CRYSTAL.gbc.orig`、2 MB、md5 （省略））のマップイベントブロックを直接読んだ。EN 版との違いがあるため、EN の値をそのまま使っていない。

- **コガネポケセン 1F：group 11、map 20。** MapEvents はファイル `0x5763d`。ワープ 4 本：
  - (y=15, x=6) → (11, 2) warp 15（出口、コガネシティ）
  - (y=15, x=7) → (11, 2) warp 15（出口、コガネシティ）
  - (y=6, x=0) → (11, 21) warp 1（モバイルオフィス）
  - **(y=15, x=0) → (20, 1) warp 1（階段、2F へ）**
  - 座標イベント 2 本：GS ボール（scene 0、(15,6) ptr `$6940`／(15,7) ptr `$6955`）。
- **コガネポケセン 2F：group 20、map 1（§15 と同じ）。** MapEvents はファイル `0x77cdd`。ワープ 6 本：
  - (0,7) → (20,1) warp `FF`（バックアップワープ、階段からの到着先）
  - **(4,0) → (20,2) warp 1（交換センター）** — EN は (5,0)。JP は 1 マス左。
  - **(8,0) → (20,3) warp 1（コロシアム）** — EN は (9,0)。JP は 1 マス左。
  - (13,2) → (20,4) warp 1（タイムカプセル）— EN と同じ。
  - (6,0) → (20,5) warp 1（モバイルトレードルーム）
  - (10,0) → (20,6) warp 1（モバイルバトルルーム）
- **JP/EN の違い（確認済み）：**
  - 1F の出口・階段は JP では y=15（EN は y=7）、x=6/7（EN は x=3/4）。モバイルオフィス (6,0) は両方同じ。行き先（コガネシティ 11/2、モバイルオフィス 11/21、2F 20/1）が一致するので、このブロックがコガネポケセン 1F であることは確実。
  - 2F の交換・対戦のドアは JP が EN より 1 マス左（x=4／x=8）。受付嬢は JP でも (5,2)（§16 の NPC 構造体で確認済み）。
  - JP の 1F MapAttributes（ファイル `0x95fe4`）は h=16、w=16 ブロック（32×32 タイル）と読めるが、EN は h=4、w=5 ブロック（10×8 タイル）。この値が JP の本当の MapAttributes かは**未確認**（`3d 76` の検索で 6 件ヒットし、この 1 件だけが自己整合的だったが、h/w=16×16 は不自然）。階段ワープが (0,15) で実際に発火したことから、JP の 1F は EN より縦に長い（または座標の解釈が違う）ことが実測で裏付けられた。未解決のまま残す。
- 2F のオブジェクトイベント（13B ずつ、ファイル `0x77d06` から）：交換受付嬢 sprite `$38`、(5,2)、スクリプト `$73eb`。対戦受付嬢 `$38`、(9,2)、スクリプト `$74a0`。タイムカプセル `$38`、(13,3)、スクリプト `$757b`。警官 sprite `$43`、(1,1)、スクリプト `$77e8`。

### 17.2 受付嬢のゲート条件 — Claude の仮説を JP ROM から検証（完了）

- **Claude の仮説は正しかった。** 受付嬢のスクリプトは ENGINE_POKEDEX ではなく、**EVENT_GAVE_MYSTERY_EGG_TO_ELM（ふしぎなタマゴをウツギ博士に渡したフラグ、index 31 / bit 7）**をチェックする。
- JP 交換受付嬢スクリプト（bank `$1D`、アドレス `$73eb`、ファイル `0x773eb`）をデコード：
  - 先頭 `31 1f 00` = **checkevent 31**（ふしぎなタマゴ）。続く `08 db 73` = iffalse `$73db`（閉鎖スクリプトへ）。
  - 閉鎖スクリプト（`$73db`）：faceplayer（`6a`）、opentext（`47`）、writetext `$7b2a`（Text_TradeRoomClosed）、waitbutton（`53`）、closetext（`49`）、end（`90`）。
  - EN ソース（`maps/Pokecenter2F.asm`、`LinkReceptionistScript_Trade`）でも、スクリプトは最初に EVENT_GAVE_MYSTERY_EGG_TO_ELM だけをチェックし、その後 opentext → 紹介文 → yesorno → モバイル／ケーブル分岐。**ENGINE_POKEDEX／checkflag はどこにもない。**
  - 対戦受付嬢スクリプト（`$74a0`）も checkevent 31 から始まる。
- EN の `constants/event_flags.asm` を数えて確認：EVENT_GAVE_MYSTERY_EGG_TO_ELM = **index 31**（バイト 3、ビット 7）。Claude の主張（index 31 / bit 7）と完全一致。
- JP の wEventFlags ベースは `$DA65` なので、バイト 3 = `$DA68`、ビット 7 = `0x80`、ファイルオフセット 9701（本体・バックアップ共通）。
- **切り分け（検証済み）：** 会話が始まって「ただいま ちょうせいちゅう です」と返る場合はこのフラグが未設定。会話自体が始まらない（ウィンドウが出ない）場合はスクリプト凍結が原因。§16 は後者だった。
- **注入済みセーブの Mystery Egg フラグ：立っている（OPEN）。** ファイル 9701（本体・バックアップの両方）= `0x80`。原本は `0x00`（閉鎖、ゲーム開始直後なので当然）。**リコの予想（立っていない可能性が高い）は、注入済みセーブについては当たっていない。** §15 の注入で立てられていた。

### 17.3 ポケモン図鑑の入手フラグ — 受付嬢はチェックしていない（完了）

- **ENGINE_POKEDEX：JP では `$D83F` のビット 0。** EN では index 11、wStatusFlags のビット 0。JP の EngineFlags テーブル（ファイル `0x80462`、bank 0x20:4462）のエントリ 11 = (`$D83F`、マスク `0x01`)。ファイルオフセットは 9148（本体）、30131（バックアップ）。`file = 8201 + (WRAM − $D48C)` で換算。
- **ENGINE_POKEDEX ビット 0 = 0（未入手）。原本・注入済みとも、両スロットとも。** wStatusFlags（ファイル 9148）= `0x10`（ビット 4 = ROCKET_SIGNAL が立っている。ゲーム開始直後としては奇妙だが、記録のまま残す）。wPokegearFlags（ファイル 9415）= `0x84`（POKEGEAR ビット 7＋PHONE_CARD ビット 2）。
- 原本がゲーム開始直後（パーティ空、ウツギ博士からポケモンをもらっていない、図鑑なし）であることと整合する。注入済みセーブは、パーティ＋図鑑「つかまえた」ビット＋Mystery Egg ゲート OPEN があるのに、ゲームの認識では「ウツギ博士からポケモンをもらっていない（EVENT_GOT_A_POKEMON_FROM_ELM、index 26、ファイル 9701 のビット 2 = 0）」「図鑑をもらっていない」という人工的な状態になっている。
- **受付嬢のスクリプトは図鑑をチェックしない（§17.2 でデコード済み）ので、図鑑未入手は会話のブロッカーにはならない。** ただし、注入済みセーブの人工的な状態として §17 に記録する。
- なお、現在の凍結（去るスクリプト）は会話の前に起きているので、図鑑の有無は凍結の原因ではない（リコの指摘通り）。§17.4 で凍結は解消した。

### 17.4 案 C の実行結果 — フェーズ 52（P1・P2 とも）

- 作業セーブ（原本・注入済みセーブは変更なし。コピーのみ使用）：
  - `~/workspace/.poke-trade/jp_planc_p1.sav`（md5 （省略）、チェックサム B2DA／B2DA）
  - `~/workspace/.poke-trade/jp_planc_p2.sav`（md5 （省略）、チェックサム B19E／B19E）
  - 注入済みセーブからコピーし、位置だけ自宅（warp 3、group 24、map 6、y=4、x=9）に変更。本体＋バックアップ（バンク 3）の両方を更新し、両方のチェックサムを再計算。変更バイトはマップ＋チェックサムの 12 バイトずつのみ。
  - md5 再確認：注入済みセーブ（P1 （省略）、P2 （省略））、原本（リコ （省略）、むさし （省略））とも作業前後で変化なし。
- プローブ：`~/workspace/.poke-trade/probe_poke.c` フェーズ 52。ログ `poke52_p1.log`・`poke52_p2.log`。WRAM ダンプ `jp52_p1_2f_0/1.bin`・`jp52_p1_ckpt_0/1.bin`（P2 も同様）。スクリーンショット `shots/jp52_p1_1f.png`・`jp52_p1_2f_arrive.png`・`jp52_p1_2f_menu.png`・`jp52_p1_checkpoint.png`（P2 も同様）。
- **(1) 自宅での Continue：正常。** P1・P2 とも map 24/6、(9,4)、MAP=(13,8)、facing 08、mapStatus 2、filter 03、スクリプトモード 00、running 00、シーン `$D965`=0、PC=2D54、linkMode 0。DOWN で y=4→5、UP で y=5→4 と移動。START でメニュー開（filter 0B、モード 01、running FF）、B で閉（モード 00）。
- **(2) 1F へのワープ：成功。** 強制ワープ（MAPSETUP_WARP）で (11,20) に入場。P1・P2 とも map 11/20、(2,14)、MAP=(6,18)、mapStatus 2、filter 00、スクリプトモード 01、running FF。**これで 1F のマップ ID (11,20) が機能的に確認できた。** ナース sprite `$37` が object1Struct にあり、wMapObjects ではナースが (7,7)（EN の (3,1) とは違う）。JP の 1F レイアウトは EN と異なる。
  - 注意：1F ワープ直後のスクリプトモードは 01（running FF）のままだが、移動はできる（下記）。自宅では移動後にモード 00 に戻るのと違う。1F のモード 01 が何を意味するかは未特定。移動をブロックしないことは実測済み。
  - **ワープイン位置の注意：** 最初 (2,6) に入れたところ、RIGHT・LEFT・DOWN のどれも位置が変わらなかった（向きだけ変わる）。(2,6) は JP の 1F レイアウトでは悪い位置だった（カウンター付近の可能性。ナースが (7,7) にいて、出口・階段が y=15 にあることから、床は下の方にある）。(2,14)（階段の 1 マス上）に変えたら、RIGHT で x=2→3、LEFT で x=3→2 と正常に動いた。**1F の移動は (2,14) では正常。**
- **(3) 階段を歩いて 2F へ：成功。** (2,14) から DOWN で (2,15)、LEFT で (1,15)、LEFT で **(0,15) を踏んだ瞬間に 2F へワープ**。P1・P2 とも同じ。**JP の 1F 階段は (0,15) であることが実測で確定した**（EN の (0,7) ではない）。2F 到着は (0,7)、MAP=(4,11)、facing 08、mapStatus 2、filter 00。
- **(4) 2F 到着直後の状態（最重要）：去るスクリプトは再発しなかった。**
  - P1・P2 とも：スクリプトモード **00**、running **00**、bank 1D、pos 73C1、stack 00、シーン `$D965`=**0**、PC=43F3（P1）／43A7（P2 は PC だけ違う）、linkMode 0。
  - §16 の Continue 直入ではモード 02（WAIT_MOVEMENT）で凍結していたが、**階段からの正常入場ではモード 00 のまま。去るスクリプト（`Script_LeftCableTradeCenter` → `Script_WalkOutOfLinkTradeRoom`）は発火しなかった。**
  - 2F 到着時のオブジェクト構造体（P1・P2 同じ）：playerStruct `$D4D6` は sprite 08、mapx/mapy 04/0B（=(0,7)+4）、facing 08。object1Struct `$D4FE` は sprite 00（空）。wMapObjects `$D71E` は `FF D5 78 01 38 06 09 06 00 FF FF A0 00 EB 73 FF`。
  - 2F 到着画面（`jp52_p1_2f_arrive.png`）：ピンクの菱形フロア、左上に青いドア／階段、プレイヤーが左下にいる。§16 の黒い画面・乱れたタイルとは違い、正常な描画。
- **(5) 2F での移動・メニュー：正常。**
  - DOWN（(0,7) から）：位置変わらず、facing 00。y=7 はマップの下端（2F は 8 マス）なので、壁／端でブロックされただけ。凍結ではない。
  - UP：(0,7)→(0,6) と移動。**2F で自由に歩ける。**
  - START：メニュー開（filter 0B、モード 01、running FF）。B で閉（モード 00）。**START メニューも正常。**
- **(6) 受付嬢の正面 (5,3) までの歩行：到達。**
  - (0,6) から (5,4) 経由で歩いた。y=3 の直線ルートは (3,3) でブロックされる（カウンターの仕切り／壁。3 回試して動かず）。y=4 に下りてから右へ進むルートに変えたら通れた：(0,6)→(0,4)→(1,4)→(3,4)→(5,4)→UP で **(5,3) 到達**。P1・P2 とも同じ経路・同じ結果。
  - (3,3) が何でブロックされているか（カウンターの延長か、仕切りか）は未特定。2F のマップブロックデータは読んでいない。移動のブロッカーではなく、経路の問題として記録する。
- **(7) チェックポイントの状態（話す直前で停止。A は押していない。会話は試みていない）：**
  - P1・P2 とも：map **20/1**、(x, y) = **(5, 3)**、MAP=(9,7)、facing **04（上向き、受付嬢 (5,2) を向いている）**、mapStatus 2、filter 00。
  - スクリプト：モード **00**、running **00**、bank 1D、pos 73C1、stack 00、シーン `$D965`=**0**、PC=439C（P1）／43A7（P2）、linkMode **0**、filter 00。
  - playerStruct `$D4D6`：`04 00 00 09 07 09 07 06 12 00 90 10 00 00 00 00 04 00 00 00 00 00 00 00 00 00 00 00 38 01 0C 06 00 00 02 FF 00 05 00 01 00`（sprite 04、mapx/mapy 09/07、facing 04）。
  - object1Struct `$D4FE`：`00 00 00 09 06 09 06 09 06 11 90 00 00 00 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 38 02 0C 06 00 00 02 FF 00 05 00 01 01`（sprite `$38`＝受付嬢、mapx/mapy 09/06 = (5,2)+4。**受付嬢が (5,2) に正しくいる**）。
  - wMapObjects `$D71E`：`FF D5 78 01 38 06 09 06 00 FF FF A0 00 EB 73 FF`。
  - スクリーンショット `shots/jp52_p1_checkpoint.png`・`shots/jp52_p2_checkpoint.png`：両方とも同じ画面。プレイヤーが受付嬢の正面に立ち、上を向いている。右にコロシアムの受付嬢も見える。画面は正常（黒くない、タイルも乱れていない）。
  - フレーム数：5485（P1・P2 とも）。通信はまだ確立していない（linkMode 0、会話をしていないので当然）。

### 17.5 §16 の凍結との関係 — 分かったことと、まだ分からないこと

- **分かったこと：**
  - §16 の凍結は、2F そのものの欠陥ではない。**Continue で 2F に直接入ったときだけ起きる。** 1F から階段を歩いて正常に入れば、去るスクリプトは発火せず、移動・メニュー・描画とも正常。
  - リコの仮説（§16 の補足）は、この結果と整合する：Continue 復帰時の状態が「通信部屋から出た直後」と誤認され、去るスクリプトが走る。正常入場では 2F の入場状態が「1F から上がってきた普通の客」になるので、誤認が起きない。
  - リコの Windows での観測（2F の画面が真っ黒、ループ移動）も、同じ Continue 直入が原因だと説明できる。Windows でも 1F から階段で上がれば、同じように正常に入れるはず（Windows での確認はリコの担当）。
  - **2F 移動は、正常入場では解決した。** ただし、§15・§16 の「Continue 直入で 2F の移動が壊れる」という現象そのものは、原因が未特定のまま残る。注入・2F 移動・交換テストの三つは分けて残す（本 §17 の通り）。
- **まだ分からないこと（推測で断定しない）：**
  - なぜ Continue 直入で去るスクリプトが走るのか。シーン `$D965`=0 なのに走る理由は、§16 の時点から未特定のまま。案 C では回避できたが、原因は解明していない。
  - 1F の MapAttributes の h/w=16×16 が本物かどうか（§17.1）。階段ワープ (0,15) が実測で発火したので、JP の 1F が EN より縦に長いことは確実だが、正確なマップ寸法は未確認。
  - 1F ワープ直後のスクリプトモード 01（running FF）が何を意味するか。移動をブロックしないことは実測済みだが、意味は未特定。
  - (3,3) のブロックの正体（カウンターの延長か、仕切りか）。マップブロックデータは読んでいない。
  - 1F へのワープイン位置 (2,6) で移動できなかった理由。JP の 1F レイアウト（ナース (7,7)、出口・階段 y=15）から、カウンター付近の可能性が高いが、未確認。
- **案 B・案 A には進んでいない。** 去るスクリプトが再発しなかったので、案 B（スクリプトクリア＋オブジェクト再初期化）は不要だった。案 A（注入セーブの 2F 状態修正）も保留のまま。リコの指示通り、スクリプトが再発したら止めて原因を調べる、という条件は発動しなかった。

### 17.6 次のステップ（リコの判断待ち）

- **チェックポイントに到達した。ここから先はリコの判断。** 両プレイヤーとも受付嬢の正面 (5,3) に立ち、上を向いている。スクリプトはモード 00、シーン 0、linkMode 0。会話は試みていない。
- 会話を試みる場合の見通し（§17.2・§17.3 の検証結果から）：
  - Mystery Egg フラグは注入済みセーブで立っている（OPEN）ので、受付嬢は「ただいま ちょうせいちゅう です」とは言わず、交換の導入文に入るはず。
  - 図鑑未入手は、受付嬢のスクリプトがチェックしないので、会話のブロッカーにはならない。
  - ただし、これはスクリプトのデコードからの見通しであって、実際に会話を試したわけではない。会話の結果は、試してから記録する。
- 交換テストの次のステップ（会話→リンク確立→交換）は、リコがチェックポイントの状態を見て判断する。**この §17 では交換は試みていない。交換は成立していない。**
- 2F 移動の「Continue 直入で壊れる」という現象は、原因未特定のまま残る。案 C で回避できたが、解決したわけではない。注入・2F 移動・交換テストの三つは分けて残す。

### 17.7 証拠

- ログ：`~/workspace/.poke-trade/poke52_p1.log`・`poke52_p2.log`
- WRAM ダンプ：`~/workspace/.poke-trade/jp52_p1_2f_0.bin`・`jp52_p1_2f_1.bin`（2F 到着時）、`jp52_p1_ckpt_0.bin`・`jp52_p1_ckpt_1.bin`（チェックポイント時）。P2 も同様（`jp52_p2_2f_*`・`jp52_p2_ckpt_*`）。
- スクリーンショット：`~/workspace/.poke-trade/shots/jp52_p1_1f.png`・`jp52_p1_2f_arrive.png`・`jp52_p1_2f_menu.png`・`jp52_p1_checkpoint.png`、`shots/jp52_p2_1f.png`・`jp52_p2_2f_arrive.png`・`jp52_p2_2f_menu.png`・`jp52_p2_checkpoint.png`
- 作業セーブ：`~/workspace/.poke-trade/jp_planc_p1.sav`・`jp_planc_p2.sav`（原本・注入済みセーブは変更なし、md5 再確認済み）
- プローブ：`~/workspace/.poke-trade/probe_poke.c` フェーズ 52

---

## §18 会話の試行と交換の成立（2026-12-10、フェーズ 53・54）

### 18.0 結論

- **交換は成立した。** JP クリスタル同士の交換が、MusashiGB のリンクで初めて成立した。
  - P1（リコ）：チコリータ Lv5 を渡し、ヒノアラシ Lv7 を受け取った。パーティは [ピカチュウ Lv10、ヒノアラシ Lv7]。
  - P2（むさし）：ヒノアラシ Lv7 を渡し、チコリータ Lv5 を受け取った。パーティは [ワニノコ Lv12、チコリータ Lv5]。
  - 個体はそのまま入れ替わった（OT・レベル・EXP・わざ・ニックネームが元の個体と一致）。セーブして再ロードした後も同じパーティだった（フェーズ 54）。
- **4 段階すべて確認した。** (1) 会話が始まる、(2) 通信が確立する、(3) 交換画面に入る、(4) 交換が成立する。リコの段階分け（2026-12-10 13:46 JST）に従い、各段階のあとに状態を記録した。異常が出た段階では止めて状態を保存し、原因を調べてから次に進んだ。**案 B（スクリプトクリア＋オブジェクト再初期化）には進んでいない。**
- **2F 移動は未解決のまま。** 交換は案 C（1F 経由の正常遷移）で成立したのであって、Continue 直入で 2F が壊れる現象を直したわけではない。注入・2F 移動・交換テストの三つは分けて残す。

### 18.1 手順と段階分け

- リコの承認（2026-12-10 13:45 JST、「会話を試みる」）を受けて実施。段階分け（2026-12-10 13:46 JST）も守った。
- 段階：(1) 会話が始まるか、(2) 通信が確立するか、(3) 交換画面に入るか、(4) 交換が成立するか。各段階のあとにスクリーンショット・WRAM ダンプ・ログ・作業用セーブのコピーを保存した。異常が出たらそこで止め、次の段階へ進まなかった。
- 使ったセーブ：`~/workspace/.poke-trade/jp_planc_p1.sav`・`jp_planc_p2.sav`（§17 のチェックポイント用コピー）。**原本・注入済みセーブは変更していない。** 作業前後で md5 を確認した（下記 18.7）。
- 条件：通常速度のみ、64T スライスのロックステップ、早送りなし。時計コード HOLD。コアの変更なし。公開リポジトリの変更なし。WRAM 操作はハーネスの実行時のみ、確認済みの座標情報だけを使った。
- プローブ：`~/workspace/.poke-trade/probe_poke.c` フェーズ 53（交換、段階分け付き）、フェーズ 54（セーブ＆リロード確認）。
- フェーズ 53 は 6 回の試行を要した。試行 1〜5 は stage 3 または stage 4 で止まり、原因を特定してハーネスを修正してから再試行した。試行 6 で全段階が通った。各試行の証拠は `~/workspace/.poke-trade/attempt1/`〜`attempt6/` に保存した。

### 18.2 Stage 0：チェックポイントの再現

- §17 の案 C の手順を両プレイヤーで再実行した（自宅 Continue → 1F ワープ → 階段を歩いて 2F へ → 受付嬢の正面 (5,3) まで歩く）。
- 両方ともチェックポイントに到達した：map 20/1、(5,3)、上向き (04)、スクリプトモード 00、running 00、シーン `$D965`=0。去るスクリプトは再発しなかった。**STAGE 0 OK。**

### 18.3 Stage 1：受付嬢との会話

- 上向きのまま A を押した。会話ウィンドウが開いた。スクリーンショット `shots/jp53_p1_talk.png` には導入文の出だし「ポケモン つうしん クラ…」が写っている（「ただいま ちょうせいちゅう です」ではない）。
  - スクリプト：モード 01、running FF、実行位置 `$73F5`（yesorno、導入文の writetext の直後）。両方とも同じ。
  - 受付嬢は「ただいま ちょうせいちゅう です」とは言わなかった。Mystery Egg フラグが OPEN（§17）なので、交換の導入文に入った。スクリプトのデコード（§18.8）とも一致する。
  - 図鑑未入手はブロッカーにならなかった。受付嬢のスクリプトは図鑑をチェックしない（§17 の通り）。
- **STAGE 1 OK。会話が始まった。**

### 18.4 Stage 2：通信の確立

- 導入文を A で進め、「はい」を選んでセーブ（TryQuickSave）を済ませ、リンクを待った。
- +2010 フレームで `linkMode`（`$C2DC`）が両方とも 2 になった。`hSer` は P1=01、P2=02。シリアルバイトは P1→P2=1007、P2→P1=1219 まで流れた。
- **STAGE 2 OK。リンクが確立した。**

### 18.5 Stage 3：交換画面に入るまで（試行 1〜6）

- stage 3 は 6 回の試行を要した。いずれもゲーム側の進行は正しく、止まった原因はハーネスの扱いか、JP 固有の仕様の見落としだった。各試行のあと状態を保存し、原因を調べてから次に進んだ。

#### 試行 1：交換リストは出たが、検出が間に合わなかった（ハーネスのレース）

- ワープ（20/2）、コンソールへのテレポート（(3,4)／(6,4)）、コンソール A、パーティ交換（P2→P1=2170 バイト）まで進んだ。
- 交換リストが現れた瞬間、ループの定期 A 押し（2 回に 1 回）がリストに食われてサブメニュー（filter 13）を両方で開いてしまった。ループの終了条件（filter C1）を観測する前に 13 になってしまい、「TRADE MENU NOT REACHED」で止まった。
- ゲーム側は正常だった。証拠は `attempt1/` に保存した。

#### 試行 2：A を全部抜いたら、ワープしなくなった

- stage 3 のループから A 押しを全部抜いたところ、両方とも 20/1 に留まったまま 7200 フレーム動かなかった（linkMode=2 のまま）。
- 終了時の状態：スクリプトモード 01、running FF、実行位置 `$743E`、シーン 0。受付嬢スクリプトが waitbutton（PleaseComeIn のあと）で入力待ちだった。**ワープには A が必要**だった。
- 証拠は `attempt2/` に保存した。

#### 試行 3：P2（男の子）はワープしたが、P1（女の子）が止まった

- 「両方とも 20/1 にいてスクリプト実行中のときだけ A を押す」に修正した。P2 は +210 フレームで 20/2 へワープしたが、P1 は 20/1 の (4,1) で止まった。スクリプトはモード 01、実行位置 `$766C`。
- 原因：`Pokecenter2F_CheckGender`（$7652）の男女ルートの違い。P2（むさし、男の子）は男性ルート（移動だけでワープ）だが、P1（リコ、女の子）は女性ルートに入り、テキスト＋waitbutton が 3 回ある（OhPleaseWait／ChangeTheLook／LikeTheLook）。女性ルートの移動データ `$7832` は up・up・left で (5,3)→(4,1) になる。P1 は (4,1) で最初の waitbutton（$766B、実行位置は次の closetext $766C を指す）で待っていた。
- P2 がワープした途端に「両方とも 20/1」という条件が外れ、P1 への A 押しが止まってしまったのが、試行 3 の失敗の直接の原因。
- 証拠は `attempt3/` に保存した。

#### 試行 4：両方ワープしたが、filter が 0x91 だった

- 「20/1 にいてスクリプト実行中の側だけに A を押す」（片側ずつ）に修正した。両方とも 20/2 へワープし、コンソール A、パーティ交換（P2→P1=2169 バイト）まで進んだ。交換画面も出た（両方のパーティが表示され、「こうかんちゅう」の文字）。
- しかし filter は 0x91 のままだった。ループの終了条件（filter C1 または 13）には合わず、「TRADE MENU NOT REACHED」で止まった。
- 調べた結果、**JP の交換画面の filter は 0x91（PAD_A|PAD_RIGHT|PAD_DOWN）で、EN の 0xC1（PAD_A|PAD_UP|PAD_DOWN）ではない。** JP ROM には `ld a,$C1; ld [$CF9C],a` が存在しない。0x91 の設定はファイル `0x28801` にある（§18.8）。
- 証拠は `attempt4/` に保存した。スクリーンショット `shots/jp53_p1_list.png`・`jp53_p2_list.png`（試行 4 のものは `attempt4/` 内）に交換画面が写っている。

#### 試行 5：stage 3 は通ったが、stage 4 の照合で受け取りがまだだった

- 終了条件に filter 0x91 を加えた。stage 3 は +900 フレームで通った（filter 91／91、map 20/2）。**STAGE 3 OK。**
- stage 4：STEP1（filter 13／13、サブメニュー）、STEP2（filter 23／23、TRADE カーソル）、STEP4 確認（filter 03／03）まで進み、SWAP DETECTED（+30 フレーム、P1 mon0=25、P2 mon0=158）。
- しかし 600 フレームの settle 後の照合で、パーティ数が 1 のままだった（P1=[25,255]、P2=[158,255]）。与えたモンスターは消えたが、受け取るモンスターがまだパーティに入っていない。両画面とも真っ黒（交換アニメーションの途中）。
- 相手パーティのデータは WRAM に届いていた（P1 の WRAM `$D2AB` に [155,158]、P2 の WRAM `$D2A9` に [152,25]）。リンク転送は成功し、受け取りの追加だけがまだだった。
- 証拠は `attempt5/` に保存した。posttrade セーブ（`jp_crystal_p1_posttrade.sav`・`jp_crystal_p2_posttrade.sav`）はこの時点では交換前のパーティ（TryQuickSave 時点）だったため、試行 6 で上書きした。

#### 試行 6：全段階が通った

- SWAP DETECTED のあと、受け取り完了まで待つループに変えた（最大 7200 フレーム、A を押して交換テキストを進める。ただし交換画面（filter 0x91）には A を押さない）。
- **RECEIVE COMPLETE at +1830 フレーム：P1=[25,155]、P2=[158,152]。**

### 18.6 Stage 4：交換の成立と照合（試行 6）

- STEP1：A を押してサブメニュー（filter 13／13）。
- STEP2：RIGHT を押して TRADE カーソル（filter 23／23）。
- STEP3a：P1 だけ A、STEP3b：P2 だけ A。
- STEP4：確認（filter 03／03）まで待って、STEP4a：P1 だけ A、STEP4b：P2 だけ A。
- SWAP DETECTED（+30 フレーム）：P1 mon0=25（ピカチュウ）、P2 mon0=158（ワニノコ）。与えたモンスターが先に抜けた。
- RECEIVE COMPLETE（+1830 フレーム）：P1=[25,155]、P2=[158,152]。
- 照合（WRAM のパーティ構造体から）：
  - P1：count=2、species=[25, 155]。mon0 ピカチュウ Lv10（OT B186、EXP 1000、わざ [84,45]、HP 28/28）。mon1 ヒノアラシ Lv7（OT 4541、EXP 236、わざ [10,43]、HP 24/24、ニックネームはヒノアラシ）。**P2 が出したヒノアラシ（OT 4541、Lv7）と一致。**
  - P2：count=2、species=[158, 152]。mon0 ワニノコ Lv12（OT 4541、EXP 973、わざ [10,43]、HP 32/32）。mon1 チコリータ Lv5（OT B186、EXP 135、わざ [33,45]、HP 20/20、ニックネームはチコリータ）。**P1 が出したチコリータ（OT B186、Lv5）と一致。**
  - `VERIFY: species P1=[25,155] P2=[158,152] ok_species=1 ok_p1recv=1 ok_p2recv=1`
- **STAGE 4 OK。交換が成立した。**

### 18.7 セーブ＆リロード確認（フェーズ 54）と原本の保全

- 交換完了後の SRAM を `jp_crystal_p1_posttrade.sav`・`jp_crystal_p2_posttrade.sav`（各 65,584 バイト）として保存した。
- チェックサム：P1 は DC07（本体・バックアップとも一致）、P2 は DC10（本体・バックアップとも一致）。注入済みセーブの B2C4／B188 から変わっており、ゲームが交換後に再セーブしたことが分かる。
- フェーズ 54：posttrade セーブを新しいインスタンスに読み込み、Continue して WRAM のパーティを読み直した。
  - P1：count=2、[25, 155]。ピカチュウ Lv10（OT B186）、ヒノアラシ Lv7（OT 4541、EXP 236）。
  - P2：count=2、[158, 152]。ワニノコ Lv12（OT 4541）、チコリータ Lv5（OT B186、EXP 135）。
  - `RELOAD VERIFY: P1=[25,155] P2=[158,152] ok=1`
- **セーブして再ロードした後も、交換後のパーティがそのまま残っていることを確認した。**
- 原本・注入済みセーブは変更していない（全試行の前後で md5 を確認）：
  - `PM_CRYSTALRIKO.sav`：（省略）
  - `PM_CRYSTAL_Musashi.sav`：（省略）
  - `jp_crystal_p1.sav`：（省略）
  - `jp_crystal_p2.sav`：（省略）
  - `jp_planc_p1.sav`：（省略）
  - `jp_planc_p2.sav`：（省略）

### 18.8 新しく分かったこと（JP ROM のデコード）

- **受付嬢のスクリプト（bank $1D、$73eb）をデコードした。EN と同じ構造。** checkevent 31（Mystery Egg）→ opentext → writetext 導入文 → yesorno → SetBitsForLinkTradeRequest → writetext PleaseWait → WaitForLinkedFriend → writetext MustSaveGame → yesorno → TryQuickSave → writetext PleaseWait → CheckLinkTimeout_Receptionist → readmem wOtherPlayerLinkMode（JP は `$CF45`、EN は `$CF51`）→ CheckBothSelectedSameRoom → writetext PleaseComeIn → waitbutton（$743D）→ closetext → scall CheckGender（$7652）→ warpcheck → end。
  - JP の命令コード（EN と違うもの）：waitbutton=0x53（EN 0x54）、warpcheck=0x8D（EN 0x8E）、applymovement=0x68（EN 0x69）、applymovementlasttalked=0x69（EN 0x6A）、end=0x90（EN 0x91）。それ以外（checkevent=0x31、iffalse=0x08、iftrue=0x09、special=0x0F、scall=0x00、opentext=0x47、writetext=0x4C、yesorno=0x4E、readmem=0x19、ifequal=0x06、closetext=0x49、setscene=0x14、setmapscene=0x12）は EN と同じ。
  - デコーダ：`~/workspace/.poke-trade/decode_jp_script.py`・`decode_jp_script2.py`。
- **CheckGender（$7652）の男女ルート。** 男性ルート：受付嬢の移動 `$7818`（slow up・slow right・face down）＋プレイヤーの移動 `$782d`（up・up・left・up → ドア (4,0)）＋ end。女性ルート（$7660）：受付嬢の移動 `$7826`＋プレイヤーの移動 `$7832`（up・up・left → (4,1)）＋ opentext／writetext OhPleaseWait／waitbutton／closetext ＋ 受付嬢の移動＋向き変更 ＋ opentext／writetext ChangeTheLook／waitbutton／closetext ＋ 音・回転・パレット変更・スプライト更新 ＋ opentext／writetext LikeTheLook／waitbutton／closetext ＋ 1 歩上（(4,0) へ）＋ end。女性ルートはケーブルクラブ用の見た目変更が入るため waitbutton が 3 回ある。
- **トレードセンター（20/2）の MapEvents（ファイル 0x77d81）を ROM から抽出した。EN と同一。** ワープ (7,4)／(7,5) → (20,1) warp 2。bg イベント (4,4) RIGHT、(5,4) LEFT → コンソールスクリプト `$7D63`。CHRIS オブジェクト (3,4)（右向き）、(6,4)（左向き）。コンソール位置 (3,4)／(6,4) は JP 検証済み。抽出スクリプト：`~/workspace/.poke-trade/find_tradecenter.py`。
- **JP の交換画面の filter は 0x91。** `ld a,$91; ld [$CF9C],a` がファイル `0x28801` にある。EN の 0xC1（`ld a,$C1`）は JP ROM に存在しない。サブメニュー 0x13（ファイル `0x288a1`）、TRADE カーソル 0x23（ファイル `0x288e8`）、確認 0x03（ファイル `0x28b9b`）は EN と同じ値。
- **交換の受け取りは、与えるのより約 1800 フレーム遅れる。** 与えたモンスターが抜ける（count 2→1）のが先で、受け取ったモンスターが入る（count 1→2）のは交換アニメーション＋テキストの後。相手パーティのデータは WRAM の OT バッファ（P1 は `$D2AB`、P2 は `$D2A9`）に先に届いている。600 フレームの settle では足りず、1830 フレームで完了した。A を押して交換テキストを進める必要がある場合もある。

### 18.9 まだ分からないこと・未解決

- **2F 移動は未解決のまま。** Continue 直入で 2F が壊れる現象（§15・§16）の原因は未特定。今回の交換は案 C（1F 経由の正常遷移）で成立したのであって、2F 移動を直したわけではない。注入・2F 移動・交換テストの三つは分けて残す。
- 1F ワープ直後のスクリプトモード 01（running FF）が何を意味するか（§17 から未特定）。移動をブロックしないことは実測済み。
- 交換画面の filter が JP で 0x91、EN で 0xC1 と違う理由の詳細。JP の交換画面はカーソルが右列・下への移動だけを受け付ける（A・RIGHT・DOWN）が、EN は上・下を受け付ける。画面レイアウトの違いによるものと思われるが、ROM の該当箇所の突き合わせはしていない。
- 交換後の自動セーブの有無。posttrade セーブのチェックサムが変わった（B2C4／B188 → DC07／DC10）ので、ゲームが交換後に SRAM を書き換えたことは確実だが、それが交換完了時の自動セーブか、受け取り時の書き込みかは切り分けていない。

### 18.10 証拠

- ログ：`~/workspace/.poke-trade/poke53.log`（試行 6、成功した実行）、`~/workspace/.poke-trade/poke54.log`（セーブ＆リロード確認）。
- 試行ごとの証拠：`~/workspace/.poke-trade/attempt1/`〜`attempt6/`（各試行のログ・WRAM ダンプ・作業用セーブ・スクリーンショット）。
- WRAM ダンプ（試行 6、成功時）：`~/workspace/.poke-trade/jp53_p1_s0_0.bin`・`jp53_p1_s0_1.bin`（stage 0）〜 `jp53_p1_s4_0.bin`・`jp53_p1_s4_1.bin`（stage 4）。P2 も同様。
- 作業用セーブ（段階ごと）：`~/workspace/.poke-trade/jp53_p1_s0.sav`〜`jp53_p1_s4.sav`、`jp53_p2_s0.sav`〜`jp53_p2_s4.sav`。
- posttrade セーブ：`~/workspace/.poke-trade/jp_crystal_p1_posttrade.sav`・`jp_crystal_p2_posttrade.sav`（各 65,584 バイト、チェックサム P1 DC07・P2 DC10、本体・バックアップとも一致）。
- スクリーンショット：`~/workspace/.poke-trade/shots/jp53_p1_checkpoint.png`・`jp53_p1_talk.png`・`jp53_p1_waiting.png`・`jp53_p1_console.png`・`jp53_p1_list.png`・`jp53_p1_submenu.png`・`jp53_p1_trade.png`・`jp53_p1_confirm.png`・`jp53_p1_trading.png`・`jp53_p1_after_trade.png`、P2 も同様。
- プローブ：`~/workspace/.poke-trade/probe_poke.c` フェーズ 53・54。デコーダ：`~/workspace/.poke-trade/decode_jp_script.py`・`decode_jp_script2.py`・`find_tradecenter.py`。
- 原本・注入済みセーブは変更なし（md5 は §18.7 の通り）。
- Windows での手動交換の動画：[pokemon_trade_windows_2026-12-10.mp4](pokemon_trade_windows_2026-12-10.mp4)（交換後セーブを使った 2 回目の交換。ヒノアラシとワニノコを交換し、1P リコはピカチュウ＋ワニノコ、2P むさしはチコリータ＋ヒノアラシになった）
