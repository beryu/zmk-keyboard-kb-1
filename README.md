# kb-1 ZMK firmware

[kb-1](https://github.com/beryu/kb-1)用のZMKファームウェアです。現行の基板は左右を12極ケーブルで接続し、右側のSeeed Studio XIAO nRF52840 Plus 1個で全48キー（左26キー、右22キー）とPAW3222トラックボールを制御します。右側のUSB-Cから給電し、PCへのキー・ポインター入力はBluetoothで送信します。左側はコントローラーを持たない受動基板です。

XIAO nRF52840 Sense Plusではなく、XIAO nRF52840 Plusを使用してください。

## ファームウェア

GitHub Actionsの成果物には次のUF2が含まれます。

- `kb_1.uf2`: 右側のXIAO用。左右のキーとトラックボールを制御
- `settings_reset.uf2`: 右側XIAOのBluetooth設定をリセット

左側へ書き込むファームウェアはありません。

## 接続と書き込み

1. 電源を外した状態で、左右の基板を対応する12極ケーブルで接続します。現行基板のコネクターとケーブル仕様は[基板設計リポジトリ](https://github.com/beryu/torabo-tsuki-om/blob/master/pcb/ffsd-migration.md)を参照してください。
2. 右側XIAOのUSB-Cを電源に接続します。USBは給電とUF2書き込みに使用し、ZMKのUSBキーボード出力は無効です。
3. 書き込む場合は右側XIAOのリセットを素早く2回押してUF2ブートローダーに入り、マウントされたドライブへ`kb_1.uf2`をコピーします。
4. PCから`kb-1`にBluetooth接続します。ZMK StudioもBluetooth経由で使用できます。

キーマップは[keymap-editor](https://nickcoutsos.github.io/keymap-editor/)または[ZMK Studio](https://zmk.studio/)で編集できます。基板の変更に合わせて、右側の内側3段目のキーは配列から削除されています。Bluetoothペアリング解除の`BT_CLR`はレイヤー2の右上キーに配置しています。

## ビルド

`build.yaml`を使用してGitHub ActionsまたはZMK CLIでビルドします。ZMK v0.3でのボードターゲットは`seeeduino_xiao_ble`、シールドは`kb_1`です。ZMKとPAW3222ドライバは、再現可能なビルドのため`config/west.yml`でタグまたはコミットSHAへ固定しています。

### Bluetooth名を指定してビルドする

ワークフローを実行するにはリポジトリへの書き込み権限が必要です。権限がない場合は、ファームウェアリポジトリをフォークし、フォーク先でActionsを有効にします。

1. ファームウェアリポジトリの **Actions → Build named Komoro firmware → Run workflow** を開きます。
2. `keyboard_name` に `Komoro-1` などの名前を入力して実行します。名前はUTF-8で16バイトまでです。複数台に別々の名前を付ける場合は、台数分実行します。
3. 実行名でキーボード名を確認し、**Artifacts** の `firmware` をダウンロードします。展開した `kb_1.uf2` を、該当する本体の右側XIAOに書き込みます。

書き込み後も以前の名前が出る場合は、その本体に `settings_reset.uf2` を書き込んでから、同じ実行で取得した `kb_1.uf2` を書き込み直します。リセットすると本体のペアリング情報とZMK Studioで保存した変更が消えます。iPadでは以前の登録を解除してから、新しい名前でペアリングしてください。

## PCBとの対応

GPIO割り当ては[現行のKiCad回路図](https://github.com/beryu/torabo-tsuki-om)の右側XIAOから採っています。左右間は行・列・GNDを直接配線し、ZMKの無線分割機能は使用しません。D14/P0.09とD15/P0.10をNFCからGPIOへ切り替えています。

| 信号 | XIAO | nRF52840 GPIO |
| --- | --- | --- |
| LROW0 / LROW1 / LROW2 / LROW3 | D0 / D1 / D6 / D15 | P0.02 / P0.03 / P1.11 / P0.10 |
| RROW0 / RROW1 / RROW2 / RROW3 | D11 / D18 / D4 / D17 | P0.15 / P1.05 / P0.04 / P1.03 |
| COL0 / COL1 / COL2 / COL3 | D14 / D12 / D2 / D13 | P0.09 / P0.19 / P0.28 / P1.01 |
| COL4 / COL5 / COL6 | D3 / D19 / D5 | P0.29 / P1.07 / P0.05 |
| CS / SCLK / MOTION / SDIO | D7 / D8 / D9 / D10 | P1.12 / P1.13 / P1.14 / P1.15 |

現時点ではビルド検証までを対象としています。キー位置、左右ケーブルの導通、トラックボール、Bluetooth接続は実機で確認してください。

## Bluetooth再接続

`BT_SEL n`で未接続のプロファイルを選択すると、Bluetooth広告を停止・再開して再接続を促します。同じ番号の選び直しでも再開するため、Macの再起動後に再接続できない場合の復旧操作として使用できます。選択先が接続済みなら接続を維持し、ペアリング情報も消去しません。キーボード側に誤った接続中の状態が残っている場合には復旧できないことがあります。

この動作は`patches/zmk-ble-profile-advertising-restart.patch`をZMK v0.3へビルド時に適用します。再構成時には適用済みのパッチを検出し、ZMK更新により適用できなくなった場合はビルドを停止します。

## レイヤー表示LED

アプリケーション動作中は、XIAOの内蔵RGB LEDが有効なレイヤーに応じた色で常時点灯します。

| レイヤー | 色 | 点灯するチャンネル |
| --- | --- | --- |
| 0 | 緑 | 緑 |
| 1 | 黄 | 赤＋緑 |
| 2 | マゼンタ | 赤＋青 |

複数のレイヤーが有効な場合は、番号が最も大きいレイヤーの色を表示します。
レイヤーキーを離すと、残っている有効レイヤーの色へ戻ります。
3以上のレイヤーを追加した場合は緑を表示します。
GPIOの対応は赤がP0.26、緑がP0.30、青がP0.06です。
ZMK v0.3のボード定義では青と緑のラベルが逆ですが、実際の配線に合わせて制御します。

現行基板はUSB-C給電のみのため、給電を外すとLEDも消灯します。
USB列挙は不要で、LED制御のためにUSB HIDを有効にする必要はありません。
`settings_reset`ファームウェアにはLED制御を追加しません。

The LED is a power indicator and stays on independently of whether its added
load prevents power-bank shutdown. It does not guarantee that a power bank will keep its
output enabled. After flashing, verify the LED stays on and test both normal use
and an extended idle period with the intended power bank.
