# Volatility 3

> **The question it answers:** What was running in memory?

| | |
| --- | --- |
| Version checked | 2.28.2 |
| Date and system | 30 December 2026, Linux with Python 3.13 |
| Licence | [Volatility Software License 1.0](https://www.volatilityfoundation.org/license/vsl-v1.0), the project's own licence. Read it before you share changes or materials built from the tool. |
| Official site | [volatilityfoundation.org](https://www.volatilityfoundation.org) |

## In plain words

A memory image is a copy of what a computer was holding in its working memory at one moment. Volatility 3 reads that copy and lists the programs, commands and network connections it finds. Much of this disappears when a computer is switched off.

## Use it when

- you have a memory image from a computer under investigation
- you suspect something that ran without leaving files on the disk

## Choose something else when

- you still need to capture the memory. Volatility 3 cannot do that. Its documentation names WinPmem and FTK Imager as examples of tools that can.
- the computer is still running and you want quick answers: use [Velociraptor](velociraptor.md)

## Steps

1. Install Python 3.8 or later from [python.org](https://www.python.org/downloads/).
2. Create a separate space for the tool, then install it.

   **Windows**
   ```
   python -m venv vol
   vol\Scripts\activate
   pip install volatility3
   ```
   **Linux and macOS**
   ```
   python3 -m venv vol
   source vol/bin/activate
   pip install volatility3
   ```
3. Check that it can read your image. Replace `memory.dmp` with your file.
   ```
   vol -f memory.dmp windows.info
   ```
   You should see the Windows version and `SystemTime`, the moment the image was taken.
4. Run the checks you need:

   | To see | Command |
   | --- | --- |
   | Programs that were running | `vol -f memory.dmp windows.pslist` |
   | Which program started which | `vol -f memory.dmp windows.pstree` |
   | Programs that are hidden or have ended | `vol -f memory.dmp windows.psscan` |
   | The exact command used for each program | `vol -f memory.dmp windows.cmdline` |
   | Network connections | `vol -f memory.dmp windows.netscan` |
   | Memory that may contain injected code | `vol -f memory.dmp windows.malware.malfind` |

5. To save a result as a spreadsheet, add `-r csv` before the check name:
   ```
   vol -q -r csv -f memory.dmp windows.pslist > pslist.csv
   ```

The first run on a Windows image may need the internet, because the tool downloads matching reference files, called *symbols*, from Microsoft.

## Practice example

The project publishes a Windows 10 practice image. The download is about 690 MB, and it unpacks to 2 GB.

1. Download [the memory image](https://github.com/volatilityfoundation/volatility3-test-data/releases/download/v0.0.1/win-10_19041-2025_03.dmp.gz) and [its symbols](https://github.com/volatilityfoundation/volatility3-test-data/releases/download/v0.0.1/symbols_win-10_19041-2025_03.zip).
2. Unpack the image. Unpack the symbols into a folder called `sym`.
3. Run:
   ```
   vol -q -s sym -f win-10_19041-2025_03.dmp windows.info
   vol -q -s sym -f win-10_19041-2025_03.dmp windows.pslist
   vol -q -s sym -f win-10_19041-2025_03.dmp windows.psscan
   vol -q -s sym -f win-10_19041-2025_03.dmp windows.malware.malfind
   ```

What the test run found:

- The image was taken on 6 March 2025 at 17:59:20 UTC.
- `pslist` listed 120 programs and `psscan` listed 121. The extra one, `MpCmdRun.exe`, had ended in the same second that the image was taken.
- `malfind` marked six areas of memory. Five belonged to `MsMpEng.exe` and one to an Azure support program.

## Read the result with care

- **A difference between `pslist` and `psscan` is a question, not proof of hiding.** Look at the exit time first. Here, the program had simply finished.
- **`malfind` raises false alarms.** `MsMpEng.exe` is the name of Microsoft Defender's own program. Check the file path, the parent program and the content before you call anything malicious.
- **Names can be faked.** Confirm a familiar name by its path and its parent.
- **Times are in UTC.** Kenya is three hours ahead.

## If something goes wrong

- **An older guide tells you to use `windows.malfind`.** It has been renamed `windows.malware.malfind`. The old name still works in this version, with a warning that it will be removed.
- **It reports missing symbols.** Connect to the internet and try again, or use the symbol packs linked in the [official README](https://github.com/volatilityfoundation/volatility3#symbol-tables).

## Sources

- [Official README](https://github.com/volatilityfoundation/volatility3)
- [Windows tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-windows-tutorial.html)
- [Practice data](https://github.com/volatilityfoundation/volatility3-test-data/releases)
- The figures above come from the test run.
