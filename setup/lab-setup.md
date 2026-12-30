# Set up a practice lab

Forensic tools read files that may contain malicious code, and practice evidence often sets off antivirus software. A separate practice computer keeps your own files safe and gives you something you can reset when an experiment goes wrong.

This page helps you build one. The steps come from official documentation and common practice, and have not been run for this guide.

## 1. Create a virtual machine

A virtual machine is a computer that runs inside a window on your own computer. It has its own operating system, and you can delete it without affecting anything else.

1. Download and install [VirtualBox](https://www.virtualbox.org/wiki/Downloads), which is free.
2. Download an operating system to put inside it. [Ubuntu Desktop](https://ubuntu.com/download/desktop) is free and suits every tool here except Autopsy, which is simplest on Windows. Microsoft offers [Windows for evaluation](https://www.microsoft.com/evalcenter/).
3. In VirtualBox, click **New**, choose the file you downloaded, and follow the prompts.
4. Give it enough memory, processors and disk space. These are reasonable starting points:

   | If you will use | Memory | Free disk space |
   | --- | --- | --- |
   | Hayabusa, Velociraptor | 4 GB | 40 GB |
   | Volatility 3, Plaso | 8 GB | 80 GB |
   | Autopsy | 16 GB, the minimum its guide recommends | 100 GB or more |

   Apart from the Autopsy memory figure, these are suggestions and not official requirements. Leave at least 4 GB for your own computer.

## 2. Choose how it connects

VirtualBox lets you decide what the virtual machine can reach. The setting is under **Settings**, then **Network**.

| Setting | What it means | Use it when |
| --- | --- | --- |
| NAT | It can reach the internet, but other computers cannot reach it | Downloading tools. This is the default. |
| Host-only | It can reach your own computer and other virtual machines, but not the internet | Practising with several virtual machines |
| Internal network | Virtual machines can reach each other, and nothing else | Keeping a test completely separate |
| Bridged | It appears on your home or office network as another computer | Avoid it for practice evidence |
| Not attached | No connection at all | Opening anything you do not trust |

A good habit is to download what you need using NAT, then switch to **Not attached** before you open the evidence.

## 3. Take a snapshot

A snapshot saves the virtual machine exactly as it is, so that you can return to that point later. Take one when the operating system is installed and updated, and another when your tools are working. If an exercise goes wrong, restore the snapshot instead of reinstalling.

## 4. Keep your folders in order

Use the same layout for every exercise. The guides assume something like this:

```
DFIR-Lab/
├── Tools/        the programs themselves
├── Evidence/     copies of evidence, never changed
│   ├── Memory/
│   ├── Disk/
│   └── Logs/
├── Output/       everything the tools produce
└── Notes/        what you did, and when
```

Keeping evidence and output apart matters. Some tools read every file in the folder you give them, so yesterday's results could end up in today's evidence.

**Windows (PowerShell)**

```powershell
mkdir C:\DFIR-Lab\Tools, C:\DFIR-Lab\Evidence, C:\DFIR-Lab\Output, C:\DFIR-Lab\Notes
```

**Linux and macOS**

```bash
mkdir -p ~/DFIR-Lab/{Tools,Evidence/{Memory,Disk,Logs},Output,Notes}
```

## 5. Record a hash

A hash is a short code calculated from the contents of a file. If even one character of the file changes, the hash changes too. Recording it when you receive the evidence, and again when you finish, shows that the evidence did not change in between.

**Windows (PowerShell)**

```powershell
Get-FileHash C:\DFIR-Lab\Evidence\image.E01 -Algorithm SHA256
```

**Linux**

```bash
sha256sum ~/DFIR-Lab/Evidence/image.E01
```

**macOS**

```bash
shasum -a 256 ~/DFIR-Lab/Evidence/image.E01
```

For a whole folder, [evidence_hash.py](https://github.com/EvelyneMwende/dfir-python-toolkit) records every file at once and later shows what changed.

## 6. Keep notes

Write notes as you work, not afterwards. For each step, record:

- the date and time, and the time zone you are using
- the evidence and its hash
- the tool, its version and the exact command
- what you saw, kept apart from what you think it means

Someone else should be able to repeat your work from these notes alone.

## 7. Practice evidence

[Practice data](../resources/practice-data.md) lists safe public evidence for each tool. Never practise on data from your workplace or from another person's device.

To make your own image, copy an old USB stick by following [Creating a Bootable Kali Linux USB and Using It for Forensic Disk Imaging](bootable-kali-usb-and-forensic-imaging.md).

## Sources

- [VirtualBox manual: networking](https://www.virtualbox.org/manual/topics/networkingdetails.html)
- [Autopsy: system requirements](https://sleuthkit.org/autopsy/docs/user-docs/latest/installation_page.html)
