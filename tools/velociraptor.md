# Velociraptor

> **The question it answers:** What happened across all these computers?

| | |
| --- | --- |
| Version checked | 0.77.6 |
| Date and system | 30 December 2026, Linux |
| Licence | AGPL 3.0 |
| Official site | [docs.velociraptor.app](https://docs.velociraptor.app) |

**Security note:** the official downloads page asks users to run 0.77.6 or later, because it fixes several security weaknesses.

## In plain words

Velociraptor asks many computers the same question at once and gathers the answers in one place. A small program, the *client*, runs on each computer and reports to a central *server*. What you ask for is called an *artifact*, and asking many computers together is called a *hunt*.

## Use it when

- you need to find which computers are affected
- you want specific evidence quickly, such as startup programs, logs or user accounts

## Choose something else when

- you only have a memory image: use [Volatility 3](volatility3.md)
- you need to browse one disk image in depth: use [Autopsy](autopsy.md)

## Steps: try it on your own computer

These steps use the built-in practice mode. The server and one client both run on your computer, and the server accepts connections only from that same computer.

1. Download the file for your system from the [official downloads page](https://docs.velociraptor.app/downloads/).
2. Open a terminal in the folder where you saved it.
3. Start practice mode. Use the name of the file you downloaded.

   **Windows**
   ```
   velociraptor.exe gui
   ```
   **Linux** (this download is compressed, so unpack it first)
   ```
   gunzip velociraptor-v0.77.6-linux-amd64-musl.gz
   chmod +x velociraptor-v0.77.6-linux-amd64-musl
   ./velociraptor-v0.77.6-linux-amd64-musl gui
   ```
4. Your browser should open. If it does not, go to `https://127.0.0.1:8889`. The browser warns about the certificate, which is expected in practice mode.
5. If you are asked to sign in, use the name `admin` and the password `password`.

> Practice mode is for learning only. It is not meant for a real investigation. Those need a properly installed server.

## Practice example: run a hunt

1. In the menu on the left, choose **Hunt Manager** (the target icon).
2. Click **New Hunt** (the plus icon).
3. Type a description, such as `Practice hunt`.
4. Click **Select Artifacts** at the bottom. Search for one that suits your system, then click its name:
   - Windows: `Windows.Sys.StartupItems`, which lists programs set to start automatically
   - Linux: `Linux.Sys.Users`, which lists user accounts

   ![Choosing an artifact](../images/velociraptor-select-artifact.png)
5. Click **Launch**. The hunt is created but does not start yet.
6. Click the hunt in the list, then **Run Hunt** (the play icon), and confirm with **Run them all!**
7. Wait a few seconds and look at **Results** on the **Overview** tab. Open the **Notebook** tab to read the rows.

On the Linux test computer, `Linux.Sys.Users` finished on one client with 57 rows and no errors:

![A finished hunt](../images/velociraptor-hunt.png)

The Windows artifact is included in this version, but was not run for this page.

## Read the result with care

- **A hunt never says "complete".** It stays open until it expires, after one week by default, so that computers which were switched off can still answer. Compare *Finished* with the number of computers you expected.
- **No result is not proof.** A computer may be offline, or may not have the client installed.
- **Unusual is not the same as malicious.** Compare each computer with similar ones.
- **Start small.** Try a new artifact on one or two computers before asking all of them, and avoid collecting large files from everyone.

## If something goes wrong

- **Your practice data has disappeared.** Practice mode saves to a temporary folder. Add `--datastore` and a folder of your choice to keep it.

## Sources

- [Deployment, including Instant Velociraptor](https://docs.velociraptor.app/docs/deployment/)
- [Hunting](https://docs.velociraptor.app/docs/hunting/)
- [Downloads](https://docs.velociraptor.app/downloads/)
- The steps, button names and results above come from the test run.
