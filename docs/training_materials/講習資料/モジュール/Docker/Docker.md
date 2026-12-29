# Docker で Altair Framework を動かす手順

PC に ROS 2 を直接インストールせずに、Windows 11 や Ubuntu のどちらでも同じ ROS 2 Lyrical Luth 環境でビルドと起動ができます。
以下は Windows 11 での手順です。

## Docker Desktop のインストール

* [Docker Desktop 公式サイト](https://www.docker.com/products/docker-desktop/) から Windows 版インストーラーをダウンロードして実行します。

![alt text](image.png)

![alt text](image-2.png)

* Configuration 画面はデフォルトの Per-user installation と WSL 2 のまま OK を押します。

![alt text](image-1.png)

* インストール後に Docker Desktop を起動し、規約画面で Accept を押します。

![alt text](image-3.png)

* ログイン画面が出たら Continue without signing in または Skip で進みます。

## Host networking を有効にする

初回のみ必要な設定です。

* Docker Desktop 左下のステータスが緑の Engine running になったことを確認します。

![alt text](image-4.png)

* 左メニューの歯車アイコンから Settings を開き、Network を選択します。
* Enable host networking をオンにし、右下の Apply & Restart Engine を押して再起動を待ちます。

![alt text](image-5.png)

## PowerShell で実行するコマンド

```powershell
# シェルスクリプトを LF のままクローンする
git clone -c core.autocrlf=false https://github.com/Altairu/altair_framework.git
cd altair_framework

# ビルドして仮想 CAN モードで起動する
docker compose up --build
```

初回はイメージ取得とビルドで 2 から 3 分かかります。
起動完了のログが表示されたら、ブラウザで `http://localhost:8000/` を開きます。

`docker-compose.yml` では `ROS_DOMAIN_ID` の既定値が `42` に設定されているため、LAN 上の既存 Humble 環境と通信が混線しません。必要に応じて環境変数 `ROS_DOMAIN_ID` で変更してください。

2 回目以降は `docker compose up` だけですぐ起動します。
コンテナを削除して片付けたいときは `docker compose down` を実行してください。

実機の Ethernet-CAN 基板に繋ぐ場合は、コンテナ内のシェルに入ってから `--eth` で起動します。

```powershell
docker compose run --rm altair-lyrical bash
# コンテナ内で実行
./run_standalone.sh --eth --ip 192.168.2.123 --port 5000
```
