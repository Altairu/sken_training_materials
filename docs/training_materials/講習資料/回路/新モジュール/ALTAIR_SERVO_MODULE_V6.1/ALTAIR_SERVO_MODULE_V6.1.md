# ALTAIR_SERVO_MODULE_V6.1
[ALTAIR_SERVO_MODULE_V6.1](https://github.com/Altairu/ALTAIR_SERVO_MODULE_V6.1)

CANとリセットスイッチ部分を変更しました CANのICを代えて従来の1 Mbps通信だけでなく、最大8 MbpsまでのCAN FDに対応してる最新のものにしました MCP2562-E/SN or TJA1051T/3(TJA1441ATでも可)

> servo

 * A6
 * A7
 * A8
 * A9
 * B8
 * B9

> Serial

* tx:A2  rx:A3  SERIAL2 
* tx:B10  rx:C5  SERIAL3

> CAN

* tx:A12  rx:A11  CAN1
* tx:B13  rx:B12  CAN2

## 回路図
![alt text](image-2.png)

## 実態配線図
![alt text](image-3.png)

??? Note
    著者:Shion Noguchi