# Testing record

Tools change, and a command that works today may fail next year. This page records what was carried out, with which version, and when.

| Tool | Version | Installation | Exercise | System | Date |
| --- | --- | --- | --- | --- | --- |
| Velociraptor | 0.77.6 | Tested | Tested | Ubuntu 24.04 | 30 December 2026 |
| Volatility 3 | 2.28.2 | Tested | Tested | Ubuntu 24.04, Python 3.13 | 30 December 2026 |
| Hayabusa | 4.7.0 | Tested | Tested | Ubuntu 24.04 | 30 December 2026 |
| Plaso | 20260720 | Tested without Docker | Tested | Ubuntu 24.04, Python 3.13 | 30 December 2026 |
| Guymager | 0.8.13 | Tested | Tested with a virtual disk | Ubuntu 24.04 | 30 December 2026 |
| dc3dd | 7.3.1 | Tested | Tested with a virtual disk | Ubuntu 24.04 | 30 December 2026 |
| Kali Linux live USB | 2026.4 | **Not tested** | **Not tested** | | |
| Rufus | 4.16 | **Not tested** | **Not tested** | | |
| balenaEtcher | Not recorded | **Not tested** | **Not tested** | | |
| Autopsy | 4.23.1 | **Not tested** | **Not tested** | | |

## Not yet tested

- All Windows and macOS steps
- Docker, for Plaso
- Autopsy, on any system
- Downloading Kali, making the USB with any tool, and starting a computer from it
- Kali's forensic mode
- Changing Secure Boot
- Opening an image in EnCase
- Unlocking an encrypted image, with any tool. Only detecting LUKS was tested.
- Hardware write blockers, and imaging a physical disk or one with bad sectors
- The Windows exercises on the Velociraptor page

These steps come from the official documentation linked on each page. If you run one, please [open an issue](https://github.com/EvelyneMwende/dfir-field-guide/issues) and say what happened, including the version you used.

## What testing uncovered

These are the points where older guides, or the tools themselves, can mislead you.

| Tool | Finding |
| --- | --- |
| Hayabusa | The `csv-timeline` command used in many guides no longer exists. It is now `dfir-timeline`. |
| Volatility 3 | `windows.malfind` has moved to `windows.malware.malfind`. |
| Velociraptor | The Windows program is now supplied compressed, as `.exe.gz`, so it must be unpacked before it will run. |
| Plaso | A plain `pip install plaso` installed parts that did not work together. The [list of working versions](setup/plaso-requirements.txt) solves this. |
| Plaso | By default, some times are printed up to nine tenths of a second wrong. [The Plaso page](tools/plaso.md#why-this-guide-always-adds---dynamic-time) shows the evidence and the solution. |
| Autopsy | The Linux instructions ask for a `.deb` package of The Sleuth Kit, but the release that Autopsy 4.23.1 needs (4.15.0) does not include one. |
| Guymager | `AvoidEncaseProblems` belongs in `/etc/guymager/local.cfg`, not in `guymager.cfg`. Turning it on shortened the version stored in the E01, and the hash of the disk stayed the same. |
| Guymager | Hyphens in the image file name are refused. Letters, numbers and underscores work. |
| dd | `bs=4M conv=noerror,sync`, which many guides recommend, made an image that was too large and did not match, even though the disk was healthy. [The imaging page](setup/bootable-kali-usb-and-forensic-imaging.md#with-dd) gives the figures. |
| dc3dd | When the destination ran out of space, it left an incomplete file that looked like an image. Only the last line of the log said that it had failed. |
