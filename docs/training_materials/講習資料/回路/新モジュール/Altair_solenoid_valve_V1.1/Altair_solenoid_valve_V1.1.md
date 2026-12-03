# Altair_solenoid_valve_V1.1

![alt text](image.png)

[Altair_solenoid_valve_V1.1](https://github.com/Altairu/Altair_solenoid_valve_V1.1)

CANとリセットスイッチ部分を変更しました CANのICを代えて従来の1 Mbps通信だけでなく、最大8 MbpsまでのCAN FDに対応してる最新のものにしました MCP2562-E/SN or TJA1051T/3(TJA1441ATでも可)

* **メインMCU**: STM32F446
* **通信方式**: CAN1 (1 Mbps)
* **駆動ch数**: 最大12ch（GPIO独立制御）
* **主な用途**: エアシリンダや人工筋肉を動かすための電磁弁のON/OFF駆動

## 回路図

![alt text](image-4.png)

## 実態配線図

![alt text](image-3.png)

??? Note
    著者:Shion Noguchi