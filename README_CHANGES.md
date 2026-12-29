# Changes in vscpl1drv-ixxatvc2

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## v0.0.2 - 2026-12-29

- CI: a release workflow (release.yml): pushing a version tag publishes the GitHub release with this file's section as its notes and starts the PDF manual (nothing is built: the driver needs the IXXAT VCI 2 SDK on Windows)
- Removed the vscp submodule; the build never used it
- The vscp submodule (vscp) points to the latest vscp master (d75d4f5c6)
- Updated copyright (d1a6dd5)
- Added submodule (e251654)
- Added socketcan code (456ba5e)
- Moved from main repository (38f8de1)
- Initial commit (cd2fcda)
