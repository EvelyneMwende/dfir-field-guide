# Autopsy

> **The question it answers:** What is on this disk image?

| | |
| --- | --- |
| Version described | 4.23.1 |
| Checked against | The official user guide, 30 December 2026. **These steps have not yet been run for this page.** |
| Licence | Apache 2.0. Some included libraries have other open source licences. |
| Official site | [autopsy.com](https://www.autopsy.com) |

## In plain words

Autopsy opens a copy of a disk and lets you look through it with a mouse instead of typed commands. It recovers deleted files where it can, and gathers web history, documents and pictures into one place.

## Use it when

- you have a disk image, a USB stick or a folder of files to examine
- you prefer windows and menus to a command line
- you need a report to share

## Choose something else when

- you have a memory image: use [Volatility 3](volatility3.md)
- you need answers from many computers at once: use [Velociraptor](velociraptor.md)

## Steps

**Install**

1. Download Autopsy from the [official page](https://www.autopsy.com/download/). Windows is the simplest choice, because the installer includes everything. Linux and macOS need [extra steps](https://github.com/sleuthkit/autopsy/blob/develop/Running_Linux_OSX.md).
2. Run the installer and follow the prompts. The guide recommends at least 16 GB of memory.

**Create a case**

3. Open Autopsy and choose **Create New Case**.
4. Enter a case name and a folder for the results. Do not use the folder that holds your evidence.

**Add the evidence**

5. The **Add Data Source** wizard opens. Choose **Disk Image or VM File**, then select the first file of your image. E01 and raw images are supported.
6. Choose the ingest modules, which are the automatic checks. Good ones to start with:

   | Module | What it does |
   | --- | --- |
   | Data Source Integrity | checks or calculates the image's hash |
   | Recent Activity | gathers web and system activity |
   | Hash Lookup | recognises known files, good or bad |
   | File Type Identification | finds out what each file really is |
   | Extension Mismatch Detector | flags files whose name does not match their content |

7. Let it run. Progress appears at the lower right, and you can start looking before it finishes.

**Look at the results**

8. Use the tree on the left:
   - **Data Sources**: the folders on the disk
   - **File Views**: files grouped by type or size, and deleted files
   - **Data Artifacts**: facts extracted from the disk, such as web bookmarks
   - **Analysis Results**: items flagged by the checks, such as known bad files
9. Click a file to see its contents at the lower right.
10. Right-click anything important and add a tag. Use **Tag and Comment** to note why it matters.

**Report**

11. Click **Generate Report** and choose a format, such as HTML.

## Practice example

To be added after a test run, with public practice data and the real results.

## Read the result with care

- **Check the hash first.** A mismatch means the image may have changed. If the image came with a hash, enter it when you add the image. E01 files already contain one.
- **Results keep arriving until every module finishes.** Do not conclude that something is missing while checks are still running.
- **Keyword search is off by default since version 4.23.0**, because it is slow. Turn it on if you need it.
- **A deleted file may be incomplete.** Look at the content, not only the name.

## If something goes wrong

- **It runs very slowly.** The release notes say that security software watching the case folder or the images can cause this, and suggest excluding those folders. Do this only on a dedicated examination computer.
- **The screen does not match an older guide.** Some official pages still say *Views* and *Results*. The current names are *File Views*, *Data Artifacts* and *Analysis Results*.

## Sources

- [Quick start guide](https://sleuthkit.org/autopsy/docs/user-docs/latest/quick_start_guide.html)
- [The tree on the left](https://sleuthkit.org/autopsy/docs/user-docs/latest/tree_viewer_page.html)
- [Tagging](https://sleuthkit.org/autopsy/docs/user-docs/latest/tagging_page.html)
- [Release notes](https://github.com/sleuthkit/autopsy/blob/develop/NEWS.txt)
