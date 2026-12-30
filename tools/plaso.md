# Plaso

> **The question it answers:** In what order did everything happen?

| | |
| --- | --- |
| Version described | 20260720 |
| Licence | Apache 2.0 |
| Official site | [plaso.readthedocs.io](https://plaso.readthedocs.io) |
| Installation tested on | Ubuntu 24.04 with Python 3.13, 30 December 2026. Docker was not tested. |
| Exercise tested on | The same computer and date |

## 1. What it is

Almost everything on a computer leaves a time behind. A file records when it was changed, a browser records when a page was opened, Windows records when someone signed in. Each of these sits in a different place and in a different format.

Plaso finds those times, translates them, and puts them all in one long list in time order. Investigators call this a **super timeline**. It lets you point at a moment and ask, "What else was happening around then?"

## 2. When to use it

Use it when:

- you have several kinds of evidence and need one timeline
- you know roughly when something happened and want everything around it

Choose something else when:

- you want the suspicious events picked out for you: start with [Hayabusa](hayabusa.md) for Windows logs
- you want to look through files and pictures: use [Autopsy](autopsy.md)

## 3. How it works

Plaso is a set of commands. You will use two of them, one after the other:

```mermaid
flowchart LR
    A[Evidence] -->|log2timeline| B[(timeline.plaso)]
    B -->|psort| C[timeline.csv]
```

| Command | What it does |
| --- | --- |
| `log2timeline` | Reads the evidence and saves every time it finds in a storage file. This is the slow part, and you do it once. |
| `psort` | Reads the storage file, sorts and filters it, and writes a timeline you can open. This is quicker, and you can repeat it with different filters. |
| `psteal` | Does both in one step, when you do not need to filter |
| `pinfo` | Shows what is in a storage file |

Older guides, and parts of the official one, add `.py` to these names, as in `psort.py`.

## 4. What you need

| | |
| --- | --- |
| Operating system | Windows, Linux or macOS with Docker. Linux without Docker. |
| Memory | Each of Plaso's worker processes may use up to 2 GB by default, and a computer with several processors runs several workers. 8 GB is a comfortable start for practice. |
| Storage | Room for the evidence, the storage file and the timeline |

## 5. Install it

There are two ways. **Docker** is the one the project recommends, and works on every system. The **Python** way was used for the test, and suits Linux.

### With Docker

*From official documentation, not yet run for this guide.*

Docker runs a program inside a sealed package, called a container, that already holds everything the program needs. You do not have to install the parts yourself.

**Windows**

1. Check your version of Windows. Docker Desktop needs 64-bit Windows 10 (22H2) or Windows 11 (23H2 or later), 8 GB of memory, and virtualisation switched on in the computer's firmware settings.
2. Download Docker Desktop from the [official page](https://docs.docker.com/desktop/setup/install/windows-install/) and run the installer.
3. When asked, select **Use WSL 2 instead of Hyper-V**. WSL is the part of Windows that runs Linux programs. Docker needs version 2.1.5 or later, and you can update it by running `wsl --update` in PowerShell.
4. Start Docker Desktop from the Start menu and accept the agreement. It is free for personal use, education and small businesses. Larger organisations need a paid subscription, so check before you install it at work.

**macOS and Linux**

Follow the official instructions for [macOS](https://docs.docker.com/desktop/setup/install/mac-install/) or [Linux](https://docs.docker.com/engine/install/).

**All systems**

1. Open a terminal, or PowerShell on Windows, and confirm that Docker answers:
   ```bash
   docker --version
   ```
2. Download Plaso:
   ```bash
   docker pull log2timeline/plaso
   ```
3. Check that it works:
   ```bash
   docker run --rm log2timeline/plaso log2timeline --version
   ```

### With Python, on Linux

*Tested.*

1. Download [plaso-requirements.txt](../setup/plaso-requirements.txt) from this guide into a new folder. It lists the exact versions that worked together in the test.
2. Create a virtual environment, which keeps Plaso apart from your other Python programs, and switch it on:
   ```bash
   cd ~/DFIR-Lab/Tools
   python3 -m venv plaso
   source plaso/bin/activate
   ```
3. Install from the list. Give the path to the file you downloaded:
   ```bash
   pip install -r plaso-requirements.txt
   ```

**Why not simply `pip install plaso`?** On 30 December 2026 that installed parts that did not work together, and Plaso stopped with an error. The list was made with Python 3.13 on Linux and may not suit other systems.

### Check that it works

```bash
log2timeline --version
```

You should see `plaso - log2timeline version` and a number. The number is a date.

## 6. Your first investigation: what happened on 30 April 2019?

We will use the same Windows logs as the [Hayabusa page](hayabusa.md#step-1-prepare-the-evidence).

### Step 1: Prepare the evidence

Put copies of the 48 log files in a folder of their own, called `evidence`:

```bash
mkdir -p ~/DFIR-Lab/Output/plaso-practice/evidence
cd ~/DFIR-Lab/Output/plaso-practice
cp ~/DFIR-Lab/Evidence/Logs/hayabusa-sample-evtx/"EVTX-ATTACK-SAMPLES/Lateral Movement"/*.evtx evidence/
```

### Step 2: Collect the times

```bash
log2timeline --storage-file timeline.plaso evidence
```

`--storage-file` names the file that Plaso creates, and the last word is the evidence. It can be a folder, a single file or a disk image. This took a few seconds in the test. A full disk can take many hours.

### Step 3: Write the timeline

```bash
psort --dynamic-time -o dynamic -w timeline.csv timeline.plaso
```

| Part | What it does |
| --- | --- |
| `--dynamic-time` | Prints times with their full detail. [Always include it](#why-this-guide-always-adds---dynamic-time). |
| `-o dynamic` | The output format, here a CSV file with the most useful columns |
| `-w` | The file to create |

**Now count the rows.** The test gave 2,819. This is a simple check that catches a serious problem: during testing, one mix of versions announced "Processing completed" and wrote a timeline with nothing in it.

### Step 4: Narrow it down

Nobody reads 2,819 rows from top to bottom. Keep only the day you need:

```bash
psort --dynamic-time -o dynamic -w day.csv timeline.plaso \
  "date > datetime('2019-04-30T00:00:00') AND date < datetime('2019-05-01T00:00:00')"
```

That left 60 rows, between 20:26:51 and 20:35:13 UTC. A quiet day with nine busy minutes is exactly the kind of pattern a timeline reveals.

The dates in a filter are always UTC. To show the results in another time zone, add `--output-time-zone Africa/Nairobi`. The same 60 rows then run from 23:26:51 to 23:35:13.

### Step 5: Read the rows

| Column | What it tells you |
| --- | --- |
| `datetime` | When |
| `timestamp_desc` | **What kind of time this is.** Always read it with the time. |
| `source` and `source_long` | The type of evidence |
| `message` | What was recorded |
| `parser` | The part of Plaso that read it |
| `display_name` | The file it came from |

The story behind these nine minutes is told in [One computer, three ways in](../scenarios/lateral-movement.md).

### The same steps with Docker

*From official documentation, not yet run for this guide.*

A container cannot see your files unless you share a folder with it. That is the purpose of `-v`: the part before the colon is your real folder, and the part after it is the name the container uses. Every other path in the command must use the container's name.

```bash
docker run --rm -v ~/DFIR-Lab/Output/plaso-practice:/data log2timeline/plaso \
  log2timeline --storage-file /data/timeline.plaso /data/evidence

docker run --rm -v ~/DFIR-Lab/Output/plaso-practice:/data log2timeline/plaso \
  psort --dynamic-time -o dynamic -w /data/timeline.csv /data/timeline.plaso
```

`--rm` removes the container when it finishes. Your results stay, because they are in your own folder. On Windows, write each command on one line and use a Windows path, such as `-v C:\DFIR-Lab\Output\plaso-practice:/data`.

## 7. Understand the results

### One event can fill several rows

Plaso writes a row for each **time** it finds, not for each event. A Windows log record holds two: when the event happened, and when the record was written. They appear as "Creation Time" and "Content Modification Time". In the test, all 1,336 rows of the first kind had a partner of the second.

To follow what happened, read the "Creation Time" rows. In general, do not treat the two kinds as interchangeable. A file's creation time, its last change and its last opening answer three different questions.

The practice logs also overlap, so the same event appears in more than one file. More rows do not mean more evidence.

### The dates of the evidence files themselves

The timeline also contains 147 rows about the log files, such as when each was last changed. In this exercise those dates only show when the files were copied to the practice computer. In a real case they could mislead you, which is one reason to work from a disk image instead of copied files.

### Dates in 1601

The test timeline has 35 rows dated 1 January 1601. That is the day from which Windows counts time, so it normally means that no time was recorded.

### Why this guide always adds `--dynamic-time`

Without this option, version 20260720 prints some times incorrectly. It drops zeros at the start of the fraction of a second, so that 52.09 seconds becomes 52.90. The test compared one event in four ways:

| How it was read | Time shown |
| --- | --- |
| Plaso, without the option | 20:26:52.**904640** |
| Plaso, with `--dynamic-time` | 20:26:52.**0904640** |
| Hayabusa | 20:26:52.**090** |
| Velociraptor | 20:26:52.**090464115** |

In this timeline, 239 of the 2,819 rows were affected, each by less than a second. With the option, every time that Hayabusa reported was also present in Plaso.

Less than a second may sound harmless. But when a program starts three others within half a second, it is enough to put them in the wrong order. The stored data is correct, so if you already have a `.plaso` file, you only need to run `psort` again.

## 8. More you can do

| Command | What it does | When to use it |
| --- | --- | --- |
| `psteal --source evidence --dynamic-time -o dynamic -w timeline.csv` | Collects and writes the timeline in one step | Small sets of evidence |
| `pinfo timeline.plaso` | Shows how many events each parser found | To check that your evidence was understood |
| `psort -o list` | Lists the output formats | When you need Excel or JSON |
| `log2timeline --parsers winevtx ...` | Reads only one kind of evidence, here Windows logs | When a full run would take too long |

## 9. Common problems

| What you see | Why | What to do |
| --- | --- | --- |
| `Definition already set for alias: TIME_ZONE_INFORMATION` | The installed parts do not match | Use Docker, or install from the list on this page |
| The timeline has only a heading row | The same cause, without an error message | The same solution. Always count your rows. |
| Docker says that the evidence does not exist | The path is not the one inside the container | Use paths that start with `/data`, and check the `-v` part |
| It uses all the computer's memory | Too many workers at once | Add `--workers 2` to `log2timeline` |

## 10. Limits

- It lists what was recorded. It does not tell you what is suspicious.
- If a computer's clock was wrong, the timeline is wrong by the same amount. Note the clock error when you collect the evidence.
- Times can be changed on purpose. Support an important time with a second source.

## 11. Sources

- [Official user guide](https://plaso.readthedocs.io/en/latest/sources/user/Users-Guide.html)
- [Installing with Docker](https://plaso.readthedocs.io/en/latest/sources/user/Installing-with-docker.html)
- [Using psort](https://plaso.readthedocs.io/en/latest/sources/user/Using-psort.html)
- [Tips and tricks, including memory](https://plaso.readthedocs.io/en/latest/sources/user/Tips-and-Tricks.html)
- [Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
- The commands without Docker, and all figures, come from the test.
