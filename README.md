# LvJLinkARM

LvJLinkARM is a LabVIEW wrapper for basic SEGGER J-Link operations on Windows. It provides reusable VIs for integrating firmware programming into LabVIEW-based test and validation workflows.

## What's in the repository

- [LvJLinkARM.lvlib](LvJLinkARM.lvlib): LabVIEW library containing wrapper VIs for opening and closing a session, configuring a connection, and programming a file.
- [_testFileFlash.vi](_testFileFlash.vi): sample file-programming VI. Inspect its diagram and configuration before running it.
- [CONTRIBUTING.md](CONTRIBUTING.md): issue reporting and compatibility test records.

The original project documentation reports validation of HEX file programming only. Other firmware formats, target families, and combinations of LabVIEW and J-Link versions are not claimed as supported.

## Prerequisites

- Windows and a LabVIEW development environment that can open the project VIs.
- A compatible SEGGER J-Link probe and a development board you are authorized to program.
- The applicable SEGGER J-Link software, obtained from [SEGGER's official download page](https://www.segger.com/downloads/jlink/). This repository currently contains a copy of `JLinkARM.dll`; its version and redistribution status are not documented here. Prefer a compatible DLL from the official installer. Use a DLL whose architecture matches the LabVIEW process. The required DLL name and path must also match the relevant Call Library Function Node configuration.

## Quick start

1. Install the appropriate J-Link software. Confirm that the vendor software detects the probe and can connect to the development board.
2. Open `LvJLinkARM.lvlib` in LabVIEW. If a Call Library Function Node cannot locate its DLL, inspect its configured name and path and point it to the compatible SEGGER installation. Do not substitute an untrusted DLL.
3. Open `_testFileFlash.vi` and inspect the configured target, interface and file path. Start with a connection-only check where possible.
4. To validate programming, use a development board that can be overwritten and an authorized test HEX image. A programming or erase operation may overwrite existing firmware or data. Confirm the result independently before treating the configuration as verified.

If the VI fails, report the exact error and the versions, bitness, and hardware used. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Project history

Originally published by Nassir in June 2021.

## License and dependencies

See [LICENSE](LICENSE) for the BSD 2-Clause license that accompanies the project code. SEGGER components are separate third-party dependencies subject to applicable SEGGER terms. The project's license does not grant rights to redistribute SEGGER software.
