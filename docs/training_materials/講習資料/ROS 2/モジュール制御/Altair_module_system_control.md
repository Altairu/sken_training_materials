# Altair_module_system_control

[https://github.com/Altairu/Altair_module_system_control](https://github.com/Altairu/Altair_module_system_control)

Altair Module System の各モジュールを Windows 11 上の軽量ネイティブアプリとして制御するための統合制御システムです。
Node.js や npm や ROS 2 環境を必要とせず、Rust と Tauri v2 でビルドされた単一の実行ファイル `altair_module_system_control.exe` で動作します。
最新の PC 版は v3.0.5 です。Ethernet-CAN 変換基板と USB-to-CAN アダプタによる 100 / 200 / 500 / 1000Hz の可変周期制御や、Blockly と Python による自動制御プログラムの実行に対応しています。

## 特徴

* Rust と Tauri v2 による構成のため、npm や Node.js が不要で Windows 11 標準の WebView2 上で動作します。
* `self_update` による GitHub Releases 連携を内蔵しており、アプリ起動時に新バージョンを確認してワンクリックで自己更新できます。
* Ethernet-CAN 基板と USB-to-CAN の両方に対応し、GUI 上で切り替えと接続ができます。Ethernet-CAN 利用時は全体の送信チャンネルだけでなくモジュールごとに CAN1 / CAN2 / 両方 を個別に指定できます。
* MDD v2 / サーボ / 電磁弁 に加えて、DJI RoboMaster モーターの M3508 P19 / M2006 P36 / GM6020 と、RobStride モーターの RS00 から RS06 に対応しています。
* モジュール構成を JSON プロファイルとして保存や切り替えやインポートやエクスポートが可能です。
* Google Blockly から Python コードを自動生成し、足回り運動学ブロックやコントローラー拡張ブロックやシーケンスとタイマーのブロックや MDD v2 操作ブロックを含む動作プログラムをそのまま実行できます。制御周期は 100 / 200 / 500 / 1000Hz から選択でき、Blockly の初期周期は 200Hz です。
* PS3 や PS5 コントローラーを含むゲームパッド入力に対応しています。

## システム構成

```mermaid
flowchart LR
    UI["Tauri v2 Window / WebView2"] <-->|"HTTP REST / WebSocket"| Server["Rust Backend / axum + tokio"]
    Behavior["Python Behavior Process"] <-->|"WebSocket"| Server
    Server <-->|"self_update"| GH["GitHub Releases"]
    Server -->|"100-1000Hz Control Loop"| MM["Rust Module Manager"]
    MM <-->|"TCP 20B TX / 60B RX"| EthBridge["Rust Ethernet-CAN Bridge"]
    MM <-->|"Serial slcan"| UsbBridge["Rust USB-CAN Bridge"]
    EthBridge <-->|"192.168.2.123:5000"| Board["LANtoCAN Board"]
    UsbBridge <-->|"USB Serial"| Slcan["USB-to-CAN Adapter"]
```

## インストール方法

初めて利用する場合は Windows 向けのインストーラーを使います。

* GitHub Releases の最新リリースから `altair_module_system_control_setup.exe` をダウンロードします。
* ダウンロードしたインストーラーを実行します。管理者権限は不要で、ウィザードに従って進めるだけでインストールが完了します。
* デスクトップまたはスタートメニューに作成された `Altair_module_system_control` のショートカットから起動できます。
* アプリの更新は起動時に自動確認され、画面上のボタンから最新バージョンへそのまま更新できます。

![alt text](image-24.png)

`altair_module_system_control_setup.exe` を起動します。

![alt text](image-25.png)

![alt text](image-26.png)

## 起動とビルド方法

ビルド済みの実行ファイルを直接起動する場合は、プロジェクトルートにある実行ファイルを実行します。

```powershell
.\altair_module_system_control.exe
```

ウィンドウを開かずにバックグラウンドの Web サーバーとして起動する場合は `--server` オプションを付けます。

```powershell
.\altair_module_system_control.exe --server
```

ソースコードからリリースビルドを行う場合は以下のコマンドを実行します。

```powershell
cargo build --release
```

## GitHub Actions による自動ビルドと自動アップデート

* `v3.0.5` のようなタグをプッシュするか、GitHub Actions の画面から手動実行の `workflow_dispatch` を行うと `.github/workflows/release.yml` が起動します。
* GitHub Actions 上で `Cargo.toml` と `tauri.conf.json` のバージョン同期、`cargo build --release` による Windows 用 `.exe` のビルド、GitHub Releases への公開までが自動で実行されます。
* アプリ起動時には `self_update` が GitHub リポジトリ `Altairu/Altair_module_system_control` の Releases を確認します。新しいバージョンが公開されている場合は左メニュー下部に更新ボタンが表示され、クリックすると最新バイナリをダウンロードして自己更新します。

## 使い方

### Ethernet-CAN 基板での接続

* PC の有線 LAN アダプタに固定 IP アドレスとして `192.168.2.100`、サブネットマスクとして `255.255.255.0` を設定します。
* 画面左側の Connection パネルで Ethernet タブを選択します。
* IP アドレスに `192.168.2.123`、ポート番号に `5000` が入力されていることを確認し、Connect ボタンを押します。

以下は設定例です。

![alt text](image-27.png)

### USB-to-CAN での接続

* 画面左側の Connection パネルで USB タブを選択します。
* 自動探索にチェックを入れるか、COM ポートを選択して Connect ボタンを押します。

### モジュールの追加と CAN チャンネル設定

* Dashboard 画面で Add Module を押すと、種別ごとに次の初期値が入力されます。
  * MDD: 名前 `MDD1` / Node ID `1` / 29bit 拡張 ID `0x1E01xxxx`
  * Servo: 名前 `Servo1` / Base CAN ID `0x100`
  * Solenoid Valve: 名前 `SV1` / Base CAN ID `0x300`
  * RoboMaster: 名前 `RM1` / モーター ID `1`
* Ethernet-CAN 接続時は、左パネルの全体 CAN チャンネル設定に加えて、各モジュール設定で全体設定に従う / CAN1 / CAN2 / 両方 を個別に選択できます。

### MDD v2 の操作

* 制御モードは PWM / 速度 / 角度 の 3 種類から選択でき、最大 PWM も指定できます。
* 運転中でも PID ゲインや制御モードを即時反映できます。
* チャンネル別および全軸のエンコーダリセット、PID リセット、同時リセット、待機停止ボタンを GUI から直接操作できます。

### RoboMaster モーター制御

* M3508 P19 / M2006 P36 / GM6020 に対応しており、同じ送信 CAN ID に属する複数モーターの指令値は自動で 8 バイトフレームに集約されます。
  * M3508 / M2006 はモーター ID 1 から 4 が `0x200`、ID 5 から 8 が `0x1FF` で電流指令を送信し、`0x201` から `0x208` で受信します。
  * GM6020 はモーター ID 1 から 4 が `0x1FF`、ID 5 から 7 が `0x2FF` で電圧指令を送信し、`0x205` から `0x20B` で受信します。
* 制御モードは `current` / `voltage` / `speed_pid` / `position_pid` の 4 種類を選択できます。PID ゲインの初期値は P のみ有効で、I と D は `0.0` です。
* Python や Blockly からは `RobomasClient` の `set_target` / `set_current` / `set_voltage` / `set_speed` / `set_position` / `reset_zero` / `stop` / `get_feedback` を利用できます。

### RobStride モーター制御

* RS00 から RS06 に対応しており、29bit 拡張 CAN フレームの 1Mbps で制御します。モーター ID は 1 から 127 で、`1` や `0x7F` 形式で指定できます。
* 制御モードは `speed` / `position` / `current` / `mit` の 4 種類を選択できます。
* 起動時はパラメータ書き込みと有効化を送信し、停止時は電流指令に 0 を送ったあと停止フレームを送信します。
* Python や Blockly からは `RobStrideClient` の `set_target` / `set_speed` / `set_position` / `set_current` / `set_mit` / `reset_zero` / `stop` / `get_feedback` を利用できます。

### モジュールの制御開始

* Dashboard 画面で各モジュールの制御モードや PID ゲインを設定します。
* 左パネルの Send Params & Start ボタンを押すと、各モジュールへパラメータと制御モードが送信され、制御ループが開始されます。
* 各モジュールカード上部の UI 操作送信トグルを ON にすると、スライダーやボタンの操作がリアルタイムにハードウェアへ送信されます。

## モバイル版 Android アプリ

`Altair_module_system_control_mobile` ディレクトリに、Android 8.0 以上向けのネイティブアプリ Beta 版を収録しています。バージョンは PC 版とは別に管理されています。

* Wi-Fi ルーター経由と USB Type-C イーサネットアダプター経由での接続に対応しています。
* リアルタイム CAN バスモニターと任意フレーム単発送信を備えています。
* MDD / Servo 6ch / Solenoid 12ch の簡易テストとプリセット保存を行えます。
* GitHub Releases の `.apk` アセットを利用したアプリ内アップデート確認とインストールに対応しています。
