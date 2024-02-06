# Bluetti Bluetooth Protocol V2

These tables contains the currently known adresses, type, name and data length in bytes of the protocol. It also contains information about which Powerstation supports this field.

## Devices

These devices currently use the V2 Protocol:

- AC60

- EP600

## Readable Fields

| Address | Length | Type   | Name               | [AC60] | [EP600] |
| ------- | ------ | ------ | ------------------ | ------ | ------- |
| 102     | 1      | uint   | SoC                | y      | y       |
| 110     | 6      | string | Device             | y      | y       |
| 116     | 4      | int    | Serial             | y      | y       |
| 1101    | 6      | string | Device             | y      | y       |
| 1107    | 4      | int    | Serial             | y      | y       |
| 2022    | 1      | uint   | SoC start          | ?      | y       |
| 2023    | 1      | uint   | SoC end            | ?      | y       |
| 2213    | 1      | uint   | AC in max power    | ?      | y       |
| 2214    | 1      | uint   | AC in max current  | ?      | y       |
| 2215    | 1      | uint   | AC out max power   | ?      | y       |
| 2216    | 1      | uint   | AC out max current | ?      | y       |

## Readable Battery Fields

| Address | Length | Type   | Name                             | [AC60] | [EP600] |
| ------- | ------ | ------ | -------------------------------- | ------ | ------- |
| 6101    | 6      | string | Bat1 type                        | y      | y       |
| 6107    | 4      | int    | Bat1 serial                      | y      | y       |
| 6175    | 2      | int    | Bat1 BCU version                 | y      | y       |
| 6178    | 2      | int    | Bat1 BMU version                 | ?      | y       |
| 6181    | 2      | int    | Bat1 safety module version       | ?      | y       |
| 6184    | 2      | int    | Bat1 high voltage module version | ?      | y       |

## Writeable Fields

| Address | Length | Type | Name | [AC60] | [EP600] |
| ------- | ------ | ---- | ---- | ------ | ------- |
|         |        |      |      |        |         |
