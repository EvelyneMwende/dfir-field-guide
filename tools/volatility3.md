# Volatility 3

> **The question it answers:** What was running in memory?

| | |
| --- | --- |
| Version described | 2.28.2 |
| Licence | [Volatility Software License 1.0](https://www.volatilityfoundation.org/license/vsl-v1.0), the project's own licence. Read it before you share changes or materials built from the tool. |
| Official site | [volatilityfoundation.org](https://www.volatilityfoundation.org) |
| Installation tested on | Ubuntu 24.04 with Python 3.13, 30 December 2026 |
| Exercise tested on | The same computer and date |

## 1. What it is

While a computer is on, it keeps everything it is working on in its memory, also called RAM: running programs, open connections, commands that were typed. When the computer is switched off, most of that is lost.

A **memory image** is a copy of all of it, taken at one moment and saved as a file. Volatility 3 reads that file and turns it into something you can understand, such as a list of the programs that were running.

This matters because some malicious code never saves itself to the disk. If you only examine the disk you may miss it. A memory image can still show the program, the command that started it and the address it was talking to.

## 2. When to use it

Use it when:

- you have a memory image from a computer under investigation
- you suspect something that ran without leaving a file behind
- you want to know what a computer was doing at a particular moment

Choose something else when:

- you still need to capture the memory. Volatility 3 only reads images. See [Where memory images come from](#where-memory-images-come-from).
- the computer is still on and you want quick answers: use [Velociraptor](velociraptor.md)

## 3. How it works

| Word | Meaning |
| --- | --- |
| Process | A running program. Each has a number, the **PID**, and a parent that started it, the **PPID**. |
| Plugin | One question you can ask the image, such as `windows.pslist` for the list of processes |
| Symbols | A map that tells Volatility how a particular version of Windows arranges its memory. Without the right map, it cannot read the image. |

For Windows images, Volatility downloads the symbols it needs from Microsoft the first time. That is why the first run may need the internet.

### Where memory images come from

You need a different tool to capture memory, and it must run on the computer while it is still on.

| Tool | For |
| --- | --- |
| [WinPmem](https://github.com/Velocidex/WinPmem) | Windows |
| [AVML](https://github.com/microsoft/avml) | Linux |

Capturing memory changes the computer slightly, because the capture program itself needs memory to run. Do it early, do it once, and write down the time. This guide does not cover capture in detail. To learn, practise on your own virtual machine.

## 4. What you need

- Python 3.8 or later
- Space for the image, which is about as large as the computer's memory. The practice image is 2 GB.
- The internet for installation and, often, for the first run

## 5. Install it

Volatility 3 is written in Python and installed with `pip`, Python's own installer. The steps below first create a **virtual environment**, a private folder for this tool and the extra parts it needs. It stops them from interfering with other Python programs, and you can remove everything by deleting the folder.

### Windows

*From official documentation, not yet run for this guide.*

1. Install Python from [python.org](https://www.python.org/downloads/windows/).
2. Open PowerShell and create a folder for the tool:
   ```powershell
   mkdir C:\DFIR-Lab\Tools\Volatility
   cd C:\DFIR-Lab\Tools\Volatility
   ```
3. Create the virtual environment, then switch it on:
   ```powershell
   py -m venv vol-env
   .\vol-env\Scripts\Activate.ps1
   ```
   `(vol-env)` appears at the start of the line when it is on. If PowerShell says that running scripts is disabled, run the following command and try again. It changes the setting for this window only.
   ```powershell
   Set-ExecutionPolicy -Scope Process RemoteSigned
   ```
4. Install Volatility:
   ```powershell
   python -m pip install volatility3
   ```

### Linux and macOS

*Tested on Linux.*

1. Check your Python version. It must be 3.8 or later.
   ```bash
   python3 --version
   ```
   On Ubuntu you may also need `sudo apt install python3-venv`. On macOS, Python is available from [python.org](https://www.python.org/downloads/macos/).
2. Create a folder and a virtual environment, then switch it on:
   ```bash
   mkdir -p ~/DFIR-Lab/Tools/Volatility
   cd ~/DFIR-Lab/Tools/Volatility
   python3 -m venv vol-env
   source vol-env/bin/activate
   ```
3. Install Volatility:
   ```bash
   python -m pip install volatility3
   ```

### Check that it works

```bash
vol -h
```

You should see a long list of options and plugins. If you are told that `vol` is not found, the virtual environment is off. Switch it on again with the activation command above. You need to do this each time you open a new window.

## 6. Your first investigation: who opened this command prompt?

The Volatility project publishes a memory image of a Windows 10 computer for practice. One of the running programs is `cmd.exe`, the Windows command prompt. It is an ordinary program, but attackers use it too, so an investigator should be able to explain how it came to be open.

### Step 1: Prepare the evidence

The download is about 690 MB and unpacks to 2 GB.

```bash
mkdir -p ~/DFIR-Lab/Evidence/Memory && cd ~/DFIR-Lab/Evidence/Memory
curl -LO https://github.com/volatilityfoundation/volatility3-test-data/releases/download/v0.0.1/win-10_19041-2025_03.dmp.gz
curl -LO https://github.com/volatilityfoundation/volatility3-test-data/releases/download/v0.0.1/symbols_win-10_19041-2025_03.zip
gunzip win-10_19041-2025_03.dmp.gz
unzip symbols_win-10_19041-2025_03.zip -d sym
sha256sum win-10_19041-2025_03.dmp
```

In the test, the image had this SHA-256 hash:

```
ef92b50aa2ba2f830e3f816eb55ed8d15b0658fdfff0ab7af8adb68f2c8da460
```

On Windows, download the two files with your browser and unpack them with 7-Zip.

In the commands that follow, `-f` names the image, `-s sym` says where the symbols are, and `-q` hides the progress messages.

### Step 2: Confirm what you are looking at

```bash
vol -q -s sym -f win-10_19041-2025_03.dmp windows.info
```

Two lines matter most:

```
NTBuildLab    19041.1.amd64fre.vb_release.1912
SystemTime    2025-03-06 17:59:20+00:00
```

The first is the Windows version. The second is the moment the image was taken, in UTC. Everything you find happened before it.

### Step 3: List the programs

```bash
vol -q -s sym -f win-10_19041-2025_03.dmp windows.pslist
```

The test listed 120 processes. This is the one we want:

```
PID   PPID  ImageFileName  SessionId  CreateTime
784   4912  cmd.exe        2          2025-03-06 17:51:44
```

It started about eight minutes before the image was taken. Its parent is process 4912.

### Step 4: Find out what started it

```bash
vol -q -s sym -f win-10_19041-2025_03.dmp windows.pstree --pid 784
```

This shows the family of one process, with an extra star for each generation:

```
3616  winlogon.exe    17:49:34
* 4832  userinit.exe    17:50:15   (ended 17:50:32)
** 4912  explorer.exe    17:50:17
*** 784  cmd.exe         17:51:44
**** 3896  conhost.exe     17:51:49
```

This is what a normal sign-in looks like. `winlogon.exe` handles the sign-in, `userinit.exe` prepares the desktop and then closes, and `explorer.exe` is the desktop itself. A command prompt started by `explorer.exe` was most likely opened by the person at the desktop. A command prompt started by Word, or by a web server, would be a very different story.

### Step 5: Find out who, and from where

```bash
vol -q -s sym -f win-10_19041-2025_03.dmp windows.getsids --pid 784
```

This lists the identities attached to the process. Among them:

```
S-1-5-21-...-500   generic-user
S-1-5-32-544       Administrators
S-1-5-14           Remote Interactive Logon
S-1-16-12288       High Mandatory Level
```

So the command prompt belonged to `generic-user`, had administrator rights, and came from a **remote** session. Nobody was sitting at the computer. An ID ending in 500 is always the built-in administrator account, even though it has been given another name here.

Now look for the connection. Remote Desktop uses port 3389:

```bash
vol -q -s sym -f win-10_19041-2025_03.dmp windows.netscan
```

```
Proto  LocalAddr  LocalPort  ForeignAddr  ForeignPort  State        Owner        Created
TCPv4  10.0.0.4   3389       10.1.130.4   41982        ESTABLISHED  svchost.exe  17:49:21
```

### Step 6: Write down what you found

> At 17:49:21 UTC a Remote Desktop connection was opened from 10.1.130.4. A sign-in session started thirteen seconds later, and at 17:51:44 `generic-user`, a renamed built-in administrator account, opened a command prompt from the desktop. The connection was still open when the image was taken at 17:59:20.

**What you cannot say.** The image does not prove who was using the account, only which account was used. `windows.cmdscan`, which looks for typed commands, reported "History Not Found" for this window, so what was typed is unknown. Nothing here is malicious in itself. In a real case your next question would be whether 10.1.130.4 is a computer that should be connecting.

## 7. Understand the results

### A process in `psscan` but not in `pslist`

`pslist` follows the list that Windows keeps of its own processes. `psscan` ignores that list and searches the whole image for anything shaped like a process. Malware can remove itself from the first list, so a difference deserves attention.

It does not prove that something was hidden. In the practice image `pslist` finds 120 processes and `psscan` finds 121. The extra one is `MpCmdRun.exe`, part of Microsoft Defender, which had ended in the same second that the image was taken. Always check the exit time first.

### Memory that looks like injected code

```bash
vol -q -s sym -f win-10_19041-2025_03.dmp windows.malware.malfind
```

`malfind` looks for memory that is both writable and able to run as code, which is common when one program injects code into another. It is also common in some legitimate software. In the practice image it marks six areas: five belong to `MsMpEng.exe`, which is Microsoft Defender itself, and one to a Windows Azure support program.

Before you call a result malicious, check the program's path, its parent and what the memory contains.

### Names and times

- **A name proves nothing.** Anyone can call a program `svchost.exe`. Confirm the path and the parent.
- **Times are in UTC.** Kenya is three hours ahead, so 17:51 in the image was 20:51 in Nairobi.

## 8. More you can do

| Plugin | What it shows | When to use it |
| --- | --- | --- |
| `windows.cmdline` | The full command used to start each program | Early in every case. Unusual options stand out quickly. |
| `windows.dlllist` | The code libraries a program has loaded | When a familiar program behaves strangely |
| `windows.svcscan` | Windows services | When you suspect something that starts by itself |
| `windows.filescan` | Files that were known to memory | When you are looking for a file name |

To open a result in a spreadsheet, add `-r csv` **before** the plugin name:

```bash
vol -q -r csv -s sym -f win-10_19041-2025_03.dmp windows.pslist > pslist.csv
```

To see the options for a plugin, add `-h` after its name, as in `vol windows.pslist -h`.

## 9. Common problems

| What you see | Why | What to do |
| --- | --- | --- |
| `Unsatisfied requirement plugins.Info.kernel.symbol_table_name` | It has no symbols for this version of Windows, usually because it could not reach Microsoft | Connect to the internet and run it again, or use the symbol packs in the [official README](https://github.com/volatilityfoundation/volatility3#symbol-tables) |
| `Unable to validate the plugin requirements`, naming both `layer_name` and `symbol_table_name` | The file is probably not a memory image, or the capture is damaged | Check that you gave the right file, and check its hash |
| `vol` is not found | The virtual environment is off | Switch it on again |
| An older guide tells you to use `windows.malfind` | It has moved | Use `windows.malware.malfind`. The old name still works in this version, with a warning. |
| A guide uses names such as `--profile` or `imageinfo` | It was written for Volatility 2, a different tool | Look for a guide to Volatility 3 |

## 10. Limits

- It shows one moment. Something that ran and finished an hour earlier may have left no trace.
- An image taken while a computer is busy can contain small contradictions, because memory keeps changing during the copy.
- It works best with Windows. Linux and macOS images need symbols that match the exact system, and you may have to make them yourself.

## 11. Sources

- [Official README](https://github.com/volatilityfoundation/volatility3)
- [Windows tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-windows-tutorial.html)
- [Practice data](https://github.com/volatilityfoundation/volatility3-test-data/releases)
- [Python virtual environments](https://docs.python.org/3/library/venv.html)
- The Linux steps, output and figures come from the test. Some columns were left out to fit the page.
