# Configuration and flags

A host opens a CANAL driver with a **configuration string** and **flags**
(`CanalOpen(const char *pDevice, unsigned long flags)`).

## Configuration string

```
board;channel;filter;mask;bus-speed[;btr0;btr1]
```

Numbers are decimal or hex with `0x`.

| Part | Description |
| :--- | :---------- |
| `board` | The board type, as a name or a number (see below). |
| `channel` | The CAN channel of the board, from 0. |
| `filter` | The board's acceptance filter. It works differently from the CANAL filter; see the IXXAT documentation. |
| `mask` | The board's acceptance mask. |
| `bus-speed` | CAN bit rate in kbit/s: 10, 20, 50, 100, 125 (default), 250, 500, 800 or 1000. |
| `btr0`, `btr1` | SJA1000 bit timing registers. When given they are used instead of `bus-speed`. |

Board types:

| Name | Number | Board |
| :--- | :----: | :---- |
| `VCI_IPCI165` | 0 | iPC-I 165, ISA |
| `VCI_IPCI320` | 1 | iPC-I 320, ISA |
| `VCI_CANDY` | 2 | CANdy320, LPT |
| `VCI_PCMCIA` | 3 | tinCAN, PC card |
| `VCI_IPCI386` | 5 | iPC-I 386, ISA |
| `VCI_IPCI165_PCI` | 6 | iPC-I 165, PCI |
| `VCI_IPCI320_PCI` | 7 | iPC-I 320, PCI |
| `VCI_CP350_PCI` | 8 | iPC-I 165, PCI |
| `VCI_PMC250_PCI` | 9 | Special hardware from PEP |
| `VCI_USB2CAN` | 10 | USB-to-CAN |
| `VCI_CANDYLITE` | 11 | CANdy lite, LPT |
| `VCI_CANANET` | 12 | CAN@net, Ethernet |
| `VCI_BFCARD` | 13 | byteflight Card, PC card |
| `VCI_PCI04_PCI` | 14 | PC-I 04, PCI, passive |
| `VCI_USB2CAN_COMPACT` | 15 | USB-to-CAN compact |
| `VCI_PASSIV` | 50 | PC-I 03, ISA, passive |

Example: `VCI_USB2CAN_COMPACT;0;0;0;500` (or `15;0;0;0;500`): the first
channel of a USB-to-CAN compact at 500 kbit/s, filter and mask open.

`CanalSetBaudrate` is not supported; the bit rate is set at open.

## Flags

Bits 0-4 are passed to the VCI 2 driver when the channel is opened:

| Bit | Value | Description |
| :-: | :---: | :---------- |
| 0 | 1 | 29-bit identifiers (extended frames); 0 for 11-bit identifiers |
| 1 | 2 | Use the low speed bus connector, if the board has one |
| 2 | 4 | Sent frames are also received |
| 3 | 8 | Passive mode: listen only, no acknowledge |
| 4 | 16 | Error frames are reported as frames |

Set bit 0 for VSCP, which uses extended frames.

## Use it in the VSCP daemon

```json
"drivers": {
  "level1": [
    {
      "enable": true,
      "name": "ixxat",
      "config": "VCI_USB2CAN_COMPACT;0;0;0;125",
      "flags": 1,
      "translation": 0,
      "path": "C:\\vscp\\drivers\\level1\\vscpl1_ixxatvcidrv.dll",
      "guid": "FF:FF:FF:FF:FF:FF:FF:F5:00:00:00:00:00:00:00:00"
    }
  ]
}
```
