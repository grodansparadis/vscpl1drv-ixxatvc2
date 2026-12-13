# Build and install

Build the project in the `windows` folder with Visual Studio. The IXXAT VCI 2
SDK must be installed: the driver links with `vci11un6.lib` and
`Xat11Reg.lib`, which are not part of this repository.

!> The project refers to the CANAL files (`canal.h`, `canal-macro.h`,
`dllist.c`, `dllist.h`) by paths in the former single vscp repository
(`..\..\..\common` and similar), so it does not build as it is. Point those
entries at a [vscp](https://github.com/grodansparadis/vscp) checkout
(`src/vscp/common` and `src/common`) first.

```bash
git clone https://github.com/grodansparadis/vscpl1drv-ixxatvc2.git
```

Copy `vscpl1_ixxatvcidrv.dll` to the drivers folder of the host (for the VSCP
daemon, `drivers\level1`). The IXXAT VCI 2 driver must be installed on the
computer that uses it.
