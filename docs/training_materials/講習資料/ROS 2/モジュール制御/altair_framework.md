# altair_framework の使い方 導入編

altair_framework を自分の環境へ導入して起動するまでの手順です。
導入後の設定やプログラム作成は [altair_framework 使い方 実践編](./altair_framework2.md) を参照してください。

## GitHub 上で Fork とリネームをする

ブラウザで元のリポジトリのページを開きます。

[https://github.com/Altairu/altair_framework](https://github.com/Altairu/altair_framework)

![alt text](image.png)

画面右上にある Fork ボタンをクリックします。

![alt text](image-2.png)

Create a new fork の設定画面が開くので、以下のように設定します。

* Owner は SkenHub もしくは自分のアカウントを選択します。
* Repository name は好きな新しいリポジトリ名に書き換えます。たとえば `2026_HaruROBO1_altair_framework` のようにします。
* Copy the main branch only は他のブランチが不要ならチェックを入れたままで問題ありません。

![alt text](image-4.png)

緑色の Create fork ボタンを押すと、新しい名前のリポジトリが作成されます。

![alt text](image-5.png)

!!! info "名前変更について"
    Fork したあとに名前を変えたくなった場合でも、自分のリポジトリの Settings タブからいつでも変更できます。

## ローカルにクローンして開発を始める

自分の新しいリポジトリのページで、緑色の Code ボタンから URL をコピーします。

![alt text](image-8.png)

!!! warning
    SSH 設定していない場合は HTTPS でもクローンできます。以下では SSH を使用した例を示します。
    ![alt text](image-9.png)

??? tip "GitHub の SSH 設定について"
    GitHub で SSH 設定しておくと便利なので済ませておきましょう。
    [GitHub の SSH 設定について](https://qiita.com/ikura_ooo/items/12a6f474b1b80122212d)

### ターミナルを使う場合

ターミナルでクローンします。

```bash
git clone https://github.com/自分のID/新しいリポジトリ名.git
cd 新しいリポジトリ名
```

先ほどの例なら以下のようになります。

```bash
git clone git@github.com:SkenHub/2026_HaruROBO1_altair_framework.git
cd 2026_HaruROBO1_altair_framework
```

![alt text](image-10.png)

あとはコードを編集して commit し、`git push origin main` を実行します。Push 先は自分の Fork リポジトリになっているため、元のリポジトリが書き換わることはありません。

### VS Code など GUI を使う場合

VS Code を開き、左側のメニューからソース管理アイコンをクリックし、リポジトリのクローンを選択します。

![alt text](image-11.png)

検索窓に自分の GitHub アカウントのリポジトリ一覧が出るので、先ほど Fork して名前を変えたリポジトリを選択します。一覧に出ない場合はブラウザから URL をコピーして貼り付けます。

![alt text](image-12.png)

![alt text](image-13.png)

![alt text](image-14.png)

保存先フォルダを選択するとダウンロードが始まり、完了後に表示される Open を押せば準備完了です。

![alt text](image-15.png)

![alt text](image-16.png)

![alt text](image-17.png)

![alt text](image-18.png)

![alt text](image-19.png)

## 依存パッケージの導入とビルド

![alt text](image-20.png)

本パッケージは以下の環境で両対応しています。

* ROS 2 Lyrical Luth / Ubuntu 26.04 LTS 推奨
* ROS 2 Humble / Ubuntu 22.04 LTS 両対応

PC に ROS 2 を直接インストールせずに試したい場合は [Docker で Altair Framework](../../モジュール/Docker/Docker.md) を参照してください。

### 依存パッケージのインストール

Ubuntu 26.04 環境では PEP 668 によりシステム Python への直接 `pip install` が制限されるため、`apt` からの導入を推奨します。

```bash
sudo apt update
sudo apt install ros-${ROS_DISTRO}-can-msgs python3-colcon-common-extensions \
  python3-fastapi python3-uvicorn python3-pydantic python3-websockets
```

### リポジトリのビルド

ワークスペースのトップでビルドスクリプトを実行します。

```bash
chmod +x build.sh run_standalone.sh run_cli.sh run_nuc.sh run_operator.sh run_rviz.sh
chmod +x altair_can_bridge/scripts/setup_slcan.sh

# ビルドの実行
./build.sh

# キャッシュをクリーンして再ビルドする場合
./build.sh --clean
```

## 起動と運用コマンド

### 実機レスのシミュレータモード

手元に Ethernet-CAN 基板や実機がなくても、仮想 CAN マイコンと足回り運動学エミュレータで全機能をテストできます。

```bash
./run_standalone.sh --sim
```

別ターミナルで `./run_rviz.sh` を実行すると、RViz2 上で `/odom` と `/tf` の 3D 可視化も確認できます。

### PC 1 台運用

制御ループと通信をロボット内部で完結させるため、ロボコン会場での無線トラブルに最も強い構成です。

```mermaid
flowchart LR
    Browser["ブラウザ / スマホまたは PC"] <-->|"WiFi"| RobotPC["ロボット搭載 PC"]
    RobotPC <-->|"有線 LAN / TCP"| Board["Ethernet-CAN 基板"]
    Board <-->|"CAN バス"| CAN["CAN モジュール群"]
```

```bash
# Ethernet-CAN を使用する場合 / デフォルト 192.168.2.123:5000
./run_standalone.sh

# 従来の USB-to-CAN を使用する場合 / 非推奨
./run_standalone.sh --usb
```

起動後、同一 WiFi ネットワーク内の PC やスマートフォンのブラウザから `http://<ロボットPCのIPアドレス>:8000/` にアクセスします。

![alt text](image-22.png)

スマートフォンやタブレットでも問題なく開けます。

!!! warning
    PC 側の有線 LAN の IP アドレスは手動で設定する必要があります。
    マイコンの IP アドレスが `192.168.2.123` でネットマスクが `255.255.255.0` の場合、PC 側の IP アドレスはネットワーク部の `192.168.2` を揃え、最後の数字を `123` 以外の値に設定します。たとえば `192.168.2.100` にします。
    ネットマスクは `255.255.255.0` です。
    マイコンと PC を LAN ケーブルで 1 対 1 で直結している場合、ゲートウェイは空欄のままで問題ありません。ネットワーク内にルーターがある場合はその IP アドレスを入力します。

    ![alt text](image-23.png)

### PC 2 台運用

ロボット側の NUC と操縦者 PC を分ける場合は以下のように起動します。

```bash
# ロボット側 NUC
./run_nuc.sh          # Ethernet-CAN
./run_nuc.sh --sim    # 仮想 CAN シミュレータ
./run_nuc.sh --usb    # USB-to-CAN

# 操縦者 PC
./run_operator.sh
```

### 軽量 CLI UI 運用

Web サーバーを起動せず、ターミナルだけでパラメータ送信やスクリプト起動停止や非常停止を行えます。

```bash
./run_cli.sh           # Ethernet-CAN と軽量 CLI UI を起動
./run_cli.sh --sim     # シミュレータモードで起動
./run_cli.sh --attach  # 起動済みのノードへ接続
```

## その他ドキュメントについて

README や GitHub wiki にも詳細な解説が載っています。

![alt text](image-6.png)

![alt text](image-1.png)

* [altair_framework wiki](https://github.com/Altairu/altair_framework/wiki)

??? Note
    著者:Altair
