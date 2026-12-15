# Contributing to LvJLinkARM

Use [GitHub Issues](https://github.com/li6662003/LvJLinkARM/issues) for reproducible problems or compatibility reports. For a change, open a pull request and describe what it changes, the environment you tested, and what remains untested.

## Reporting an issue

Include the repository commit or tag, Windows version, LabVIEW version and bitness, SEGGER software version, probe model, target model and debug interface. Describe the smallest steps that reproduce the problem, the expected outcome, and the exact LabVIEW error number or message. If a screenshot helps explain a changed VI diagram, remove credentials, private paths, serial numbers, customer data and proprietary details before sharing.

Do not attach proprietary firmware, vendor DLLs, or restricted documentation.

## Pull request checklist

- [ ] List the changed VIs and explain any connector-pane or native DLL binding changes.
- [ ] Record the LabVIEW version used to save any changed VI. Avoid unrelated version upgrades.
- [ ] State which checks were run and their result; identify untested cases explicitly.
- [ ] Keep third-party binaries out of pull requests unless their distribution rights have been confirmed for this repository.
- [ ] Update user-facing setup instructions when changing a dependency or entry point.

## Compatibility test record

Copy this block into an issue, pull request, or release notes. Use Pass, Fail, or Not tested. A test result applies only to the listed setup.

| Field | Value |
|---|---|
| Test date and repository commit | |
| Windows and LabVIEW version / bitness | |
| SEGGER software / DLL version | |
| Probe model, target board and interface | |
| Open library / resolve DLL | Not tested |
| Connect and close cleanly | Not tested |
| Program test HEX on an authorized board | Not tested |
| Independently verify programmed result | Not tested |
| Notes / exact error message | |

Use only a board you are authorized to program, and do not run chip-erase or write tests on a board containing firmware or data you need to preserve.
