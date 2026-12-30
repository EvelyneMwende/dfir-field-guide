# Creating a Bootable Kali Linux USB and Using It for Forensic Disk Imaging

> **The question it answers:** How do I make a complete copy of a disk without starting the computer it belongs to?

| | |
| --- | --- |
| Kali version described | 2026.4, the current release on 30 December 2026 |
| Imaging steps tested on | Ubuntu 24.04 with a virtual 200 MB practice disk, 30 December 2026. Guymager 0.8.13, dc3dd 7.3.1, dd 9.4. |
| Tested on Kali itself | **No** |
| Making and booting the USB | **Not tested.** From the official Kali, Rufus and Etcher documentation. |
| Hardware write blocker | **Not tested** |

> **How to read this page.** *Tested* means the step was run for this guide and the result shown is the real one. *From official documentation* means it was not. Kali uses the same Guymager and dc3dd programs, but practise the whole process on a spare computer and a disk that does not matter before you use it on evidence.

## The whole job at a glance

![Six stages. 1, make the USB. 2, start Kali. 3, find and protect the disk. 4, copy the disk. 5, check the copy. 6, study a working copy.](../images/imaging/overview/00-whole-job.svg)

Every section below opens with a picture like this one, so you can see where you are going before you read the steps. The colours always mean the same thing: **orange** is the evidence disk, **blue** is your tools, **green** is the image or a good result, and **red** is danger.

**On this page**

1. [What you are about to do](#1-what-you-are-about-to-do)
2. [What you need](#2-what-you-need)
3. [Download Kali Linux](#3-download-kali-linux)
4. [Create the bootable USB](#4-create-the-bootable-usb)
5. [Start the computer from the USB](#5-start-the-computer-from-the-usb)
6. [Prepare before you copy anything](#6-prepare-before-you-copy-anything)
7. [Create the image with Guymager](#7-create-the-image-with-guymager)
8. [Alternative: the command line](#8-alternative-the-command-line)
9. [Verify the image](#9-verify-the-image)
10. [Work with the image](#10-work-with-the-image)
11. [When something goes wrong](#11-when-something-goes-wrong)
12. [Points that matter in a real case](#12-points-that-matter-in-a-real-case)
13. [References](#13-references)

## 1. What you are about to do

**In short:** you start the computer from your own USB, so that its own system never wakes up, and then you copy its disk.

![Starting the computer normally loads Windows from the evidence disk and changes it. Starting from your Kali USB leaves Windows off, so you can make a copy and study that instead.](../images/imaging/overview/01-why-usb.svg)

### The words you will meet

| Term | What it means |
| --- | --- |
| Bootable USB | A USB stick that holds a whole operating system, so a computer can start from the stick instead of its own disk |
| Kali Linux | A free version of Linux that comes with many security and forensic tools |
| Live system | An operating system that runs from the USB stick and the computer's memory. Nothing is installed. Anything you leave in the live session is lost when you switch off. |
| ISO | A single file containing everything that goes on the bootable USB |
| Forensic image | A complete copy of a disk, sector by sector, including deleted files and empty space. A sector is the smallest piece a disk reads, usually 512 bytes. |
| Source | The disk you are copying **from**: the evidence |
| Destination | The disk you are saving the image **to** |
| Write blocker | A small device placed between the source and your computer. It lets data be read and refuses anything that would change it. |

Installing Kali writes it to a computer's internal disk, which would overwrite evidence. Running it live does not. **Throughout this page, you use Kali live and never choose Install.**

### Why start from a USB?

When Windows starts, it changes the disk before you have touched anything: it writes logs, updates files and runs scheduled work. If the computer is evidence, those changes land on top of what you wanted to preserve. Starting from a USB leaves the installed system asleep. It also means you do not rely on a system that may be damaged, locked or infected.

### Why make an image?

Every time you open a file on the original disk, you risk changing it. So you copy the disk once, prove that the copy matches, put the original away, and work on the copy. If something goes wrong, you still have the original.

### Is Kali a forensic system?

It is a general security system that includes forensic tools and has a forensic start-up option. Systems such as [CAINE](https://www.caine-live.net/) are built mainly for forensic work. The tools in this guide are the same either way. What matters more is that you have tested the system you use and can explain how it behaves.

### Starting from a USB does not protect the disk

This is the most important point on the page. **A live system can still write to the computer's internal disk.** Kali's forensic mode is designed not to mount the disk or use it, but that is a software setting. One wrong command, or one wrong click, can still change or destroy the evidence.

A hardware write blocker is the stronger protection, because the block does not depend on the software or on you. But it only works when the disk is **connected through it**. When you start the suspect computer itself from a USB, the internal disk is attached directly to the motherboard, and there is nowhere to place the blocker.

That leaves two routes:

| | Route A: preferred | Route B: when the disk cannot be removed |
| --- | --- | --- |
| How | Remove the disk and connect it through a hardware write blocker to **your** computer, which runs Kali from the USB | Start the **suspect** computer from the Kali USB, in forensic mode |
| Protection for the source | Hardware | Software settings and care |
| Typical use | Desktops, and laptops with removable disks | Storage soldered to the board, or a computer you may not open |
| What to record | Make, model and serial number of the write blocker | That no write blocker could be used, and why |

![Route A: the evidence disk connects through a write blocker to your computer running Kali, and the image goes to the evidence drive. Route B: the suspect computer itself runs Kali in forensic mode, with no write blocker on its internal disk.](../images/imaging/overview/01b-two-routes.svg)

*In both routes, the Kali USB is where you work. The separate external drive is where the evidence goes. They have different jobs, so keep them as different devices.*

## 2. What you need

**In short:** three storage devices with three different jobs. Mixing them up is the most serious mistake you can make.

![Three devices. You only read from the evidence disk, you work from the Kali USB, and you save to the evidence drive.](../images/imaging/overview/02-three-devices.svg)

| Item | Why |
| --- | --- |
| ☐ USB stick, 8 GB or larger | Becomes the Kali USB. Everything on it will be erased. |
| ☐ Separate external drive | Holds the image. Choose one **larger than the source disk**, with room to spare. |
| ☐ A computer that can start from USB | Your own for Route A, or the suspect computer for Route B |
| ☐ The official Kali live ISO | Section 3 |
| ☐ Rufus or balenaEtcher | Writes the ISO to the stick |
| ☐ Hardware write blocker | Must match the connection of the disk, such as SATA, NVMe or USB |
| ☐ Reliable power | Plug laptops in. A large disk can take many hours. |
| ☐ Notebook or form, and a camera | For your record |
| ☐ Written authority to copy the disk | Do not start without it |

**How large should the evidence drive be?** A raw image is the same size as the whole source disk, even if the disk is nearly empty. A 1 TB disk needs a little over 1 TB. An E01 image is often smaller, but you cannot know by how much in advance, so plan for the full size.

**Why not save the image on the Kali USB?** The live system is running from it, it is usually too small, and mixing your tools with evidence makes both harder to account for.

Prepare the evidence drive beforehand: wipe it, format it, and label it. exFAT works on Windows, macOS and Linux. Avoid FAT32, which cannot hold a file larger than 4 GB.

## 3. Download Kali Linux

**In short:** you download one file, then prove that it is the real one.

![Download the ISO from kali.org, calculate its hash and compare it with the published one. If they match, go on. If they differ, delete the file and download it again.](../images/imaging/overview/03-download.svg)

*From official documentation, not run for this guide.*

### Step 1: Choose the image

1. Go to [kali.org/get-kali](https://www.kali.org/get-kali/). Type the address yourself instead of following an advertisement or a search result.
2. Select **Live Boot**.
3. Choose the **x86_64** image, unless the computer has an ARM processor.

| Image | What it is for | Choose it? |
| --- | --- | --- |
| **Live, x86_64** (also called amd64) | Most Windows computers and Intel Macs | **Yes** |
| Live, ARM64 | Computers with ARM processors | Only if the computer you will start has one |
| Live, Everything | The same with nearly every Kali tool. A much larger download, meant for computers with no internet connection. | Only if you need it |
| Installer and NetInstaller | Installing Kali on a disk. They cannot run live. | **No** |

The file name should contain `live` and `amd64`, for example `kali-linux-2026.4-live-amd64.iso`. When this page was written, the live image was offered as a **torrent**, which needs a torrent program such as [Transmission](https://transmissionbt.com/).

### Step 2: Check that the file is genuine

A hash is a short code calculated from the content of a file. If one byte differs, the code is different. Kali publishes the SHA-256 hash of each image. You calculate your own, and the two must match.

**Windows (Command Prompt or PowerShell)**

```powershell
certutil -hashfile kali-linux-2026.4-live-amd64.iso sha256
```

**macOS**

```bash
shasum -a 256 kali-linux-2026.4-live-amd64.iso
```

**Linux**

```bash
sha256sum kali-linux-2026.4-live-amd64.iso
```

Each command prints 64 letters and numbers. Compare **all** of them with the value shown for that image on the download page. If they differ, delete the file and download it again. Do not use it.

The hash shows that the file is complete. To confirm that the published hash itself came from Kali, check its signature too. Kali explains how in [Download Kali Linux images securely](https://www.kali.org/docs/introduction/download-official-kali-linux-images/).

**Why not another website?** Someone could add malicious software to a copy of Kali, and it would look normal. You would then be running that software beside your evidence, and you could not defend the result.

## 4. Create the bootable USB

**In short:** you turn an ordinary USB stick into one that can start a computer. The picture follows Rufus. With balenaEtcher, you only need steps 2, 3, 5 and 6.

![Six steps. Check the firmware, pick the stick, pick the ISO, choose the settings, press START and choose DD Image mode, then eject and label the stick.](../images/imaging/overview/04-make-usb.svg)

*This whole section comes from the [Kali](https://www.kali.org/docs/usb/live-usb-install-with-windows/) and [Rufus](https://github.com/pbatard/rufus/wiki/FAQ) documentation and the Rufus 4.16 source code. It has not been run for this guide.*

> [!WARNING]
> **Every method below erases the USB stick completely.** Copy off anything you want to keep, and unplug every other USB drive first, especially evidence.

| You are using | Choose |
| --- | --- |
| Windows, and you want the fewest decisions | [balenaEtcher](#alternative-balenaetcher), which Kali recommends as the simpler option |
| Windows, and you want control over the settings | [Rufus](#rufus-on-windows) |
| macOS | [balenaEtcher](#alternative-balenaetcher) |
| Linux | [balenaEtcher](#alternative-balenaetcher), or [the `dd` command](#on-linux) |

### First, find out how the computer starts

"The computer" here is the one you will start **from the stick**, not necessarily the one you are using now. For Route B it is the suspect computer.

When you press the power button, small built-in software called firmware looks for something to start. There are two kinds:

| Firmware | What it is |
| --- | --- |
| **UEFI** | The modern kind, found on almost all current computers |
| **Legacy BIOS** | The older kind |
| UEFI with **CSM** | A UEFI computer that can also imitate the old kind. CSM means Compatibility Support Module, and may be called **Legacy Boot** or **Legacy Support**. |

**On your own computer**, you can ask the operating system:

- Windows: press **Windows + R**, type `msinfo32`, press Enter, and read the line **BIOS Mode**. It says **UEFI** or **Legacy**.
- Linux: run `ls /sys/firmware/efi`. If it lists files, the computer started in UEFI mode. If it says there is no such file, it started in legacy mode.

These tell you how the computer started **this time**. A UEFI computer that also supports legacy mode could show either.

> [!CAUTION]
> **Never start Windows on an evidence computer just to look this up.** Open its firmware settings instead (section 5) and look for **Boot Mode**, **UEFI/Legacy Boot** or **CSM**.

### Rufus on Windows

#### Step 1: Open Rufus

1. Plug in the USB stick. Open File Explorer and note its **letter and size**, for example `E:` and 16 GB.
2. Download Rufus from [rufus.ie](https://rufus.ie). The **portable** version runs without being installed.
3. Open it, and select **Yes** when Windows asks for permission to make changes.

This is the main window. The numbers match the table below.

![The Rufus window with fourteen numbered labels, from Device at the top to Start at the bottom](../images/rufus/rufus-window.png)

*Official Rufus picture, with numbers added. It shows version 4.0 writing a **Windows** image, so the values in it are not the ones to copy. Your version may look slightly different. [Picture credit](../images/rufus/README.md)*

#### Step 2: Understand every setting

Set them from top to bottom, because Rufus changes the lower ones to suit what you choose above.

| No. | Setting | What it does | What to choose for Kali |
| --- | --- | --- | --- |
| 1 | **Device** | The drive that will be **erased** | Your stick. Check both the letter **and** the size. If you are unsure, unplug it, see which entry disappears, and plug it in again. |
| 2 | **Boot selection** | What goes on the stick | **Disk or ISO image**. Once you have used button 4, it shows the name of your file. |
| 3 | **Tick button** | Calculates the hashes of the ISO | Optional, and a handy second check. Compare the SHA256 line with Kali's. |
| 4 | **SELECT** | Opens a window where you choose the ISO | Choose your Kali live ISO |
| 5 | **Image option** | Extra choices for Windows images | Normally not shown for Kali. A **Persistent partition size** slider may appear instead: leave it at **0**. |
| 6 | **Partition scheme** | How the stick's contents are laid out: MBR (older) or GPT (newer) | See the next table. If unsure, keep the default. |
| 7 | **Target system** | The kind of firmware the stick is meant for | Follows the partition scheme. See the next table. |
| 8 | **Advanced drive properties** | Special cases, explained below | Leave every box as it is |
| 9 | **Volume label** | The name Windows shows for the stick | Any name. It has no effect on starting up. |
| 10 | **File system** | How files are organised on the stick | Keep the one marked **Default** |
| 11 | **Cluster size** | The smallest amount of space one file can use | Keep the one marked **Default** |
| 12 | **Advanced format options** | How the stick is formatted, explained below | Leave as they are |
| 13 | **Status** | Progress, and messages when something fails | Should say **READY** |
| 14 | **START** | Begins writing | Press only when 1 and 4 are certainly right |

The **tick button (3)** opens this window. The hashes here are for a different file:

![The Rufus checksum window, listing MD5, SHA1, SHA256 and SHA512](../images/rufus/rufus-checksums.png)

**Persistence** keeps your changes between sessions. Leave it off for forensic work: you want the same clean environment every time. Kali also does not officially support making it with the Rufus slider.

**Advanced drive properties**

| Option | What it does | Choose |
| --- | --- | --- |
| List USB Hard Drives | Also shows external hard drives in **Device**. Rufus warns that you use this at your own risk. | **Off.** This keeps your evidence drive out of the list. |
| Add fixes for old BIOSes | Adds a small hidden partition for some older computers | Off. Try it only if an old computer will not start from the stick. |
| Enable runtime UEFI media validation | Checks the files on the stick each time it starts. Found in recent versions. | Leave off |

**Advanced format options**

| Option | What it does | Choose |
| --- | --- | --- |
| Quick format | Skips a slow full erase | On |
| Create extended label and icon files | Gives the stick a nicer name and icon in Windows | Either. It makes no difference here. |
| Check device for bad blocks | Tests the stick for faults. Slow. | Off, unless the stick has failed before |

#### Step 3: Decide between MBR and GPT

A partition scheme is the table of contents of a drive. The right one depends on the computer you will **start**, which is why no single answer fits everyone.

| The computer to be started | Partition scheme | Target system that Rufus shows |
| --- | --- | --- |
| Legacy BIOS only | **MBR** | BIOS or UEFI |
| UEFI with CSM available (supports both) | **MBR** | BIOS or UEFI |
| You do not know, or it will be used on several computers | **MBR** | BIOS or UEFI |
| UEFI only, CSM off or missing | Try **MBR** first. If the stick is not recognised, make it again with **GPT**. | BIOS or UEFI for MBR, UEFI (non CSM) for GPT |

- **BIOS or UEFI** means the stick is prepared for both kinds.
- **UEFI (non CSM)** means it will only start in true UEFI mode. A computer in legacy mode will not start from it.
- **BIOS (or UEFI-CSM)** appears for images that can only start the old way. If you see it with a Kali live ISO, check that you selected the right file.

**If the computer supports both**, start the stick in UEFI mode if its internal disk uses UEFI. The menu often lists the same stick twice, once with **UEFI** in front of the name. For imaging, either works as long as Kali starts and can see the disk. Record which one you used.

**These choices only matter if you write in ISO mode.** Read the next step before spending long on them.

#### Step 4: Press START and answer the questions

The questions depend on the image. These are the ones you may meet:

| Message | What it means | Your answer |
| --- | --- | --- |
| **Download required** (Syslinux or GRUB) | Rufus needs a small matching file to make the stick start | **Yes**, if you are online |
| **ISOHybrid image detected** | The image can be written in two ways | **Write in DD Image mode**, then OK. The reason is below. |
| **Multiple partitions detected** | The stick has more than one section, and all of them will be erased | Confirm that it is the right stick, then OK |
| **WARNING: ALL DATA ON DEVICE … WILL BE DESTROYED** | Your last chance to stop | Read the device name and letter. **OK** only if it is your stick, otherwise **CANCEL**. |
| The image is too big, or appears **truncated** | The stick is too small, or the download is incomplete | Cancel. Use a larger stick, or check the hash and download again. |

#### ISO Image mode or DD Image mode?

| | ISO Image mode | DD Image mode |
| --- | --- | --- |
| What happens | Rufus formats the stick and copies the files onto it | Every byte of the image is copied exactly as it is |
| Your choices in 6, 7, 9, 10 and 11 | Used | **Ignored.** The image brings its own layout. |
| Afterwards in Windows | Looks like an ordinary stick | May look much smaller, or Windows may offer to format it |
| Recommended by | Rufus, because the stick stays fully usable | **Kali**, because ISO mode may work on fewer computers |

The two projects disagree, and both have a point. Rufus speaks for ordinary use of the stick. Kali speaks for its own image. This guide follows Kali, because a stick that is an exact copy of a verified image is also easier to explain.

**Use DD mode first. Try ISO mode when:**

- the computer does not recognise the DD stick, and you want to try GPT, which is only possible in ISO mode
- DD mode fails while writing
- you must keep other files on the same stick, which is best avoided for forensic work

Sometimes Rufus does not ask, and says that DD mode will be enforced. That is fine.

#### Step 5: Wait, then eject

1. The green bar fills. The time depends mostly on the stick. Do not unplug it or press CANCEL: an interrupted stick may not work until it is made again.
2. When it finishes, **Status** returns to **READY**.
3. If Windows says the drive must be formatted before you can use it, choose **Cancel**. Windows cannot read the Linux parts of the stick, and formatting would erase your work.
4. Press **CLOSE**, choose **Safely Remove Hardware** in the taskbar, and unplug the stick.
5. Label it with the Kali version and the date.

Your antivirus may complain about files on the stick. Kali says to expect this, because security tools look like threats. That is only a safe assumption if the hash matched.

### Alternative: balenaEtcher

Etcher runs on Windows, macOS and Linux, asks for very little, and checks what it has written.

1. Download it from [etcher.io](https://etcher.io/) and open it.
2. Click **Flash from file** and choose the Kali ISO.
3. Click **Select target** and tick your USB stick. Check the name **and** the size.
4. **This is the step that erases the stick.** Click **Flash!** and allow the change if your system asks.
5. Wait for it to write and then check the stick. Do not skip the check.
6. When it reports success, eject the stick.

There is nothing to decide about partition schemes or file systems, because Etcher writes the image exactly as it is, like DD mode in Rufus.

### On Linux

1. **Without** the stick plugged in, list the disks:

   ```bash
   lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,MOUNTPOINTS
   ```

2. Plug in the stick and run the same command again. The new line is your stick, for example `sdb`.
3. If anything is shown under `MOUNTPOINTS` for it, unmount it, for example `sudo umount /dev/sdb1`.

> [!WARNING]
> **The next command erases whatever you name after `of=`, without asking.** Name the wrong disk and its contents are gone. Read the line twice.

4. Replace `sdX` with your stick. Use the whole device (`sdb`), not a partition (`sdb1`):

   ```bash
   sudo dd if=kali-linux-2026.4-live-amd64.iso of=/dev/sdX conv=fsync bs=4M status=progress
   ```

| Part | Meaning |
| --- | --- |
| `sudo` | Run with administrator rights |
| `if=` | Input: the file to read |
| `of=` | Output: the device to **overwrite** |
| `conv=fsync` | Do not finish until everything is really on the stick |
| `bs=4M` | Copy 4 MB at a time |
| `status=progress` | Show progress |

It ends with lines counting the records in and out and the bytes copied. Then run `sudo eject /dev/sdX`.

## 5. Start the computer from the USB

**In short:** you change one setting, press one key at the right moment, and choose forensic mode.

![With the computer off, turn off Secure Boot, choose the USB from the boot menu, and choose forensic mode. If Windows starts instead, switch off at once and record what happened.](../images/imaging/overview/05-start-kali.svg)

*From official documentation, not run for this guide.*

> [!CAUTION]
> **If the evidence computer is switched on when you find it, do not simply switch it off.** Memory and running programs are lost at that moment, and an unlocked encrypted disk locks itself again. Decide first whether you need to capture memory, and whether the disk can be read later without a password. Follow your organisation's procedure and record the decision. [Volatility 3](../tools/volatility3.md) explains what memory can tell you, and [If the disk is encrypted](#if-the-disk-is-encrypted) explains why this is often the best chance of getting the key.

### Step 1: Turn off Secure Boot

Secure Boot is a safety feature in UEFI computers. It only starts software that carries an approved signature. The Kali kernel, the core of the system, is not signed, so Kali will not start while Secure Boot is on. You turn it off for the imaging, and turn it on again when you finish.

**Which computer?** The one you will start from the USB: your own for Route A, or the suspect computer for Route B. A computer that uses only Legacy BIOS does not have this setting, so go to step 2.

> [!WARNING]
> **Get the BitLocker recovery key before you change this.** BitLocker, the encryption built into Windows, can notice the change and [ask for its recovery key](https://www.msi.com/faq/faq-8661) the next time Windows starts. Without the key, the owner may be locked out.
>
> - **Your own computer (Route A):** save the key first. You can also pause BitLocker by running `Suspend-BitLocker -MountPoint "C:" -RebootCount 0` in PowerShell as administrator. It stays paused until you resume it.
> - **The suspect computer (Route B):** do not start Windows to look for the key. Ask the owner or the IT team. Section 10 lists [where keys are kept](#where-to-get-the-key).

1. With the computer off, switch it on and press the **firmware settings** key repeatedly, straight away. The keys are in the table in step 2.
2. **Photograph the current settings** before you touch anything: Secure Boot, the boot mode, the boot order, and the date and time.
3. Find **Secure Boot**. It is usually under **Security**, **Boot** or **Authentication**.
4. Set it to **Disabled**.
   - If the setting is grey, some computers need a supervisor password to be set first. Record it if you set one, and remove it afterwards.
   - Do **not** choose an option that clears or deletes the Secure Boot keys. You only want to switch the feature off.
   - Do not change the boot mode, the TPM or the storage settings.
5. Choose **Save and Exit**. The computer restarts immediately, so have the USB inserted and be ready to press the boot menu key. Otherwise the installed system may start.
6. Write in your notes: *Secure Boot was on. Turned off at (time) by (name). **To be turned back on after imaging.***

If it was already off, record that too, and leave it off when you finish.

### Step 2: Start Kali

1. With the computer **off**, insert the Kali USB. For Route B, do not connect the evidence drive yet.
2. Switch on and press the boot menu key repeatedly, straight away.

   | Brand | Boot menu | Firmware settings |
   | --- | --- | --- |
   | Dell | F12 | F2 |
   | HP | Esc, then F9 | Esc, then F10 |
   | Lenovo | F12, or the small Novo button on some laptops | F1 or F2 |
   | Acer | F12, which may first need enabling in the settings | F2 or Del |
   | ASUS | Esc on laptops, F8 on desktops | F2 or Del |
   | MSI | F11 | Del |
   | Samsung | Esc or F12 | F2 |
   | Mac with an Intel processor | Hold Option | |

   Keys differ between models, so look for a hint on the first screen, or check the manual beforehand. The University of Wisconsin keeps a [longer list](https://kb.wisc.edu/58779).

3. Choose the USB stick. It may be listed by brand, as **USB HDD**, or with **UEFI** in front.
4. When the Kali menu appears, choose the option for **forensic mode**. Kali's documentation calls it **Forensic mode live boot**, and the wording can vary between releases. **Do not choose an ordinary live option or anything containing Install.**

> [!WARNING]
> If you miss the key and Windows begins to load, the evidence disk may already have changed. Do not hide it. Write down the time and what happened. It is safer to rehearse the key on an identical model, or to use Route A.

**What forensic mode changes.** According to [Kali](https://www.kali.org/docs/general-use/kali-linux-forensics-mode/), the internal disk is not touched, no swap space on it is used (swap is disk space used as extra memory), and no drive is opened automatically, including USB drives you plug in. Kali also says not to take its word for this, and to test the tools yourself. Do that with a spare disk: record its hash, start forensic mode, shut down, and check that the hash is the same.

### Step 3: Confirm that Kali is running

You should see the Kali desktop. If it asks you to sign in, the default name and password are both `kali`. Open the **Terminal** and run:

```bash
cat /etc/os-release
cat /proc/cmdline
```

The first shows the Kali version, which belongs in your notes. The second shows the options Kali was started with. Kali's forensic option has traditionally included `noswap` and `noautomount`. If you see neither, you may be in the ordinary mode, so restart and choose again.

Then check that no swap is in use:

```bash
swapon --show
```

No output means none is in use.

### If it does not start

| What you see | Likely reason | What to try |
| --- | --- | --- |
| The stick is not in the boot menu | The port, the stick, or USB start-up is switched off | Try another port, directly on the computer. Look for **USB Boot** in the firmware settings. Test the stick on another computer. |
| **Secure Boot violation**, **Invalid signature**, or it returns to the menu | Secure Boot only allows approved software, and the Kali kernel is not signed for it | Go back to [step 1](#step-1-turn-off-secure-boot) and check that the change was saved |
| The screen says **BIOS/LEGACY BOOT OF UEFI-ONLY MEDIA** | A GPT stick was started in legacy mode | Choose the entry that begins with **UEFI**, or make the stick again with MBR |
| No bootable device | The stick and the firmware expect different modes | Compare [step 3 of section 4](#step-3-decide-between-mbr-and-gpt). Try the other entry for the same stick. |
| The installed system starts instead | The internal disk comes first in the boot order | Switch off at once and record it. Use the one-time boot menu rather than changing the saved order. |
| Kali starts loading, then stops | A bad copy, or a graphics problem | Check the ISO hash, make the stick again with the other tool, and try another stick |

## 6. Prepare before you copy anything

**In short:** you connect one disk at a time and write down which is which. This is where care pays off.

![Six steps in order. Record the item, check your tools, connect the source, identify it, check for encryption, and connect the destination last.](../images/imaging/overview/06-prepare.svg)

Do this in order. Most imaging mistakes happen here, not during the copy.

### Step 1: Record the item

Before connecting anything, write down:

- the case number and a unique number for this item
- the make, model and serial number of the computer **and** of its disk, from their labels
- its condition: damage, missing screws, stickers, whether it was on or off. Take photographs.
- the date, time and time zone
- who found it, who collected it, and everyone who has held it since, with times
- the time shown in the firmware settings, compared with a reliable clock. A wrong clock affects every date you find later.

The list of who held the item, and when, is the **chain of custody**. It lets you show that nobody could have interfered with it unnoticed.

### Step 2: Check your tools before the evidence is connected

*Checked on Ubuntu. From official documentation for Kali.*

```bash
which guymager dc3dd
dpkg-query -W guymager dc3dd
date
```

The first command prints where each program is, such as `/usr/bin/guymager`. The second prints their versions. If one is missing from the output, it is not installed.

If you need to install either of them, connect to the internet and install it **now**, before the source is attached:

```bash
sudo apt update
sudo apt install guymager dc3dd
```

Kali lists Guymager in its default set of tools, so it may already be there. In a live session, anything you install disappears when you switch off. If the clock is wrong, note the difference. The time appears in your logs.

Disconnect from the network when you have finished.

### Step 3: Connect the source, and only the source

**Route A**

1. With the write blocker switched off, connect the source disk to its **source** side.
2. Connect the other side to your computer, and switch the blocker on.
3. Check that its light or screen says that writing is blocked.

**Route B**

The source is already inside the computer. Move to step 4.

If you are not in forensic mode, the desktop may open a disk automatically as soon as it is connected. This is called **mounting**, and it can change the disk even if you open nothing. A write blocker stops those changes. Without one, only work in forensic mode.

### Step 4: Identify the source

```bash
lsblk -o NAME,SIZE,RO,MODEL,SERIAL,TYPE,MOUNTPOINTS
```

This only reads information. Here is how it might look. **This is an example made up to show how to read it, not a real result:**

```
NAME     SIZE RO MODEL             SERIAL        TYPE MOUNTPOINTS
sda    465.8G  1 EXAMPLE SSD 500G  EX500-000123  disk
├─sda1   100M  1                                 part
├─sda2    16M  1                                 part
└─sda3 465.6G  1                                 part
sdb     14.9G  0 EXAMPLE USB       USB-000456    disk
└─sdb1   4.9G  0                                 part /run/live/medium
```

| Column | How to read it |
| --- | --- |
| NAME | What Linux calls it **today**. `sda` is a whole disk, and `sda1` is one section of it. NVMe disks look like `nvme0n1`, with sections such as `nvme0n1p1`. |
| SIZE | Usually smaller than on the label. Makers count 1 GB as 1,000,000,000 bytes, and Linux here counts in units of 1,073,741,824. So a "500 GB" disk shows as 465.8G. |
| RO | `1` means Linux treats it as read only. Many write blockers cause this, but some do not, so a `0` is a reason to check the blocker rather than proof of a fault. |
| MODEL and SERIAL | Compare these with the label. **This is what identifies the disk.** An adapter or write blocker may show its own details instead. |
| MOUNTPOINTS | Must be **empty** for the source. In this example, `sdb` is the Kali USB. |

> [!WARNING]
> **Never choose a disk by its `/dev/sdX` name alone.** Names are given out in the order disks are found. The disk that was `sda` this morning can be `sdb` after a restart. Match the model, the serial number and the size every time you connect something or restart.

If the source **is** mounted, stop and record it, including the time. Then unmount it with `sudo umount` and the path shown, and note that the disk may have changed.

### Step 5: Check whether the disk is encrypted

Encryption scrambles the content of a disk so that it can only be read with a key. **You can still make a perfect image of an encrypted disk.** The hashes will match and Guymager will report success, but you will not be able to open the files inside without the key. It is far better to learn that now than back at the office.

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL /dev/SOURCE
```

Look at the `FSTYPE` column:

| You see | It means |
| --- | --- |
| `BitLocker` | Encrypted by Windows |
| `crypto_LUKS` | Encrypted by Linux |
| `apfs` | A Mac disk. It may be encrypted with FileVault, and this command does not tell you. |
| `ntfs`, `ext4`, `vfat`, `exfat` | That section is not encrypted as a whole. Single files or folders inside may still be. |
| Nothing | Empty, unknown, or encrypted by a program that leaves no label, such as VeraCrypt |

If the column is blank where you expected a name, `sudo blkid -p /dev/SOURCE3` asks one section directly, here the third.

*Tested* with a practice disk encrypted with LUKS: `blkid -p` reported `TYPE="crypto_LUKS"`, and `fls` from The Sleuth Kit refused to list files, saying `Encryption detected (LUKS)`. BitLocker and FileVault were not tested.

**If it is encrypted**, record the type, carry on with the image, and start looking for the key **today**. Computers are returned, accounts are closed and people leave. [If the disk is encrypted](#if-the-disk-is-encrypted) explains where to look and which tools can help.

### Step 6: Add a software block, if there is no hardware one

This asks Linux to refuse to write to the source. Replace `SOURCE` with the name you have just confirmed:

```bash
sudo blockdev --setro /dev/SOURCE
sudo blockdev --getro /dev/SOURCE
```

The second command should print `1`.

*Tested.* With this set on the practice disk, an attempt to write to it was refused with `Operation not permitted`. This is a useful extra, but it is still software. It is forgotten after a restart, an administrator can reverse it, and it is not equal to a hardware write blocker.

### Step 7: Connect the destination

1. Now connect the evidence drive. Run the `lsblk` command again. **The new line is your destination.** Write down its name, model, serial number and size beside those of the source.
2. In forensic mode it will not open by itself. Mount it, replacing `DEST1` with its partition, such as `sdc1`:

   ```bash
   sudo mkdir -p /mnt/EVIDENCE
   sudo mount /dev/DEST1 /mnt/EVIDENCE
   ```

3. Check the free space, and make a folder for the case:

   ```bash
   df -h /mnt/EVIDENCE
   sudo mkdir /mnt/EVIDENCE/PRACTICE-001
   ```

`df` lists the size, the space used and the space available. **Avail** must be larger than the source disk.

If you opened the drive from the desktop instead, its path is usually `/media/kali/` followed by its name. Use whichever path `lsblk` shows.

**Stop and check.** You should now be able to say, from your notes and not from memory: which device is the source, which is the destination, and which is the Kali USB.

## 7. Create the image with Guymager

**In short:** Guymager reads the whole disk and gives you two files: the image, and a report about how it was made.

![Guymager reads the evidence disk and creates two files, the E01 image and the info report. You set it up, pick the disk, fill in the form, start, and wait for the green light.](../images/imaging/overview/07-guymager.svg)

[Guymager](https://guymager.sourceforge.io/) is a free imaging program with an ordinary window. It reads the disk, writes the image, calculates the hashes and saves a report. It is the recommended method here because it shows you the model and serial number of the disk, and you never have to type a source and a destination that could be swapped.

*Tested on Ubuntu 24.04 with Guymager 0.8.13 and a virtual 200 MB disk. The pictures and results below are real.*

### Which format?

| | E01 (Expert Witness Format) | RAW (dd) |
| --- | --- | --- |
| What it is | The disk's data in a container, with case details and a hash | The disk's data and nothing else, bit for bit |
| Size | Usually smaller, because it is compressed | Always the full size of the disk |
| Case details | Stored inside | Must be kept in a separate file |
| Detects damage | Yes. Each block has its own checksum. | Only by comparing a hash you recorded |
| Opened by | Most forensic tools | Almost everything |
| Choose it when | You are doing a normal investigation, or space is limited | Another tool or team needs a plain copy, or you want the simplest format possible |

If you have no reason to prefer one, choose **E01**. Guymager's own site also lists the AFF format, which is switched off in its standard settings.

The practice disk shows the difference in size: 209,716,224 bytes became an E01 file of 672,496 bytes. It was almost empty, so do not expect the same from a disk in use.

### Step 1: Set it up for EnCase

EnCase is a widely used commercial forensic program. According to Guymager's own settings file, EnCase can show strange error messages when two details stored inside an E01 image are too long: the version of the imaging program (more than 11 characters) and the version of the operating system (more than 23). A setting called **AvoidEncaseProblems** keeps them short. It is **off** by default.

**Turn it on if anyone may open the image in EnCase**, including another team or the other side in a case. If you will only use Autopsy or The Sleuth Kit, you can leave it off. It makes no difference to RAW images.

1. **Close Guymager** if it is open. It only reads its settings when it starts.
2. Look at the current setting:

   ```bash
   grep "^AvoidEncaseProblems" /etc/guymager/guymager.cfg
   ```

   It should print `AvoidEncaseProblems      = off`.
3. Turn it on by adding one line to a second file, `local.cfg`:

   ```bash
   echo "AvoidEncaseProblems = on" | sudo tee -a /etc/guymager/local.cfg
   ```

   `tee -a` adds the line to the end of the file and creates the file if it does not exist. The line is printed back to you.

   **Why not edit `guymager.cfg` itself?** Its first lines ask you not to, because an update replaces that file and your change would be lost. Guymager reads `local.cfg` last, so what you put there wins.
4. Open Guymager (step 2), then confirm that it noticed:

   ```bash
   sudo grep "AvoidEncaseProblems" /var/log/guymager.log | tail -1
   ```

   The line should end with `AvoidEncaseProblems = YES`.

In a live session this change disappears when you switch off, so do it each time.

*Tested.* The same practice disk was imaged with the setting off and then on:

| | Off | On |
| --- | --- | --- |
| Program version stored in the E01 | `guymager 0.8.13-2build2` | `guymager 0.` |
| SHA-256 hash of the disk | `7893e437...` | `7893e437...`, the same |

So the setting shortens the label and does not touch the evidence. It does cut off the version number inside the image, but the full version is still in the `.info` file. Keep the two together, and record the setting in your notes. The images were not opened in EnCase for this guide.

### Step 2: Open it

Find **Guymager** in the applications menu, or run:

```bash
sudo guymager
```

It needs administrator rights to read whole disks.

### Step 3: Find the source

Each line is a disk. Compare the **Serial nr.**, **Model** and **Size** with your notes. If a disk you have just connected is missing, click **Rescan**.

**Hidden areas** tells you whether part of the disk has been set aside so that an ordinary computer cannot see it. If it reports one, record it and ask for advice before you continue. *Unknown* means that Guymager could not tell, which is common with USB adapters.

### Step 4: Right-click it and choose Acquire image

![The list of disks in Guymager, with a right-click menu showing Acquire image, Clone device, Abort and Info](../images/imaging/guymager-menu.png)

*The practice disk is `/dev/loop0`. It is virtual, so it has no serial number. The others belong to the test computer. A real disk normally shows its serial number and model.*

> [!WARNING]
> **Do not choose Clone device.** It copies one disk directly over another and erases the one it writes to. **Acquire image** creates a file.

### Step 5: Fill in the form

![The Acquire image window, filled in for the practice disk](../images/imaging/guymager-acquire.png)

| Field | What to enter |
| --- | --- |
| **File format** | **Expert Witness Format** for E01, or **Linux dd raw image** for RAW |
| **Split size** | Cuts the image into parts of this size. 2047 MiB is a cautious default that suits older drives and programs. Keep every part together. |
| **Case number**, **Evidence number** | The same as in your notes |
| **Examiner** | Your name |
| **Description** | What the item is, including the make and serial number of the disk |
| **Notes** | Anything unusual, and the write blocker you used |
| **Image directory** | Click **...** and choose your case folder on the **evidence drive** |
| **Image filename** | A name without an extension. Use letters, numbers and underscores only. |
| **Info filename** | Filled in to match. This is the report. |
| **Calculate MD5** and **SHA-256** | Tick both. SHA-256 is the stronger one. MD5 is still expected by some tools. |
| **Re-read source after acquisition for verification** | Reads the disk a second time to check that it gives the same data. Tick it for a healthy disk. **Leave it off for a failing one**, because it adds wear. |
| **Verify image after acquisition** | Reads the finished image back. Always tick it. |

**About the file name:** the first attempt used `PRACTICE-001_ITEM-01`, and Guymager stopped with a message headed **Special characters**. It does not accept hyphens there and offered `PRACTICE001_ITEM01`. The case number and the folder may contain hyphens.

Read the **Image directory** once more, then click **Start**. If Guymager says that there is not enough space, stop and use a larger drive.

### Step 6: Watch it

**State** changes from **Idle** to **Running**. **Bad sectors** counts parts that could not be read. **Time remaining** is an estimate. Verification comes after the copy and can take as long again.

Do not let the computer sleep, and do not unplug anything.

### Step 7: Check the result

![Guymager showing a green light and the words Finished, Verified and ok](../images/imaging/guymager-finished.png)

You want a green light and **Finished - Verified & ok**. Any other wording means that something needs explaining before you rely on the image.

There are now two kinds of file in your folder:

| File | What it is |
| --- | --- |
| `PRACTICE001_ITEM01.E01` | The image. A larger disk continues in `.E02`, `.E03` and so on. |
| `PRACTICE001_ITEM01.info` | The report, as plain text |

These lines are from the report of the practice disk:

```
No bad sectors encountered during acquisition.
No bad sectors encountered during verification.
State: Finished successfully

SHA256 hash                : 7893e43748b31d16fc4e74ffc2170536770ef372d230154fd43081492a6a4d05
SHA256 hash verified source: 7893e43748b31d16fc4e74ffc2170536770ef372d230154fd43081492a6a4d05
SHA256 hash verified image : 7893e43748b31d16fc4e74ffc2170536770ef372d230154fd43081492a6a4d05
Source verification OK. The device delivered the same data during acquisition and verification.
Image verification OK. The image contains exactly the data that was written.

Acquisition started : 2026-12-30 14:27:59 (ISO format YYYY-MM-DD HH:MM:SS)
Ended               : 2026-12-30 14:28:02 (0 hours, 0 minutes and 2 seconds)
```

The three hashes match: the disk as it was first read, the disk when it was read again, and the image. Copy the SHA-256 hash, both times and the number of bad sectors into your notes, and keep the `.info` file with the image.

## 8. Alternative: the command line

**In short:** the same job as section 7, typed as one line. If you used Guymager, go straight to [section 9](#9-verify-the-image).

![The command dc3dd reads from the disk named after if and writes to the file named after of. Swapping the two overwrites the evidence.](../images/imaging/overview/08-command-line.svg)

Use this when Guymager is not available, or when you need every step in a script. It is **not** the best place to start, because the commands do exactly what you type and never ask whether you are sure.

| | `dd` | `dc3dd` |
| --- | --- | --- |
| What it is | The standard Linux copying command | A version of `dd` with forensic features added |
| Hashes while copying | No | Yes |
| Writes a log | No | Yes |
| Damaged sectors | Stops, unless you add options | Continues, fills the gaps with zeros and counts them |
| Installed on | Nearly every Linux system | May need installing |

If you have the choice, use `dc3dd`.

> [!WARNING]
> **`if=` is the evidence. `of=` is written to.** If you swap them, the command overwrites the evidence and there is no way back. Before you press Enter, compare both names with the `lsblk` output and read the line aloud, or ask a colleague to check it.

### With dc3dd

```bash
sudo dc3dd if=/dev/SOURCE of=/mnt/EVIDENCE/PRACTICE-001/device_image.dd hash=sha256 log=/mnt/EVIDENCE/PRACTICE-001/acquisition.log
```

**This will not work as it stands, on purpose.** `/dev/SOURCE` and the folder are placeholders. Replace them with the device you identified in section 6 and with your own path, such as `/media/kali/EVIDENCE/` if that is where your drive is.

| Part | Meaning |
| --- | --- |
| `sudo` | Run with administrator rights, needed to read a whole disk |
| `if=/dev/SOURCE` | Input: the **whole** disk (`sda`), not one section (`sda1`) |
| `of=...device_image.dd` | Output: the image file on the evidence drive |
| `hash=sha256` | Calculate this hash while reading. `md5`, `sha1` and `sha512` also work. |
| `log=...acquisition.log` | Save a record of what happened |

*Tested on the practice disk.* These are the main lines of the log:

```
dc3dd 7.2.646 started at 2026-12-30 14:30:41 +0300
command line dc3dd if=/dev/loop1 of=EVIDENCE/device_image.dd hash=sha256 log=EVIDENCE/acquisition.log
device size: 409602 sectors (probed),      209,716,224 bytes
sector size: 512 bytes (probed)
   209716224 bytes ( 200 M ) copied ( 100% ), 0.902361 s, 222 M/s

input results for device `/dev/loop1':
   409602 sectors in
   0 bad sectors replaced by zeros
   7893e43748b31d16fc4e74ffc2170536770ef372d230154fd43081492a6a4d05 (sha256)

output results for file `EVIDENCE/device_image.dd':
   409602 sectors out

dc3dd completed at 2026-12-30 14:30:41 +0300
```

Read it with these questions:

1. Does it end with **completed**, and not **failed**?
2. Is **sectors in** the same as **sectors out**?
3. How many **bad sectors** were there?
4. Does the size match the disk?

**What the hash covers.** With `hash=`, the hash is of the data as it was **read**. It does not prove what was **saved**. Either check the image afterwards (section 9), or replace `of=` with `hof=`, which reads the saved file back and compares it. In the test, `hof=` added a line beginning `[ok]` followed by the hash.

**Versions differ.** The installed package was numbered 7.3.1, but the program called itself 7.2.646. Record what `dc3dd --version` prints, and read `dc3dd --help` on your own system before relying on an option. Useful ones include `ofs=` with `ofsz=` to split the image, and `rec=off` to stop at the first damaged sector.

### With dd

```bash
sudo dd if=/dev/SOURCE of=/mnt/EVIDENCE/PRACTICE-001/device_image.dd bs=4M status=progress
sudo sha256sum /dev/SOURCE /mnt/EVIDENCE/PRACTICE-001/device_image.dd
```

The first line copies. The second reads both and prints their hashes, which must match. `dd` keeps no log, so record the command, the times and the output yourself.

*Tested.* On the healthy practice disk, the image matched the source.

**A trap in many guides.** You will often see `conv=noerror,sync` recommended for damaged disks. It continues after an error, but `sync` also fills every short block with zeros. When it was tested here with `bs=4M` on a disk with **no** damage, the image came out at 213,909,504 bytes instead of 209,716,224, and its hash did not match. For a disk with bad sectors, use `dc3dd` or Guymager, or see [damaged disks](#situations-that-need-more-than-this-page).

## 9. Verify the image

**In short:** two codes, one from the disk and one from the image. If they are identical, so is the data.

![Calculate the hash of the evidence disk and the hash of the image, and compare them. If they are the same, record it. If not, keep the image, find out why, and image again.](../images/imaging/overview/09-verify.svg)

A copy that you have not checked is only a hope. Cables fail, drives fill up, and disks give errors.

### A RAW image

*Tested.*

```bash
cd /mnt/EVIDENCE/PRACTICE-001
sha256sum device_image.dd
```

It prints the hash and the name of the file:

```
7893e43748b31d16fc4e74ffc2170536770ef372d230154fd43081492a6a4d05  device_image.dd
```

Compare it with the hash in the acquisition log. Then save it to a file, so that you or anyone else can repeat the check in one command:

```bash
sha256sum device_image.dd | sudo tee device_image.dd.sha256
sha256sum -c device_image.dd.sha256
```

The second line should print `device_image.dd: OK`. Changing a single byte in a spare copy of the image produced a completely different hash.

### An E01 image

*Tested.* `ewfverify` is in the package `ewf-tools` (`sudo apt install ewf-tools`).

```bash
ewfverify -d sha256 PRACTICE001_ITEM01.E01
```

It recalculates the hash of the data inside and compares it with the stored one. You want the last line to say `ewfverify: SUCCESS`. When one byte of a test copy was changed, it reported the damaged sectors and ended with `ewfverify: FAILURE`.

Two details can confuse people:

- **Running `sha256sum` on the `.E01` file gives a different hash from the one in the report.** That is correct. One is the hash of the container, and the other is of the disk inside it. Record both, and label them clearly.
- Guymager stored only the MD5 hash inside this E01. The SHA-256 hash is in the `.info` file, which is another reason to keep it.

### What to record

| Record | Where it is |
| --- | --- |
| Start and end times, with the time zone | `.info` file or `dc3dd` log |
| Hash of the source and of the image, and the type of hash | The same |
| Number of bad sectors, and where they were if it is shown | The same |
| Name and version of the tool, and the exact command | The same, and your notes |
| Kali version | `cat /etc/os-release` |
| Secure Boot: as found, when it was turned off, and when it was turned back on | Your notes and photographs |
| Whether the disk is encrypted, and with what | Your notes |
| Guymager settings you changed, such as `AvoidEncaseProblems` | Your notes |
| Write blocker make, model and serial number, or why none was used | Your notes |
| Anything that went wrong, and what you did about it | Your notes |

Keep the original logs unedited beside the image. If you want to add something, put it in your own notes.

### What a matching hash does not prove

It shows that the copy is the same as the data that was read. It does not show that:

- it was the right disk
- nobody changed the disk before you received it
- the whole disk was read, if it has hidden areas or bad sectors
- the rest of your process was sound

Those rest on your notes, photographs and chain of custody.

## 10. Work with the image

**In short:** you put the original and the first image away safely, and only ever open a copy.

![The original disk is sealed, the master image is locked away, and only a verified working copy is analysed.](../images/imaging/overview/10-after.svg)

### Step 1: Finish safely

```bash
sync
sudo umount /mnt/EVIDENCE
```

`sync` finishes any writing still waiting. After `umount`, the evidence drive can be unplugged. For Route A, shut Kali down before you disconnect the source. Seal and store the original, and update the chain of custody.

### Step 2: Turn Secure Boot back on

**Do not skip this.** A computer left with Secure Boot off is less protected, and you have changed something that belongs to someone else. *From official documentation, not run for this guide.*

1. Shut Kali down fully, and remove the Kali USB and the evidence drive.
2. Switch on and press the firmware settings key straight away, as in [section 5](#step-1-turn-off-secure-boot).
3. Set **Secure Boot** to **Enabled**. If the computer will not accept it, look for an option to **restore factory keys** or **reset to default keys**. Choose restore or reset, never clear.
4. Compare every other setting with your photographs, and put back anything that differs. Remove a supervisor password if you set one.
5. Choose **Save and Exit**.
   - **Suspect computer:** switch it off before the installed system starts, by holding the power button if necessary. If the disk is still inside, it is evidence.
   - **Your own computer:** let Windows start. Press **Windows + R**, type `msinfo32`, and check that **Secure Boot State** says **On**. If you paused BitLocker, run `Resume-BitLocker -MountPoint "C:"` in PowerShell as administrator.
6. Finish the entry in your notes: *Secure Boot turned back on at (time) by (name).* Photograph the setting.

If Secure Boot was **off** when you received the computer, leave it off. The aim is to return it as you found it.

### Step 3: Make a working copy

1. Copy the image to a second drive, on another computer.
2. Check the hash of the copy.
3. Put the first image away as the master. Analyse only the copy.

Keep the master on an encrypted or locked-away drive, limit who can reach it, and record who does.

### Step 4: Open it in Autopsy

*From official documentation, not run for this guide.*

1. Open [Autopsy](../tools/autopsy.md) and choose **New Case**. Give it a name and a folder, and click **Next**.
2. Enter the case number and your name, and click **Finish**.
3. In **Add Data Source**, keep the suggested host and click **Next**.
4. Choose **Disk Image or VM File** and click **Next**.
5. Click **Browse** and select your file:
   - for E01, the **first** part, ending in `.E01`. Autopsy finds the rest.
   - for RAW, the `.dd` file. Paste the SHA-256 hash from your notes into its box.
6. Set the time zone of the computer that the disk came from, and click **Next**.
7. Choose the checks to run. Include **Data Source Integrity**, which checks the hash again.

[The Autopsy page](../tools/autopsy.md#step-3-add-the-evidence) shows each window and explains what to do next.

### Step 5: Or look at it with The Sleuth Kit

*Tested.* The Sleuth Kit is a set of commands that read an image without mounting it. Install it with `sudo apt install sleuthkit`. The same commands work on `.dd` and `.E01` files.

First, find where the partitions begin:

```bash
mmls PRACTICE001_ITEM01.E01
```

```
002:  000:000   0000002048   0000409599   0000407552   Win95 FAT32 (0x0c)
```

The partition begins at sector **2048**. Give that number to the next command to list its files:

```bash
fls -r -o 2048 PRACTICE001_ITEM01.E01
```

```
r/r 4:	notes.txt
r/r * 5:	_raft.txt
r/r 6:	diagram.png
```

The `*` marks a **deleted** file. It was called `draft.txt`, and the first letter is lost because this file system overwrites it when a file is deleted. The number `5` lets you read what it contained:

```bash
icat -o 2048 PRACTICE001_ITEM01.E01 5
```

```
Draft list of accounts. To be deleted.
```

An ordinary copy of the files would have missed this. The image did not.

### If the disk is encrypted

*From official documentation, not run for this guide.*

An image of an encrypted disk is complete and correct, but unreadable. To see the files, you need the key, or something that unlocks it such as the password. Only do this with written authority that covers unlocking the disk as well as copying it.

![Look for the key in order: first, act if the computer is still unlocked, then ask for the key, then try the tools. With a key, unlock a working copy as read only. With no key, keep the image and report that the content could not be examined.](../images/imaging/overview/10b-encrypted.svg)

#### Where to get the key

Always ask before you attack. A key that someone hands over takes minutes. Guessing a password can take months and still fail.

| Encryption | What unlocks it | Where it is usually kept |
| --- | --- | --- |
| **BitLocker** (Windows) | A 48-digit **recovery key**, or the user's password, PIN or start-up USB | Company computers: **Microsoft Entra ID** or **Active Directory**, through the IT team. Personal computers: the owner's **Microsoft account**. Also a printed page, a saved text file or a USB stick. |
| **FileVault** (Mac) | The password of a user on that Mac, or a **recovery key** made of letters and numbers | Company Macs: the **device management system**, through the IT team. Personal Macs: written down by the owner, or recovery through the owner's Apple Account. |
| **LUKS** (Linux) | A passphrase or a key file | The person who set it up, the company's password store, or a separate USB stick |
| **VeraCrypt** and similar | A password, sometimes with a key file | The person who created it |
| Other company products | A recovery key or an administrator's login | The product's management server, through the IT team |

Three practical points:

- **Match the key to the disk.** One account can hold several BitLocker keys. The recovery screen shows a **key ID**, and the right key has the same ID.
- **Microsoft cannot recreate a lost BitLocker key.** If nobody saved it, there is nobody to ask.
- **Looking in someone's account needs its own permission.** Authority to copy a computer does not automatically cover their Microsoft or Apple account.

#### If the computer is still on and unlocked

This is your best opportunity, because the key is in memory and the files are open. Before anyone switches it off, and within your authority:

1. **Capture the memory.** Some tools can find the key in it later.
2. On Windows, an administrator can display the recovery key. In PowerShell as administrator:

   ```powershell
   (Get-BitLockerVolume -MountPoint C).KeyProtector
   ```

   Record the **RecoveryPassword** and its ID.
3. Consider copying the files, or imaging the unlocked volume, while it is open.

Each of these changes the computer slightly. Write down what you ran, when, and why it was necessary.

#### Can forensic tools find the key?

**Sometimes.** No tool simply breaks modern encryption. They work around it in one of these ways:

| Way | What it needs | Tools that offer it |
| --- | --- | --- |
| **Find the key in memory** | A memory capture taken **while the disk was unlocked** | [MemProcFS](https://github.com/ufrisk/MemProcFS/wiki/FS_BitLocker) (free, BitLocker only), [Passware Kit Forensic](https://support.passware.com/hc/en-us/articles/221742908-Does-Passware-Kit-work-with-Hard-Drive-encryption), [Elcomsoft Forensic Disk Decryptor](https://www.elcomsoft.com/efdd.html) |
| **Find the key in a hibernation file** (memory saved to disk when Windows hibernates) | A hibernation file you can read. If it is on the encrypted disk itself, it is normally locked too. | Passware Kit Forensic, Elcomsoft Forensic Disk Decryptor |
| **Use a key left on the disk** | BitLocker that was paused or never fully switched on. It leaves a **clear key** on the disk, so no password is needed. | Autopsy 4.22 or later on Windows, `dislocker` |
| **Guess the password** | A weak password, and time | [hashcat](https://hashcat.net/hashcat/) and John the Ripper (free), Passware Kit Forensic, Elcomsoft Distributed Password Recovery |
| **Attack the hardware** | The original computer, and a supported model | Specialist products and laboratories |

Passware and Elcomsoft are commercial products. The table repeats what their makers say, and this guide has not tested them.

**Be realistic about guessing.** It works on short or reused passwords, especially when you have a list of the person's other passwords. A long random password, or the 48-digit recovery key, cannot be guessed in any useful time. If there is no key, no memory capture and a strong password, the honest finding is that the content could not be examined. Keep the image: a key may turn up later.

#### Once you have the key

Always unlock a **working copy**, never the original or the master image.

- **BitLocker in Autopsy, on Windows:** version 4.22 and later can unlock it. [Enter the recovery key when you add the image](https://www.autopsy.com/?p=19067). This is the simplest route.
- **BitLocker on Kali:** `dislocker` opens a RAW image. Find the start of the partition with `mmls`, then multiply that number by 512, because `-O` counts in bytes. In this example the partition starts at sector 239616:

  ```bash
  sudo apt install dislocker
  sudo mkdir -p /mnt/unlocked /mnt/files
  sudo dislocker -r -V device_image.dd -O $((239616*512)) -p -- /mnt/unlocked
  sudo mount -o ro,loop /mnt/unlocked/dislocker-file /mnt/files
  ```

  `-r` means read only, and `-p` asks for the recovery key without showing it in your command history. The second mount opens the files, also read only.
- **LUKS on Kali:** run `sudo cryptsetup open --readonly` with the partition and a name of your choice, and enter the passphrase. The unlocked disk appears under `/dev/mapper/`.

In your notes, record where the key came from, who gave it to you, when, and which image you used it on. **Treat the key as evidence.** Do not put it in the report or in an email.

### Other tools

[Plaso](../tools/plaso.md) can read a disk image and build a timeline from it. Event logs taken from the image can go to [Hayabusa](../tools/hayabusa.md).

## 11. When something goes wrong

**In short:** find the stage where you are stuck, check that first, then use the table for the details.

![Four stages where you may be stuck, and the first thing to check for each: starting Kali, finding the disk, making the image, and using the image.](../images/imaging/overview/11-troubleshoot.svg)

| Problem | Possible cause | What to do |
| --- | --- | --- |
| The Kali USB does not start | Boot mode, Secure Boot, or a bad copy | See [If it does not start](#if-it-does-not-start) |
| The source disk is not listed | A loose cable, a blocker without power, or an unsuitable adapter | Check power and cables, then run `lsblk` again or click **Rescan**. `sudo dmesg \| tail -30` shows recent messages about devices. |
| The internal disk is missing on a newer laptop | The storage controller is in RAID or Intel RST mode, which Linux may not be able to read | Record the current setting before considering any change. Prefer to remove the disk. |
| Not enough space | The image is larger than the free space | Use a larger drive and start again. Do not delete other evidence to make room. |
| The `dc3dd` log ends with **failed** | The drive filled up, was disconnected, or gave an error | The image is incomplete. Keep the log, fix the cause and start again under a new name. |
| Bad sectors, or very slow reading | A failing disk | Stop repeating the attempt, because each one can make it worse. Record the errors and see [damaged disks](#situations-that-need-more-than-this-page). |
| The image is fine, but no files can be seen | The disk is encrypted | See [If the disk is encrypted](#if-the-disk-is-encrypted). |
| EnCase shows strange errors when opening the E01 | Version details that are too long for it | Turn on [AvoidEncaseProblems](#step-1-set-it-up-for-encase) and image again, or export a new E01 from the verified image with another tool |
| Windows asks for a BitLocker recovery key afterwards | Secure Boot or the boot settings changed | [Put the settings back](#step-2-turn-secure-boot-back-on) first, then restart. If it still asks, enter the key. |
| The hashes do not match | An error while copying, a failing disk, or something wrote to the source | Do not use the image yet. Keep it, record both hashes, check the cables and the blocker, and create a second image under a new name. Explain the difference in your notes. |
| Guymager is not installed, or `apt` cannot find it | No connection, or an old package list | Run `sudo apt update` and try again. Check the [Kali package page](https://www.kali.org/tools/guymager/). Otherwise use `dc3dd`. |
| Guymager refuses the file name | Hyphens or other special characters | Use letters, numbers and underscores |
| **Permission denied** | The command needs administrator rights | Put `sudo` in front |
| **Read-only file system** when saving | The destination is mounted as read only, or it is connected through the write blocker | The evidence drive must be connected directly. **First make sure that you are not trying to write to the source.** |

*Tested:* a drive that was too small really did stop `dc3dd` part of the way through. It left a file that looked like an image, and only the log said `failed`. Always read the last line.

## 12. Points that matter in a real case

**In short:** a finding stands on five things. The tools only give you one of them.

![Five things support a reliable finding: the right disk, unchanged, accounted for, copied exactly, and recorded.](../images/imaging/overview/12-reliable.svg)

- **Leave the original alone.** If it changes, someone may reasonably ask what else changed, and you cannot copy it afresh.
- **Prefer a hardware write blocker.** It works even when the software, or the person, makes a mistake. Test yours regularly. NIST publishes [test reports](https://www.nist.gov/itl/ssd/software-quality-group/computer-forensics-tool-testing-program-cftt/cftt-technical/hardware) for many models.
- **Do not treat a live USB as a write blocker.** It avoids starting the installed system. It does not make the disk impossible to change.
- **Keep the chain of custody complete.** A perfect image of an item that nobody can account for may be worth very little.
- **Identify the disk twice.** An image of the wrong disk can pass every other check on this page.
- **Keep the logs.** They are your evidence of what happened, long after you have forgotten the details.
- **Work on a verified copy.** Tools fail and people make mistakes. The master stays untouched.
- **Have your findings checked.** Confirm important results with a second tool, and ask another examiner to repeat them.

### Situations that need more than this page

| Situation | Why it is different |
| --- | --- |
| **Encryption** (BitLocker, FileVault, LUKS) | You can image the disk, but its content stays locked without the key. See [If the disk is encrypted](#if-the-disk-is-encrypted). |
| **Damaged disks** | Repeated reading can finish them off. [GNU ddrescue](https://www.gnu.org/software/ddrescue/) copies the good areas first. If you hear clicking, switch it off and contact a recovery laboratory. |
| **SSDs** | They tidy up deleted data on their own whenever they have power. A write blocker cannot stop that, so deleted files may vanish and a second hash may differ. Image them promptly and explain it in your notes. |
| **RAID** (several disks acting as one) | Image every disk separately, and record their order and the controller settings. |
| **Phones, tablets and newer Macs** | Their storage is encrypted and tied to the device. They need other tools and methods. |
| **Servers and cloud systems** | It may not be possible to switch them off, or there may be no disk to remove. |

This page explains a technique. It does not replace your organisation's procedures or the law where you work.

## 13. References

**Kali Linux**

- [Download Kali](https://www.kali.org/get-kali/)
- [Which image should I download?](https://www.kali.org/docs/introduction/what-image-to-download/)
- [Download and verify images securely](https://www.kali.org/docs/introduction/download-official-kali-linux-images/)
- [Make a live USB on Windows](https://www.kali.org/docs/usb/live-usb-install-with-windows/) and [on Linux](https://www.kali.org/docs/usb/live-usb-install-with-linux/)
- [Forensic mode](https://www.kali.org/docs/general-use/kali-linux-forensics-mode/)

**Tools**

- [Rufus](https://rufus.ie) and its [questions and answers](https://github.com/pbatard/rufus/wiki/FAQ)
- [balenaEtcher](https://etcher.io/)
- [Guymager](https://guymager.sourceforge.io/), and [on Kali](https://www.kali.org/tools/guymager/)
- [dc3dd on Kali](https://www.kali.org/tools/dc3dd/)
- [Autopsy user guide](https://sleuthkit.org/autopsy/docs/user-docs/latest/)

**Secure Boot and encryption**

- [Microsoft: Windows and Secure Boot](https://support.microsoft.com/en-us/windows/secure-boot-overview-a8ff1202-c0d9-42f5-940f-843abef64fad)
- [Microsoft: find your BitLocker recovery key](https://support.microsoft.com/en-us/windows/6b71ad27-0b89-ea08-f143-056f5ab347d6)
- [Microsoft: BitLocker recovery process for organisations](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/recovery-process)
- [Apple: FileVault recovery options](https://support.apple.com/en-me/guide/mac-help/mh35881/mac)
- [dislocker on Kali](https://www.kali.org/tools/dislocker/)

**Handling digital evidence**

- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://doi.org/10.6028/NIST.SP.800-86)
- [NIST IR 8387: Digital Evidence Preservation](https://doi.org/10.6028/NIST.IR.8387)
- [NIST Computer Forensics Tool Testing Program](https://www.nist.gov/itl/ssd/software-quality-group/computer-forensics-tool-testing-program-cftt)
