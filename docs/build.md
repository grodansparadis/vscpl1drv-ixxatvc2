# Build and install

Build the project in the `windows` folder with Visual Studio. The IXXAT VCI 2
SDK must be installed: the driver links with `vci11un6.lib` and
`Xat11Reg.lib`, which are not part of this repository. The VSCP sources come
from the `vscp` git submodule.

```bash
git clone --recurse-submodules https://github.com/grodansparadis/vscpl1drv-ixxatvc2.git
```

Copy `vscpl1_ixxatvcidrv.dll` to the drivers folder of the host (for the VSCP
daemon, `drivers\level1`). The IXXAT VCI 2 driver must be installed on the
computer that uses it.
