# Docker で Altair Framework（ROS 2 Lyrical Luth）を動かす手順

PC に ROS 2 を直接インストールせずに、Windows 11 / Ubuntu（22.04・26.04）のどちらでも同じ環境でビルド・起動できます。
以下はwindows11でのやり方です．

## Windows 11 

### 1. Docker Desktop のインストール

1. [Docker Desktop 公式サイト](https://www.docker.com/products/docker-desktop/) から Windows 版インストーラーをダウンロードして実行します。

![alt text](image.png)

![alt text](image-2.png)

2. Configuration 画面はデフォルトのまま（**Per-user installation (Recommended)** / **WSL 2**）で **OK** を押します。

![alt text](image-1.png)

3. インストール後に Docker Desktop を起動し、規約画面で **Accept** を押します（個人・学生・教育・非商用用途は無料）。

![alt text](image-3.png)

4. ログイン画面が出たら **Continue without signing in**（または **Skip**）で進みます。



### 2. Host networking を有効にする（初回のみ）

1. Docker Desktop 左下のステータスが緑（**Engine running**）になったことを確認します。

![alt text](image-4.png)

2. 左メニューの **Settings**（歯車アイコン）→ **Network** を開きます。

3. **Enable host networking** をオンにし、右下の **Apply & Restart Engine** を押して再起動を待ちます。

![alt text](image-5.png)


### PowerShell で実行するコマンド

```powershell
# 1. シェルスクリプトを LF のままクローン（CRLF変換によるエラー防止）
git clone -c core.autocrlf=false https://github.com/Altairu/altair_framework.git
cd altair_framework

# 2. ビルド＆仮想CANモード（--sim）で起動
docker compose up --build
```

初回はイメージ取得とビルドで 2〜3 分かかります。ログに Altair Web Controller が起動しました！ と表示されたら、ブラウザで以下を開きます。
2回目以降は `docker compose up` だけですぐ起動します。コンテナを削除して片付けたいときは `docker compose down` を実行してください。

実機（Ethernet-CAN）に繋ぐ場合は、以下のようにコンテナ内のシェルに入ってから `--eth` で起動します。

```powershell
docker compose run --rm altair-lyrical bash
# コンテナ内で:
./run_standalone.sh --eth --ip 192.168.2.123 --port 5000
```