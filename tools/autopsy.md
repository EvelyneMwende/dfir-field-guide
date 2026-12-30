# Autopsy

> **The question it answers:** What is on this disk?

| | |
| --- | --- |
| Version described | 4.23.1 |
| Licence | Apache 2.0. Some included libraries have other open source licences. |
| Official site | [autopsy.com](https://www.autopsy.com) |
| Installation tested on | **Not tested** |
| Exercise tested on | **Not tested** |

> **Where this page comes from.** These steps were taken from the official Autopsy guide on 30 December 2026 and have not been run for this guide. The pictures also come from the [official guide](https://sleuthkit.org/autopsy/docs/user-docs/latest/), copyright Sleuth Kit Labs, [CC BY-SA 3.0 US](https://creativecommons.org/licenses/by-sa/3.0/us/). Some show older versions, so your screen may look slightly different.

## 1. What it is

Autopsy examines a copy of a disk. You open the copy, and Autopsy shows you its files in an ordinary window, including many that were deleted. While you look around, it works in the background: it collects web history, recent documents, attached USB devices and much more, and groups them for you.

Underneath, it uses **The Sleuth Kit**, a well-known set of forensic commands. Autopsy gives you that power without the command line, which makes it a good first forensic tool.

You would use it, for example, to find out whether an employee copied documents to a USB stick before leaving, or which web page a computer visited just before it was infected.

## 2. When to use it

Use it when:

- you have a disk image, a USB stick or a folder of files to examine
- you prefer windows and menus to typed commands
- you need a report that other people can read

Choose something else when:

- you have a memory image: use [Volatility 3](volatility3.md)
- you need answers from many computers at once: use [Velociraptor](velociraptor.md)

## 3. How it works

| Word | Meaning |
| --- | --- |
| Disk image | A complete copy of a disk in one or more files, including deleted and empty areas |
| Raw image | A plain copy, with names such as `.dd`, `.img` or `.001` |
| E01 image | A compressed copy that also stores its own hash, so that changes can be detected |
| Case | Autopsy's folder for one investigation: your notes, tags and results |
| Data source | A piece of evidence that you add to the case |
| Host | The computer or device that a data source came from |
| Ingest module | One automatic check, such as "collect web history" |

A forensic image is different from copying files. An ordinary copy leaves out deleted files and changes some of the dates. An image keeps everything as it was. Autopsy does not create images. To make one, see [the imaging page](../setup/bootable-kali-usb-and-forensic-imaging.md).

**Autopsy does not copy the evidence into the case.** It refers to it where it is, so keep the image in the same place until you finish.

## 4. What you need

| | |
| --- | --- |
| Operating system | Windows is the simplest. Linux and macOS work, with [some features missing](#linux-and-macos). |
| Memory | The guide recommends at least 16 GB |
| Storage | Room for the image and for the case folder. Use a fast disk if you can. |
| Permissions | An administrator account for installation, and to examine a disk that is plugged in |

## 5. Install it

### Windows

1. Open the [official download page](https://www.autopsy.com/download/).
2. Download the Windows installer. It is about 1.2 GB, and its name ends in `64bit.msi`.
3. [Check its hash](../setup/lab-setup.md#5-record-a-hash) against the one on the [release page](https://github.com/sleuthkit/autopsy/releases/tag/autopsy-4.23.1).
4. Double-click the installer. If Windows asks for permission, click **Yes**.
5. Click through the windows until you reach **Finish**.
6. Open Autopsy from the Start menu.

### Linux and macOS

This takes much longer than on Windows. If you can choose, use Windows.

1. **Install the parts it depends on.** The project provides a script for [Ubuntu](https://github.com/sleuthkit/autopsy/blob/develop/linux_macos_install_scripts/install_prereqs_ubuntu.sh) and one for [macOS](https://github.com/sleuthkit/autopsy/blob/develop/linux_macos_install_scripts/install_prereqs_macos.sh). They include Java 17 and PhotoRec. Note the last line of the output, which is the location of Java.
2. **Install The Sleuth Kit 4.15.0.** Autopsy 4.23.1 needs exactly this version. The official instructions say to download a `.deb` package, but this release does not include one. Use the project's [build script](https://github.com/sleuthkit/autopsy/blob/develop/linux_macos_install_scripts/install_tsk_from_src.sh) instead:
   ```bash
   ./install_tsk_from_src.sh -p ~/src/sleuthkit -b sleuthkit-4.15.0
   ```
3. **Download `autopsy-4.23.1.zip`** from the [release page](https://github.com/sleuthkit/autopsy/releases/tag/autopsy-4.23.1).
4. **Install it** with the project's [install script](https://github.com/sleuthkit/autopsy/blob/develop/linux_macos_install_scripts/install_application.sh). Replace the last part with the Java location from step 1.
   ```bash
   ./install_application.sh -z ~/Downloads/autopsy-4.23.1.zip -i ~/autopsy -j /usr/lib/jvm/java-1.17.0-openjdk-amd64
   ```
5. **Start it** using the command that the script prints at the end. For the first run, add `--nosplash`, because a window can otherwise hide behind the opening picture and make it look stuck.

Read each script before you run it. Some use `sudo`, which gives them full control of the computer.

The project says that some features do not work on Linux and macOS, including **Recent Activity**, which collects web history and recent documents. For most investigations that is a serious loss.

### Check that it works

You should see this window:

![The Autopsy welcome window, with New Case, Open Recent Case and Open Case](../images/autopsy/welcome.png)

## 6. Your first investigation: the abandoned laptop

The American standards institute NIST publishes a practice case for training. In the story, a laptop is found abandoned in 2004 with wireless equipment, and is suspected of being used to intercept network traffic. NIST says that the names in the image are fictional.

### Step 1: Prepare the evidence

1. Open the [Hacking Case page](https://cfreds-archive.nist.gov/Hacking_Case.html).
2. Download both parts of the EnCase image: `4Dell Latitude CPi.E01` and `4Dell Latitude CPi.E02`.
3. Save them in the same folder, such as `C:\DFIR-Lab\Evidence\Disk`.
4. Record the hash of each file.

### Step 2: Create a case

1. Click **New Case**.
2. Enter a name, such as `NIST Hacking Case`.
3. For **Base Directory**, choose a folder for the results, such as `C:\DFIR-Lab\Output`. Never use the folder that holds the evidence.
4. Leave the type as **Single-user** and click **Next**.
5. Enter a case number and your name if you wish. They appear in the report. Click **Finish**.

![The New Case window](../images/autopsy/new-case.png)

### Step 3: Add the evidence

1. The **Add Data Source** window opens by itself. Keep **Generate new host based on data source name** and click **Next**.

   ![Choosing a host](../images/autopsy/select-host.png)
2. Choose **Disk Image or VM File** and click **Next**.
3. Click **Browse** and select the **first** file, ending in `.E01`. Autopsy finds the second part by itself.
4. Set the time zone to that of the computer the image came from, if you know it. Some older disks store times without a zone, and Autopsy relies on your answer.
5. For a raw image, enter its hash here if you were given one. An E01 image already contains its own.

   ![Selecting the disk image](../images/autopsy/select-image.png)

For a folder of ordinary files, choose **Logical Files** in point 2. Autopsy ignores the dates of files added this way unless you ask for them, because the dates may only show when the files were copied to your computer.

### Step 4: Choose the automatic checks

![Choosing ingest modules](../images/autopsy/ingest-modules.png)

You could select them all, but each one takes time. These are a sensible start:

| Module | What it does | When to use it |
| --- | --- | --- |
| Data Source Integrity | Checks the image against its stored hash. If there is none, it calculates one. In older pictures it is called E01 Verifier. | Always |
| Recent Activity | Collects web history, recent documents, installed programs and attached devices | Almost always, for Windows disks |
| File Type Identification | Works out what each file really is from its content | Always. Other modules depend on it. |
| Extension Mismatch Detector | Finds files whose name does not match their content, such as a program named `holiday.jpg` | When something may have been disguised |
| Hash Lookup | Recognises known files. It can skip ordinary system files and flag known bad ones. | When you have a list of hashes to compare with |
| Embedded File Extractor | Opens ZIP files and Office documents, and examines what is inside | Usually |
| PhotoRec Carver | Recovers files from empty space by recognising their shape | When deleted files matter. It is slow. |
| Keyword Search | Makes text searchable | When you know which words you need. It has been off by default since version 4.23.0, because it is slow. |

Click **Next**, then **Finish**. You can start looking immediately. Progress is shown at the lower right.

### Step 5: Find your way around

![The main window, with its areas labelled](../images/autopsy/main-window.png)

1. The **tree** on the left is where you choose what to look at.
2. The **list** at the upper right shows the items in the part you chose.
3. The **viewer** at the lower right shows the content of the selected item.

The names in the tree have changed over the years, and many guides, including parts of the official one, still use the old names:

| Name in current versions | Older name | What it holds |
| --- | --- | --- |
| Data Sources | The same | The disk, folder by folder |
| File Views | Views | Files grouped by type or size, and deleted files |
| Data Artifacts | Results, Extracted Content | Facts taken from the disk, such as web history |
| Analysis Results | Results | Items flagged by the checks |

![Results collected by the modules, shown with the older names](../images/autopsy/results-tree.png)

### Step 6: Answer some questions

NIST sets 31 questions for this case. Try these first. Where to look is suggested, but the answers are left for you.

| Question | Where to look |
| --- | --- |
| Does the image match its own hash? | The messages from Data Source Integrity. A match says "verified". |
| Which operating system was installed? | Data Artifacts, Operating System Information |
| Who is the registered owner? | Data Artifacts, Operating System Information |
| Which account was used most? | OS Accounts |
| Which programs could be used for hacking? | Data Artifacts, Installed Programs |
| Which programs are in the Recycle Bin, and are they really deleted? | The Recycle Bin folder on the disk, under Data Sources |

![A successful hash check](../images/autopsy/hash-verified.png)

For each answer, go one step further and find the original file it came from. Right-click a result to go to its source. An answer that you can trace to a file is evidence. An answer that you only read in a list is not yet.

When you have tried them, compare your answers with the answer sheet on the same NIST page.

### Step 7: Mark what matters

1. Right-click an important item.
2. Choose **Add File Tag** if the file itself matters, or **Add Result Tag** if the finding about it matters.
3. Choose **Tag and Comment**, and write why it is important while you still remember.

![Adding a tag with a comment](../images/autopsy/create-tag.png)

### Step 8: Write the report

1. Click **Generate Report** in the toolbar.
2. Choose **HTML Report**, which opens in any browser. Excel and other formats are also available.
3. Choose **Tagged Results** to include only what you marked, or **All Results** for everything.

![Choosing a report type](../images/autopsy/report-types.png)

![An HTML report](../images/autopsy/html-report.png)

The report lists what was found. It does not explain what it means. That part is your job.

## 7. Understand the results

- **Wait until the checks finish** before you say that something is missing. Results keep arriving until then.
- **Finding a file does not prove that someone opened it.** Look for support, such as a recent document entry or web history.
- **A deleted file may be incomplete,** and part of its space may have been used again. Look at the content, not only the name.
- **A file in a user's folder does not prove that the user put it there.** Programs and other people can write there too.
- **Check which time zone is shown** before you write down a time. It can be changed in the view options.

## 8. Common problems

| What you see | Why | What to do |
| --- | --- | --- |
| It is very slow | Security software may be checking every file that Autopsy writes | On a dedicated examination computer, exclude the case folder. Do not do this on a computer you use for anything else, because evidence can contain malware. |
| Recent Activity finds nothing on Linux | The module does not work there | Use Windows |
| "Cannot create case: javafx/scene/paint/Color" on Linux or macOS | Java was not set up correctly | Repeat the Java steps in the [official instructions](https://github.com/sleuthkit/autopsy/blob/develop/Running_Linux_OSX.md) |
| The image will not open later | The evidence was moved | Put it back in its original place |

## 9. Limits

- It cannot recover data that has been overwritten.
- It cannot read an encrypted disk without the password or key.
- It does not create disk images from a computer that is switched on. You need an imaging tool for that.
- The automatic checks only find what they were written to find.

## 10. Sources

- [Installing Autopsy](https://sleuthkit.org/autopsy/docs/user-docs/latest/installation_page.html)
- [Quick start guide](https://sleuthkit.org/autopsy/docs/user-docs/latest/quick_start_guide.html)
- [Data sources](https://sleuthkit.org/autopsy/docs/user-docs/latest/ds_page.html)
- [The tree on the left](https://sleuthkit.org/autopsy/docs/user-docs/latest/tree_viewer_page.html)
- [Tagging](https://sleuthkit.org/autopsy/docs/user-docs/latest/tagging_page.html) and [reporting](https://sleuthkit.org/autopsy/docs/user-docs/latest/reporting_page.html)
- [Linux and macOS instructions](https://github.com/sleuthkit/autopsy/blob/develop/Running_Linux_OSX.md)
- [Release notes](https://github.com/sleuthkit/autopsy/blob/develop/NEWS.txt)
- [NIST Hacking Case](https://cfreds-archive.nist.gov/Hacking_Case.html)
