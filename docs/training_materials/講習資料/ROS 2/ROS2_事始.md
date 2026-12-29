# Ubuntu 26.04 LTS での ROS 2 Lyrical Luth インストール手順

Ubuntu 26.04 LTS に ROS 2 Lyrical Luth をインストールする手順です。

Ubuntu 22.04 LTS と ROS 2 Humble を使いたい場合はレガシー版の [Ubuntu 22.04 LTS での ROS 2 Humble インストール手順](./ROS2_事始_humble.md) を参照してください。
PC に ROS 2 を直接インストールせずに試したい場合は [Docker で Altair Framework](../モジュール/Docker/Docker.md) を参照してください。

## 前提条件

* Ubuntu 26.04 LTS がインストールされていること
* 管理者権限の sudo が使えること

## インストール手順

### パッケージの更新

最初にシステムのパッケージを最新の状態へ更新します。

```bash
sudo apt update && sudo apt upgrade -y
```

### ロケールの設定

UTF-8 を扱えるようにロケールを設定します。

```bash
sudo apt update && sudo apt install -y locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
```

### Universe リポジトリの有効化

Ubuntu の universe リポジトリを有効にします。

```bash
sudo apt update
sudo apt install -y software-properties-common curl
sudo add-apt-repository -y universe
```

### ROS 2 apt リポジトリの追加

公式の `ros2-apt-source` パッケージを取得して導入します。署名鍵とリポジトリ設定が自動で追加されます。

```bash
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F'"' '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```

### ROS 2 Lyrical Luth と開発ツールのインストール

リポジトリ情報を更新し、ROS 2 Lyrical Luth と `ros-dev-tools` をインストールします。`ros-dev-tools` には `colcon` や `rosdep` が含まれています。

RViz2 やデモノードも含める場合は `ros-lyrical-desktop` を選びます。

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ros-lyrical-desktop ros-dev-tools
```

GUI が不要なロボット搭載 PC には `ros-lyrical-ros-base` でも構いません。

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ros-lyrical-ros-base ros-dev-tools
```

### 環境変数の設定

新しいターミナルを開くたびに ROS 2 が使えるよう、`~/.bashrc` へ追記して読み込みます。

```bash
echo "source /opt/ros/lyrical/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 動作確認

デモノードを実行して通信できるか確認します。

```bash
ros2 run demo_nodes_cpp talker
```

別のターミナルを開いてリスナーを実行します。

```bash
ros2 run demo_nodes_cpp listener
```

送信したメッセージがリスナー側へ表示されれば完了です。

??? Note
    著者:Altair
