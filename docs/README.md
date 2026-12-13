# vscpl1drv-ixxatvc2

A VSCP Level I driver, a *CANAL driver*, for the CAN interfaces of
[IXXAT](https://www.hms-networks.com/ixxat) (now HMS Networks) through the
IXXAT **VCI 2** driver interface. The VSCP daemon, VSCP Works and other
[CANAL](https://grodansparadis.github.io/vscp-doc-canal) hosts can use an IXXAT interface with it.

* Windows only. The driver is `vscpl1_ixxatvcidrv.dll`.
* Needs the IXXAT VCI 2 driver and its SDK (`vci11un6.lib`, `Xat11Reg.lib`)
  to build; they are not part of this repository. Newer IXXAT VCI versions
  (3 and 4) are not supported by this driver.
* Classic CAN, 10 kbit/s to 1 Mbit/s or SJA1000 BTR0/BTR1 values.

On Linux, use IXXAT's SocketCAN driver; a copy of its sources is in the
`socketcan` folder.

## Files

| File | What it is |
| :--- | :--------- |
| `windows/ixxatvcidrv.cpp` | The exported CANAL functions. |
| `common/ixxobj.cpp` | The driver object, using the VCI 2 API. |
| `socketcan/` | IXXAT's SocketCAN driver sources for Linux. |


Copyright (C) 2000-2026 Ake Hedman, Grodans Paradis AB. MIT license.
