# Bluetti Bluetooth Protocol V2

These tables contains the currently known adresses, type, name and data length in bytes of the protocol. It also contains information about which Powerstation supports this field.



## Devices

These devices currently use the V2 Protocol:

- EP600

- AC60



## Readable Fields

| Address | Length | Type   | Name                             |     |     |     |     |
| ------- | ------ | ------ | -------------------------------- | --- | --- | --- | --- |
| 102     | 1      | uint   | SoC                              |     |     |     |     |
| 110     | 6      | string | Device                           |     |     |     |     |
| 116     | 4      | int    | Serial                           |     |     |     |     |
| 1101    | 6      | string | Device                           |     |     |     |     |
| 1107    | 4      | int    | Serial                           |     |     |     |     |
| 2022    | 1      | uint   | SoC start                        |     |     |     |     |
| 2023    | 1      | uint   | SoC end                          |     |     |     |     |
| 2213    | 1      | uint   | AC in max power                  |     |     |     |     |
| 2214    | 1      | uint   | AC in max current                |     |     |     |     |
| 2215    | 1      | uint   | AC out max power                 |     |     |     |     |
| 2216    | 1      | uint   | AC out max current               |     |     |     |     |
| 6101    | 6      | string | Bat1 type                        |     |     |     |     |
| 6107    | 4      | int    | Bat1 serial                      |     |     |     |     |
| 6175    | 2      | int    | Bat1 BCU version                 |     |     |     |     |
| 6178    | 2      | int    | Bat1 BMU version                 |     |     |     |     |
| 6181    | 2      | int    | Bat1 safety module version       |     |     |     |     |
| 6184    | 2      | int    | Bat1 high voltage module version |     |     |     |     |

## Writeable Fields

| Address | Length | Type | Name |     |     |     |     |
| ------- | ------ | ---- | ---- | --- | --- | --- | --- |
|         |        |      |      |     |     |     |     |
|         |        |      |      |     |     |     |     |
|         |        |      |      |     |     |     |     |
|         |        |      |      |     |     |     |     |
|         |        |      |      |     |     |     |     |
