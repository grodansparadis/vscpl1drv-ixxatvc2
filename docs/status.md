# Status

`CanalGetStatus` returns the board's status in `channel_status`:

| Bit | Description |
| :-- | :---------- |
| 0-1 | Reserved |
| 2 | Remote queue overrun |
| 3 | CAN TX pending |
| 4 | CAN init mode |
| 5 | CAN data overrun |
| 6 | CAN error warning level |
| 7 | CAN bus off |
| 8-15 | Reserved |
| 16 | 29-bit ids (flag bit 0) |
| 17 | Low speed bus connector (flag bit 1) |
| 18 | Sent frames are received (flag bit 2) |
| 19 | Passive mode (flag bit 3) |
| 20 | Error frames are reported (flag bit 4) |
| 21-29 | Reserved |
| 30 | Bus warning (same as bit 6) |
| 31 | Bus off (same as bit 7) |
