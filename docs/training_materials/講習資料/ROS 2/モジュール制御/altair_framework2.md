# altair_framework の使い方 実践編

導入編で altair_framework を自分の環境へ持ってきて起動できる状態になったら、ここからはモジュール設定や動作プログラムの作成に進みます。

## モジュール登録とプロファイル管理

モジュール構成と制御周期の正本は `altair_core/config/modules_config.json` です。
初期の制御通信周期 `control_rate_hz` は 200Hz です。

```json
{
  "control_rate_hz": 200,
  "modules": [
    {
      "name": "MDD1",
      "type": "mdd",
      "base_id": "1",
      "description": "走行用4chモータドライバ",
      "parameters": {
        "m1": { "p": 10, "i": 0, "d": 0, "diameter": 100, "direction": 1, "mode": 1, "max_pwm": 99 }
      }
    }
  ]
}
```

* MDD v2 では `base_id` に Node ID の `"1"` や `"2"` を指定します。
* Servo の初期 Base CAN ID は `0x100`、Solenoid の初期 Base CAN ID は `0x300`、RoboMaster の初期モーター ID は `1` です。
* Ethernet-CAN 利用時は各モジュールごとに `can_channel` を `can1` / `can2` / `both` から指定できます。
* WebUI の Profiles タブから、`profiles/` 内の JSON プロファイルをワンクリックで切り替えたりエクスポートやインポートができます。

## WebUI と軽量 CLI UI での動作確認

Dashboard 画面で各モジュールのモードや PID ゲインを確認し、パラメータを送信して制御を開始します。

* MDD v2 では運転中でも PID ゲインや制御モードを変更できます。
* チャンネル別および全軸のエンコーダリセット、PID リセット、待機停止を WebUI から実行できます。
* 制御通信周期は 100 / 200 / 500 / 1000Hz から切り替え可能です。初期値は 200Hz です。

軽量 CLI UI を使う場合の主なキー操作は以下の通りです。

* `m` / `Tab`: スクリプト一覧とモジュール管理モードの切替
* `p`: パラメータ送信と制御開始
* `b`: `blockly_behavior.py` の実行
* `Enter` / `r`: 選択したスクリプトの実行 / モジュール管理モードではパラメータ編集
* `n` / `d`: モジュール管理モードで新規登録 / 削除
* `x`: 実行中スクリプトの停止
* `e` / `Space`: 非常停止
* `f`: 通信周期切替
* `a`: Auto Send Params 切替
* `c`: CAN チャンネル切替

## Python 動作プログラムの作成

`user_behaviors/template_behavior.py` をコピーして `user_behaviors/` 内に新しい `.py` ファイルを作成すると、WebUI の Programs タブへ自動で表示されます。

```python
from altair_core.base_behavior import AltairBehavior


class MyBehavior(AltairBehavior):
    def on_init(self):
        self.mdd = self.get_module("MDD1")
        self.set_state("APPROACH")

    def loop(self):
        fb = self.mdd.get_feedback()

        if self.state == "APPROACH":
            # 足回り速度を指定して前進する
            self.set_chassis_velocity(0.0, 400.0, 0.0)
            # リミットスイッチ 1 が押されるか 3 秒経過したら停止する
            if fb.limit_switches[0] or self.elapsed_in_state() >= 3.0:
                self.stop_chassis()
                self.set_state("WAIT")

        elif self.state == "WAIT":
            if self.elapsed_in_state() >= 1.0:
                self.set_state("DONE")
```

* `set_state` と `elapsed_in_state` でノンブロッキングなステートマシンを書けます。
* `start_timer` / `get_timer` / `timer_elapsed` による名前付きタイマーも使えます。
* ゲームパッド入力は `self.gamepad` からボタン押下回数カウント、長押し、同時押し、トグル、カーブ付きスティック軸などを取得できます。

## Blockly による自動制御

WebUI の Automation タブでは Google Blockly でブロックを組み合わせて Python コードを生成し、そのまま実行できます。

* 制御周期の初期値は 200Hz です。
* 差動二輪 / メカナム / 3 輪オムニ / 4 輪オムニの運動学制御ブロックが使えます。
* MDD v2 のリセットやモード変更や PID 変更ブロック、コントローラー拡張ブロック、シーケンスとタイマーのブロック、RoboMaster 制御ブロックに対応しています。

## 外部 ROS 2 ノード連携と独自モジュール追加

外部の自己位置推定ノードや自律移動ノードから以下のトピックへ接続できます。

| トピック名 | メッセージ型 | 用途 |
| --- | --- | --- |
| `/altair/cmd_vel` | `geometry_msgs/msg/Twist` | 足回り速度指令 / 0.5 秒間途絶えると自動停止 |
| `/altair/emergency_stop` | `std_msgs/msg/Bool` | `data: true` で全 MDD 出力を 0 に固定 |
| `/altair/joy` | `sensor_msgs/msg/Joy` | WebUI に接続されたゲームパッド入力 |
| `/altair/<mdd_name>/feedback` | `altair_interfaces/msg/MddFeedback` | エンコーダ角度 / 速度 / リミットスイッチ / 現在モード |
| `/altair/<mdd_name>/cmd` | `altair_interfaces/msg/MddCommand` | 指定 MDD の 4ch 目標値指令 |

独自の CAN マイコン基板を追加したい場合は、`altair_core/altair_core/modules/` に `<名前>_module.py` を 1 ファイル追加し、`@register_module("<type>")` を付けたプラグインクラスを定義すると自動で認識されます。`module_manager.py` 本体を書き換える必要はありません。

??? Note
    著者:Altair
