# ROS 2 フレームワークと GUI

Altair Module System を PC から制御するためのツールは、用途に応じて 3 種類から選べます。

## 制御ツールの比較

| ツール | 環境 | 主な用途 | 特徴 |
| --- | --- | --- | --- |
| altair_framework | ROS 2 Lyrical Luth / Humble | 自律制御や外部ノード連携 | プラグイン拡張 / シミュレータ / WebUI / 軽量 CLI UI / Blockly 対応 |
| Altair_module_system_control | Windows 11 / Android Beta | ROS 2 不要の単体制御 | 単一実行ファイルで動作 / 自動更新 / Blockly / RoboMaster / RobStride 対応 |
| Python 個別 / 統合 GUI | Ubuntu / Windows | 単体モジュールの動作テスト | `Altair_module_system` 同梱の軽量スクリプト |

## 各ツールの詳細資料とリポジトリ

* altair_framework リポジトリ: [altair_framework](https://github.com/Altairu/altair_framework)
* altair_framework 導入編: [altair_framework 使い方 導入編](../ROS 2/モジュール制御/altair_framework.md)
* altair_framework 実践編: [altair_framework 使い方 実践編](../ROS 2/モジュール制御/altair_framework2.md)
* Docker で動かす場合: [Docker で Altair Framework](./Docker/Docker.md)
* Altair_module_system_control リポジトリ: [Altair_module_system_control](https://github.com/Altairu/Altair_module_system_control)
* Altair_module_system_control 導入編: [Altair_module_system_control 導入編](../ROS 2/モジュール制御/Altair_module_system_control.md)
* Python GUI とマイコン書き込み: [モジュール使い方 / CubeIDE 編](../STM32CubeIDE/4/モジュール使い方.md)

??? Note
    著者:Altair
