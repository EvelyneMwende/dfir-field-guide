# Velociraptor

> **The question it answers:** What happened across all these computers?

| | |
| --- | --- |
| Version described | 0.77.6 |
| Licence | AGPL 3.0 |
| Official site | [docs.velociraptor.app](https://docs.velociraptor.app) |
| Installation tested on | Ubuntu 24.04, 30 December 2026 |
| Exercises tested on | Ubuntu 24.04, 30 December 2026. The Windows exercises have not been run. |

> **Use 0.77.6 or later.** The official downloads page asks for this because the release fixes several security weaknesses.

## 1. What it is

Velociraptor collects information from computers and lets you investigate it in one place. It is most useful when an organisation needs to examine many computers without visiting each one.

Imagine that one employee's computer has been compromised. You want to know whether the same suspicious file is anywhere else, whether anyone has created an unexpected user account, and what the event logs say. With Velociraptor you ask those questions once, and every computer that has the program installed sends back its answer.

## 2. When to use it

Use it when:

- you need to find out which computers are affected
- you need particular evidence quickly, such as user accounts, startup programs or logs
- the computers are switched on, and taking a full copy of each disk would take too long

Choose something else when:

- you only have a memory image: use [Volatility 3](volatility3.md)
- you need to look through one disk image in depth: use [Autopsy](autopsy.md)

## 3. How it works

```mermaid
flowchart LR
    You[Your browser] --> S[Velociraptor server]
    S <--> A[Client on computer A]
    S <--> B[Client on computer B]
    S <--> C[Client on computer C]
```

| Word | Meaning |
| --- | --- |
| Server | Where you manage the investigation, choose what to collect and read the results |
| Client | A small program on each computer being investigated. It stays connected to the server and carries out its instructions. |
| Artifact | A saved question, such as "list the user accounts". Velociraptor comes with many. |
| Collection | Running an artifact on one computer |
| Hunt | Running an artifact on many computers at once |
| VQL | The query language that artifacts are written in. You can use Velociraptor without learning it. |

There is only one program to download. It acts as a server or a client depending on how you start it.

**Practice mode and a real deployment are different things.** Practice mode, which the developers call Instant Velociraptor, starts a server and one client together on your own computer. The server only accepts connections from that computer. It is ideal for learning, and this page uses it throughout.

## 4. What you need

| | For practice | For a real deployment |
| --- | --- | --- |
| Operating system | Windows 10 or later, Linux or macOS | Server: Linux, the only system fully supported for it. Clients: Windows, Linux or macOS. |
| Memory | No official figure. The test used 8 GB. | The quickstart guide says 8 GB should be enough for at least 1,000 clients |
| Network | None after the download | Clients reach the server on port 8000. Your browser uses port 8889. |
| Permissions | It can only read what your account can read, so administrator or root rights show more. The test used root. | Administrator or root rights to install |

## 5. Install it

Download the file for your system from the [official downloads page](https://docs.velociraptor.app/downloads/). The files are compressed, so each one must be unpacked first.

### Windows

*From official documentation, not yet run for this guide.*

1. Download **Windows AMD64 (64-bit) Executable**. The file name ends in `windows-amd64.exe.gz`.
2. Unpack it into `C:\DFIR-Lab\Tools\Velociraptor`. Windows may not open `.gz` files by itself. [7-Zip](https://www.7-zip.org) is free and does.
3. Open the Start menu, search for **PowerShell** and open it.
4. Go to the folder:
   ```powershell
   cd C:\DFIR-Lab\Tools\Velociraptor
   ```
5. Start practice mode:
   ```powershell
   .\velociraptor-v0.77.6-windows-amd64.exe gui
   ```

Do not choose the MSI file for practice. It installs a client on a computer that will report to a real server.

### Linux

*Tested.*

1. Download **Linux Static Build**, whose name ends in `linux-amd64-musl.gz`. It works on older and newer systems.
2. Open a terminal in the folder where you saved it.
3. Unpack it, allow it to run, and start practice mode:
   ```bash
   gunzip velociraptor-v0.77.6-linux-amd64-musl.gz
   chmod +x velociraptor-v0.77.6-linux-amd64-musl
   ./velociraptor-v0.77.6-linux-amd64-musl gui
   ```

### macOS

*From official documentation, not yet run for this guide.*

1. Download **MacOS ARM** for an Apple processor (M1 or later), or **MacOS AMD64** for an Intel one.
2. Unpack it and start it as on Linux, using the name of your file.
3. If macOS refuses to open it, close the message. Open your security settings, find the note about Velociraptor, and click **Allow Anyway**. Then start it again.

### Check the download

The downloads page lists a SHA-256 hash beside each file. In the test, the listed hash matched the program **after** it was unpacked. [How to calculate a hash](../setup/lab-setup.md#5-record-a-hash).

### Check that it works

1. Your browser should open by itself. If it does not, go to `https://127.0.0.1:8889`.
2. The browser warns you about the certificate. Practice mode creates its own certificate, which your browser has no reason to trust, so the warning is expected here. Continue to the page.
3. If you are asked to sign in, use the name `admin` and the password `password`. These are for practice mode only.
4. At the top of the page, click the arrow beside the search box and choose **Show All**.

You should see one computer, your own, with a green light. Green means that the client is connected and the server can talk to it.

![The client list, showing one connected computer](../images/velociraptor/client-list.png)

To stop, return to the terminal and press `Ctrl` and `C`.

## 6. Your first investigation: which accounts exist?

Attackers often create a user account so that they can come back later. Listing the accounts on every computer, and comparing them, is a simple way to notice one.

1. In the menu on the left, choose **Hunt Manager** (the target icon).
2. Click **New Hunt** (the plus icon).
3. Type a description that will still make sense next month, such as `List local accounts, practice`.
4. Click **Select Artifacts** at the bottom of the window. Search for the one that suits your system, then click its name:
   - Linux: `Linux.Sys.Users`
   - Windows: `Windows.Sys.AllUsers`

   ![Choosing an artifact](../images/velociraptor/select-artifact.png)
5. Click **Launch**. The hunt now exists, but it has not started.
6. Click the hunt in the list, click **Run Hunt** (the play icon), and confirm with **Run them all!**
7. Wait a few seconds, then look at **Results** on the **Overview** tab.

![A finished hunt](../images/velociraptor/hunt.png)

**The result in the test:** one computer finished, with 57 rows and no errors. Your number will differ, because it is the number of accounts on your own computer.

Open the **Notebook** tab to read the rows. On Linux, each row is one account:

| User | Uid | Homedir | Shell |
| --- | --- | --- | --- |
| root | 0 | /root | /bin/bash |
| daemon | 1 | /usr/sbin | /usr/sbin/nologin |

**How to read it.** Fifty-seven accounts may look alarming, but most belong to the system and not to people. Look at the `Shell` column first. An account with `nologin` cannot be used to sign in interactively, while one with `/bin/bash` can. Then look at `Uid`. Only `root` should have the number 0, so a second account with 0 needs an explanation.

## 7. More exercises

Create each one as a hunt, in the same way as above.

| What you want to know | Artifact | What to look for |
| --- | --- | --- |
| What runs on a schedule? (Linux) | `Linux.Sys.Crontab` | Commands that run from `/tmp` or a user's folder, or that download something. The test computer had 9 entries, all belonging to the system. |
| What starts automatically? (Windows) | `Windows.Sys.StartupItems` | Programs in unusual folders, and names that imitate Windows |
| Which log entries mention a name or address? (Windows) | `Windows.EventLogs.EvtxHunter` | Set `IocRegex` to the text you are looking for. Set `DateAfter` and `DateBefore` as well, because this can be heavy work for the computer being searched. |

The two Windows artifacts are included in this version but have not been run for this guide.

### Read a log file without a server

Velociraptor can also read evidence directly from the command line. This lists every event in one Windows log file, even on Linux:

```bash
./velociraptor-v0.77.6-linux-amd64-musl query --format csv \
  "SELECT System.EventRecordID AS Record, System.EventID.Value AS EventID, timestamp(epoch=System.TimeCreated.SystemTime) AS Time FROM parse_evtx(filename='/full/path/to/sample.evtx')"
```

It is a useful second opinion when another tool shows a time or an event that you need to be sure about.

## 8. Understand the results

- **A hunt never says "complete".** It stays open until it expires, after one week unless you change it, so that computers which were switched off can still answer. Compare **Finished** with the number of computers you expected.
- **No result is not proof of absence.** The computer may be off, or may not have the client. Name the computers that did not answer in your report.
- **Unusual is not the same as malicious.** Compare each computer with others that do the same job. A program on one of two hundred deserves a closer look. The same program on all of them is probably normal.
- **Save what you found.** On the **Overview** tab, use **Download Results** to export the hunt, then record the hash of the file.

## 9. Common problems

| What you see | Why | What to do |
| --- | --- | --- |
| Windows cannot open the download | It is still compressed | Unpack the `.gz` file first |
| "Version GLIBC_2.xx Not Found" on Linux | The ordinary Linux file needs a newer system than yours | Use the file whose name ends in `musl` |
| Your practice data has disappeared | Practice mode saves to a temporary folder | Add `--datastore` and an existing folder, such as `gui --datastore /home/you/DFIR-Lab/Output/velo` |
| The hunt stays at zero | It was created but not started | Select it and click **Run Hunt** |

## 10. Limits

- It can only ask computers that have the client and are connected.
- It works on running computers, so the answers can change between one hunt and the next. Note the time of each.
- Collecting evidence leaves small traces of its own on the computer. That is normal, but write it down.
- Practice mode is not suitable for a real investigation. A real deployment needs a planned server, its own configuration file and properly managed accounts. Start with the official [quickstart guide](https://docs.velociraptor.app/docs/deployment/quickstart/), and note its advice not to expose that simple setup to the internet.

## 11. Sources

- [Deployment, including Instant Velociraptor](https://docs.velociraptor.app/docs/deployment/)
- [Quickstart guide](https://docs.velociraptor.app/docs/deployment/quickstart/)
- [Installing clients, including macOS](https://docs.velociraptor.app/docs/deployment/clients/)
- [Hunting](https://docs.velociraptor.app/docs/hunting/)
- [Downloads](https://docs.velociraptor.app/downloads/)
- The Linux steps, pictures and results come from the test.
