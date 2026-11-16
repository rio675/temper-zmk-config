# Temper ZMK Config

This is my personal ZMK config for the [temper](https://github.com/raeedcho/temper).

Some notes about this config:
- Four main layers (default, numbers/symbols, navigation, and function)
- Default layer is Colemak DHm, but there's also a QWERTY layer that can be toggled on
- Navigation layer has vim-like arrow keys

![Temper Keymap](keymap_img/temper.svg)

## Bluetooth安定性の更新（2026-11-16）

ZMK v0.2.1から、調査時点の公式`main`コミット
[`4de313367288aad5aeaa1243890e40dc813f7008`](https://github.com/zmkfirmware/zmk/commit/4de313367288aad5aeaa1243890e40dc813f7008)へ更新した。
最新正式リリースは[v0.3.0](https://github.com/zmkfirmware/zmk/releases/tag/v0.3.0)だが、
その後に入った接続修正も取り込むため、開発版の特定コミットを採用している。
将来の変更が自動混入しないよう、ZMK本体・ビルドワークフロー・Zephyrを固定する。

### 取り込み内容と適用範囲

元リポジトリの[Temper設定](https://github.com/raeedcho/temper-zmk-config)と、
同じZMKの分割BLE実装・公式接続トラブルシュートを比較した。
元のTemper設定もv0.2.1であり、公式ZMKとZephyrの更新を依存関係ごと取り込む。
未マージPRや、他の基板・Bluetoothスタック専用のパッチは対象外とする。

| 内容 | 今回の適用 |
| --- | --- |
| [Zephyrのprepare pipeline overflow修正](https://github.com/zmkfirmware/zephyr/commit/10ba6d0cb38bc3d258775d27982f707599320085) | 分割キーボードの親機停止を修正する。Zephyrをこのコミットに固定する。 |
| [GATT discoveryの送信バッファ修正 #3216](https://github.com/zmkfirmware/zmk/pull/3216) | 新Zephyrで左右間のサービス探索に必要なATTバッファを確保する。公式既定値を使う。 |
| [入力転送のデッドロック修正 #3110](https://github.com/zmkfirmware/zmk/pull/3110) | 更新に含まれるが、対象はトラックボールなどのinput split。現在のキー専用Temperでの原因とは断定しない。 |
| [2Mbps PHY無効化・送信出力+8dBm](https://zmk.dev/docs/troubleshooting/connection-issues) | 左右とも既存の設定を維持する。今回新たに有効化した対策ではない。 |
| [ディープスリープ](https://zmk.dev/docs/config/power) | 共通設定を実際に読み込まれる`config/temper.conf`へ移し、明示的に無効にする。旧shield直下の共通confは今回のビルド経路では読まれないため、既存の症状がスリープ由来とは断定しない。有効時との比較では放置中の電池消費が増える。長期保管時は電源を切る。 |
| 接続間隔 | 左からホストへの希望値7.5〜15msを維持する。左右間は公式既定値7.5msを使う。実際のホスト接続間隔は相手側が決める。 |

Zephyr 4.1に合わせてビルド対象を`nice_nano@2.0.0//zmk`へ移行し、
重複していた旧`nice_nano.overlay`と`nice_nano_v2.overlay`を、実際に選択される
`nice_nano_nrf52840_zmk.overlay`へ統合する。
キー配列、hold-tapの判定値、nice!viewの構成は維持している。
`A`などの修飾兼用キーや親指キーには既存の250msのhold-tap判定があるため、
それらのキーだけで感じる遅延はBluetooth以外の原因として切り分ける。

### ビルドと書き込み

GitHub Actionsの`build firmware`は、左右と復旧用`temper_settings_reset.uf2`を生成する。
**通常の更新は左右の通常ファームウェアだけを書き込む。**
片側だけを新バージョンにせず、左右を同じビルドのファームウェアで更新して電源を入れ直す。
初回から設定リセットを行う必要はない。

左右が接続しない場合だけ、[公式の復旧手順](https://zmk.dev/docs/troubleshooting/connection-issues#reset-split-keyboard-procedure)を使う。
設定リセットは全Bluetoothペアリングと保存済み設定を消去する。

1. 左右の両方へ`temper_settings_reset.uf2`を書き込む。
2. 左へ左用、右へ右用の通常ファームウェアを再度書き込む。
3. 左右をほぼ同時に再起動する。
4. 接続先で既存の`temper`を削除して再ペアリングする。

ホスト1台だけ接続不良の場合は、全設定リセット前に、そのホストの登録削除と
キーボード側の該当プロファイルの`BT_CLR`を試す。
現行配列では左親指の`ESC`兼用キーを長押しして、`Q`位置で`BT_CLR`、
`F`位置でプロファイル0、`D`位置で1、`S`位置で2を選択できる。
`BT_CLR`は現在選択中のホスト情報を消すので、対象プロファイルを先に選ぶ。

### 実機での確認項目

ビルド成功だけでは電波環境やホスト依存の切断改善は保証できない。
実機の書き込み・長時間入力・切断頻度の測定は別途必要。

- USBを外した状態で、左のみ・右のみ・左右交互の連打と修飾キー同時押しを確認する。
- 15分以上無操作の後、最初の入力が欠落せず再接続待ちがないことを確認する。
- キーボードとホストの電源再投入、ホストのスリープ復帰、プロファイル切替を確認する。
- 同じ設置場所・同じホストで旧版と比較し、発生時刻、左右どちらの入力か、電池残量を記録する。
- 残る場合は、ホストOS・BTチップ・距離・2.4GHz干渉を切り分け、必要時のみUSBログを有効にする。
