# ようこそ、Sken 技術資料へ


この Wiki は、Skenで実施する各種講習資料や課題をひとまとめにして、効率的に学習できる環境を提供するために作成されました。


## コンテンツのご案内

### 機械班資料
* [SolidEdge](training_materials/機械班/SolidEdge1.md)  
  SolidEdgeのインストールから基本操作、ギヤ設計などに関する資料
    * [基本操作](training_materials/機械班/SE2.md)
    * [ギヤ設計](training_materials/機械班/SE_gear.md)
    * [SolidEdge 2025](training_materials/機械班/SE2025.md)
* [マシニングセンタ](training_materials/機械班/マシニングセンタ/NVX5060.md)  
  NVX5060の操作やMCデータの作り方に関する資料
    * [MCデータ / NCVC の作り方](training_materials/機械班/NCVC/MCデータ(NCVC)の作り方.md)
* [ベアリング講習](training_materials/機械班/ベアリング講習/bearing.md)  
  ベアリングの種類や荷重、選定手法と型番の読み方
* [伝達講習](training_materials/機械班/伝達講習/伝達.md)  
  動力伝達機構の基礎知識とタイミングベルトの設計
* [軸締結](training_materials/機械班/軸締結/軸締結.md)  
  軸と部品の締結手法の比較とノウハウ
* [歯車講習](training_materials/機械班/歯車講習/歯車.md)  
  歯車の諸元計算や減速比、バックラッシ等の設計ガイドライン
* [材料講習](training_materials/機械班/材料講習/材料.md)  
  ロボット製作に用いる金属や樹脂材料の特性と選定、たわみ計算
* [リンク講習](training_materials/機械班/リンク講習/リンク.md)  
  リンク機構の基礎理論と歩行機構などの実践的な設計手法
* [RoboMasterモーター](training_materials/機械班/RoboMasterモーター/RoboMasterモーター.md)  
  RoboMasterモーターの基本仕様と制御方法

### 電気班資料

#### Altair モジュールシステム
新モジュール使い方 [README](https://github.com/Altairu/Altair_module_system/blob/main/README.md)

* [モジュール事始め](training_materials/講習資料/モジュール/モジュール事始め.md)  
  Altair Module System の全体概要と各資料への案内
    * [システム全体概要](training_materials/講習資料/モジュール/01_システム全体概要.md)
    * [回路とハードウェア](training_materials/講習資料/モジュール/02_回路とハードウェア.md)
    * [ファームウェアと通信仕様](training_materials/講習資料/モジュール/03_ファームウェアと通信仕様.md)
    * [ROS2フレームワークとGUI](training_materials/講習資料/モジュール/04_ROS2フレームワークとGUI.md)
    * [Docker で Altair Framework](training_materials/講習資料/モジュール/Docker/Docker.md)
    * [モジュール使い方 / CubeIDE編](training_materials/講習資料/STM32CubeIDE/4/モジュール使い方.md)
    * [Altair_module_system_control 導入編](training_materials/講習資料/ROS%202/モジュール制御/Altair_module_system_control.md)
    * [altair_framework使い方 導入編](training_materials/講習資料/ROS%202/モジュール制御/altair_framework.md)
    * [altair_framework使い方 実践編](training_materials/講習資料/ROS%202/モジュール制御/altair_framework2.md)

* 新モジュール
    * [AltairMD V8](training_materials/講習資料/回路/新モジュール/AltairMD_V8/AltairMD_V8.md): モータドライバモジュール V8
    * [AltairMD V9](training_materials/講習資料/回路/新モジュール/AltairMD_V9/AltairMD_V9.md): モータドライバモジュール V9
    * [ALTAIR MDD V3](training_materials/講習資料/回路/新モジュール/ALTAIR_MDD_V3/ALTAIR_MDD_V3.md): モータドライバドライバ V3
    * [ALTAIR MDD V3.1](training_materials/講習資料/回路/新モジュール/ALTAIR_MDD_V3.1/ALTAIR_MDD_V3.1.md): モータドライバドライバ V3.1
    * [ALTAIR SERVO MODULE V6](training_materials/講習資料/回路/新モジュール/ALTAIR_SERVO_MODULE_V6/ALTAIR_SERVO_MODULE_V6.md): サーボモジュール V6
    * [ALTAIR SERVO MODULE V6.1](training_materials/講習資料/回路/新モジュール/ALTAIR_SERVO_MODULE_V6.1/ALTAIR_SERVO_MODULE_V6.1.md): サーボモジュール V6.1
    * [Altair Solenoid Valve V1](training_materials/講習資料/回路/新モジュール/Altair_solenoid_valve_V1/Altair_solenoid_valve_V1.md): 電磁弁モジュール V1
    * [Altair Solenoid Valve V1.1](training_materials/講習資料/回路/新モジュール/Altair_solenoid_valve_V1.1/Altair_solenoid_valve_V1.1.md): 電磁弁モジュール V1.1
    * [Altair PowerCircuit V2](training_materials/講習資料/回路/新モジュール/Altair_PowerCircuit_V2/Altair_PowerCircuit_V2.md): 電源回路モジュール V2

* 旧モジュール
    * [AltairMD V7](training_materials/講習資料/回路/旧モジュール/AltairMD_V7/AltairMD_V7.md): モータドライバモジュール V7
    * [ALTAIR MDD V2](training_materials/講習資料/回路/旧モジュール/ALTAIR_MDD_V2/ALTAIR_MDD_V2.md): モータドライバドライバ V2
    * [ALTAIR CAN SHIELD V1](training_materials/講習資料/回路/旧モジュール/ALTAIR_CAN_SHIELD%20_V1/ALTAIR_CAN_SHIELD%20_V1.md): CANシールド V1
    * [ALTAIR SERVO MODULE V5](training_materials/講習資料/回路/旧モジュール/ALTAIR_SERVO_MODULE_V5/ALTAIR_SERVO_MODULE_V5.md): サーボモジュール V5
    * [センサモジュール](training_materials/講習資料/回路/旧モジュール/センサモジュール/センサモジュール.md): センサモジュール
    * [電源モジュール](training_materials/講習資料/回路/旧モジュール/電源モジュール/電源モジュール.md): 電源モジュール
    * [電磁弁モジュール](training_materials/講習資料/回路/旧モジュール/電磁弁モジュール/電磁弁モジュール.md): 電磁弁モジュール

#### 回路設計講習
* [KiCad環境構築](training_materials/講習資料/回路/環境構築.md)
* [KiCad使い方 / 回路講習0](training_materials/講習資料/回路/回路講習0.md)
* [CNCによるプリント基板加工 (AltairCAM)](training_materials/講習資料/回路/切削/CNC切削1.md)
* [CNCによるプリント基板加工 (NCVC)](training_materials/講習資料/回路/切削/CNC切削1-1.md)
* [CNCによるプリント基板加工 切削編](training_materials/講習資料/回路/切削/CNC切削2.md)
* [回路講習1 スライド](training_materials/講習資料/回路/回路講習1スライド.md)
* [回路講習2 スライド](training_materials/講習資料/回路/回路講習2スライド.md)
* [回路講習3](training_materials/講習資料/回路/回路講習4.md)
* [回路講習4](training_materials/講習資料/回路/回路講習5.md)

#### ROS 2
* [ROS 2 事始め / 環境構築](training_materials/講習資料/ROS%202/ROS2_事始.md)  
  * [レガシー版 / Ubuntu 22.04 LTS + ROS 2 Humble](training_materials/講習資料/ROS%202/ROS2_事始_humble.md)
  ROS2 の環境構築や基礎からロボコン向けの実践資料まで
    * [ROS 2 講習1](training_materials/講習資料/ROS%202/ROS2_1.md) / [スライド](training_materials/講習資料/ROS%202/ROS2_1スライド.md)
    * [ROS 2 講習2](training_materials/講習資料/ROS%202/ROS2_2.md) / [スライド](training_materials/講習資料/ROS%202/ROS2_2スライド.md)
    * [ROS 2 講習3](training_materials/講習資料/ROS%202/ROS2_3.md) / [スライド](training_materials/講習資料/ROS%202/ROS2_3スライド.md)
    * [ROS 2 ロボコン1](training_materials/講習資料/ROS%202/ROS2_ロボコン1.md)
    * [ROS 2 ロボコン2](training_materials/講習資料/ROS%202/ROS2_ロボコン2.md)

#### Python 3
* [Python 3 事始め / 環境構築](training_materials/講習資料/python3/python3_事始.md)  
  Python プログラミングの基本操作から実践的なテクニック
    * [Python 3 講習1](training_materials/講習資料/python3/python3講習1.md)
    * [Python 3 講習2](training_materials/講習資料/python3/python3講習2.md)
    * [Python 3 講習3](training_materials/講習資料/python3/python3講習3.md)
    * [Python 3 講習4](training_materials/講習資料/python3/python3講習4.md)
    * [Python 3 講習5](training_materials/講習資料/python3/python3講習5.md)

#### マイコン
* [STM32CubeIDE](training_materials/講習資料/STM32CubeIDE/1/環境構築.md)  
  環境構築やライブラリの使い方、メカナム制御サンプルコードなど
    * [環境構築](training_materials/講習資料/STM32CubeIDE/1/環境構築.md)
    * [ライブラリ使い方](training_materials/講習資料/STM32CubeIDE/2/ライブラリ使い方.md)
    * [メカナム4輪サンプルコード](training_materials/講習資料/STM32CubeIDE/3/メカナム４輪サンプルコード.md)
    * [モジュール使い方](training_materials/講習資料/STM32CubeIDE/4/モジュール使い方.md)
* [PlatformIO](training_materials/講習資料/PlatformIO/PlatformIO環境構築/PlatformIOの環境構築.md)  
  環境構築やmbedの使い方、CANライブラリの使い方
    * [PlatformIO環境構築](training_materials/講習資料/PlatformIO/PlatformIO環境構築/PlatformIOの環境構築.md)
    * [mbed使い方](training_materials/講習資料/PlatformIO/mbed使い方/mbed使い方.md)
    * [ライブラリの使い方](training_materials/講習資料/PlatformIO/ライブラリ/ライブラリの使い方.md)
* [SW4STM32](training_materials/講習資料/マイコンSW/マイコン1.md)  
  SystemWorkbenchを使ったマイコン講習資料
    * [マイコン1](training_materials/講習資料/マイコンSW/マイコン1.md)
    * [マイコン2](training_materials/講習資料/マイコンSW/マイコン2.md)
    * [マイコン3](training_materials/講習資料/マイコンSW/マイコン3.md)
    * [マイコン4](training_materials/講習資料/マイコンSW/マイコン4.md)
* [ESP32](training_materials/講習資料/マイコンesp/マイコン1.md)  
  ESP32マイコンに関する開発資料
    * [ESP32 講習1](training_materials/講習資料/マイコンesp/マイコン1.md)
    * [ESP32 講習2](training_materials/講習資料/マイコンesp/マイコン2.md)
* [CH552](training_materials/講習資料/CH552/CH552_1.md)  
  CH552マイコンに関する開発資料
    * [CH552 講習1](training_materials/講習資料/CH552/CH552_1.md)
    * [CH552 講習2](training_materials/講習資料/CH552/CH552_2.md)

#### AIコーディング
* [バイブコーディング](training_materials/講習資料/AIコーディング/バイブコーディング.md)  
  AIを活用したプログラミング手法
* [Gemini](training_materials/講習資料/AIコーディング/Gemini.md)  
  Geminiを活用したコーディングとプロンプト手法
* [Google Antigravity](training_materials/講習資料/AIコーディング/Google%20Antigravity.md)  
  エージェント指向の開発プラットフォーム Google Antigravity の解説とルール設定

#### その他
* [1年体験入部](training_materials/講習資料/1年体験入部/S-ken体験入部制御班Lちか.md): 体験入部時に使用したLチカ資料
* [PID制御](training_materials/講習資料/pid/pid.md): PID制御に関する資料
* [Ubuntu](training_materials/講習資料/ubuntu/ubuntu1.md) / [スライド](training_materials/講習資料/ubuntu/ubuntu1スライド.md): Ubuntuの環境構築や基本操作に関する資料

> 参考: [qiita](https://qiita.com/_Altair_) の記事もチェックしてください。


#### 講習課題
* [Python 課題](training_materials/特訓課題/python.md) / [解答](training_materials/講習資料/code/python答え.md)  
  実践的なプログラミング課題とその詳細な解説
* [回路課題](training_materials/特訓課題/回路.md)  
  自身の理解度を確認できる回路設計に関する特訓課題

### 共通資料
* [wiki使い方](training_materials/共有/wiki_readme.md)  
  このWikiの編集や運用方法について
* [マークダウン書き方](training_materials/講習資料/マークダウン書き方.md)  
  マークダウンの基本的な書き方
* [ライセンス](training_materials/講習資料/ライセンス/ライセンススライド.md)  
  オープンソースやソフトウェアのライセンスについて
* [Github](training_materials/講習資料/github/github1.md)  
  Githubの使い方とチーム開発

### その他
* [管理者連絡先](my.md)  
  お問い合わせ先や管理者に関する情報


## サイトの利用方法
* ナビゲーションバー: サイト上部のメニューから各カテゴリの講習資料や課題にアクセスできます。
* 更新情報: ページ内の更新履歴で最新の講習資料や課題の変更点を確認できます。



## コントリビューションについて
皆さんからの資料の追加や修正、誤りの訂正などのフィードバックを歓迎しています。  
GitHub リポジトリ [Altairu/sken_training_materials](https://github.com/Altairu/sken_training_materials) にて、どなたでもコントリビューションが可能です。


## お問い合わせ
ご不明な点やご質問は、以下、または [こちら](https://x.com/Flying___eagle) の DM までお気軽にご連絡ください。

<script src="https://giscus.app/client.js"
        data-repo="Altairu/sken_training_materials"
        data-repo-id="R_kgDOOUfVlQ"
        data-category="General"
        data-category-id="DIC_kwDOOUfVlc4Co0Ge"
        data-mapping="pathname"
        data-strict="0"
        data-reactions-enabled="0"
        data-emit-metadata="0"
        data-input-position="bottom"
        data-theme="preferred_color_scheme"
        data-lang="ja"
        crossorigin="anonymous"
        async>
</script>

---

!!! danger "注意"
    ウェブサイトおよび SNS に記載している情報の正確性については責任を負いかねます。  
    本サイトは情報提供のみを目的としており、各自の責任でご利用ください。  
    また、筆者の所属する組織とは一切関係がありません。

??? Note
    著者:Altair