# Hayabusa

> **The question it answers:** What do these Windows event logs show?

| | |
| --- | --- |
| Version described | 4.7.0 |
| Licence | Reciprocal Public License 1.5. The detection rules use the Detection Rule License 1.1. |
| Official site | [github.com/Yamato-Security/hayabusa](https://github.com/Yamato-Security/hayabusa) |
| Installation tested on | Ubuntu 24.04, 30 December 2026 |
| Exercises tested on | The same computer and date |

## 1. What it is

Windows keeps a diary of what happens on a computer: people signing in, programs starting, services being installed. These are the **event logs**. One busy computer can record many thousands of events a day, and most are ordinary.

Hayabusa reads those logs for you. It compares every event with more than 4,000 descriptions of known suspicious behaviour, and gives you a timeline of the ones worth reading, each marked with how serious it might be. It is made by Yamato Security, a group based in Japan.

## 2. When to use it

Use it when:

- you have Windows event logs and need to know quickly where to look
- you want a first picture of an incident across several computers

Choose something else when:

- your logs come from Linux, a firewall or a cloud service
- you need every event, not only the ones that match a rule: use [Plaso](plaso.md)

## 3. How it works

### Windows event logs in brief

Windows stores its logs as files ending in `.evtx`, normally in `C:\Windows\System32\winevt\Logs`. The main ones are:

| Log | What it records |
| --- | --- |
| Security | Sign-ins, account changes and other security events |
| System | Windows itself: services, drivers, shutdowns |
| Application | Messages from installed programs |
| Sysmon | Detailed records of programs, connections and files. It exists only if someone has installed Microsoft's free Sysmon tool. |

Every kind of event has a number, its **Event ID**. You will soon recognise the common ones:

| Event ID | Log | Meaning |
| --- | --- | --- |
| 4624 | Security | Someone signed in |
| 4625 | Security | A sign-in failed |
| 4688 | Security | A program started |
| 4698 | Security | A scheduled task was created |
| 4720 | Security | A user account was created |
| 4732 | Security | An account was added to a local group, such as Administrators |
| 1102 | Security | The Security log was cleared |
| 7045 | System | A service was installed |
| 4104 | PowerShell | The content of a PowerShell script |

A single event rarely tells you much. An account created at 02:14, made an administrator at 02:15, and followed by a cleared log at 02:20 tells you a great deal. That is why the time order matters.

### Rules

A **rule** describes something suspicious, for example "a service was installed that runs a command prompt". Most of Hayabusa's rules come from [Sigma](https://github.com/SigmaHQ/sigma), an open project where defenders share such descriptions. Each rule has a level:

| Level | In the results | How to treat it |
| --- | --- | --- |
| Critical | `crit` | Read these first |
| High | `high` | Read these next |
| Medium | `med` | Read those close in time to something serious |
| Low | `low` | Background that may support a finding |
| Informational | `info` | Not suspicious alone, but useful to follow the story |

**A match means "look here". It does not mean that an attack happened.**

## 4. What you need

- Windows, Linux or macOS
- No installation and no administrator rights to read copied logs
- The internet, to update the rules
- A practice computer. The rules contain the names of attack tools, so antivirus software may raise a false alarm.

## 5. Install it

Every download is on the [official releases page](https://github.com/Yamato-Security/hayabusa/releases). There is nothing to install: you unpack it and run it.

| Your computer | File name contains |
| --- | --- |
| Windows, most computers | `win-x64` |
| Windows with an ARM processor | `win-aarch64` |
| Linux, most computers | `lin-x64-gnu`, or `lin-x64-musl` for older systems |
| macOS with an Apple processor | `mac-aarch64` |
| macOS with an Intel processor | `mac-x64` |

### Windows

*From official documentation, not yet run for this guide.*

1. Download the `win-x64` ZIP file.
2. Right-click it, choose **Extract All**, and extract it to `C:\DFIR-Lab\Tools\Hayabusa`.
3. Open PowerShell and go to that folder:
   ```powershell
   cd C:\DFIR-Lab\Tools\Hayabusa
   ```
4. Check that it starts:
   ```powershell
   .\hayabusa-4.7.0-win-x64.exe help
   ```

If antivirus software removes files, do not switch it off on a computer you use for anything else. Work in your [practice lab](../setup/lab-setup.md).

### Linux

*Tested.*

1. Download the `lin-x64-gnu` ZIP file and unpack it.
2. Open a terminal in the folder. Allow the program to run, then start it:
   ```bash
   chmod +x hayabusa-4.7.0-lin-x64-gnu
   ./hayabusa-4.7.0-lin-x64-gnu help
   ```

### macOS

*From official documentation, not yet run for this guide.*

Follow the Linux steps with your own file name. macOS may refuse to open the program the first time. Close the message, open your security settings, click **Allow Anyway**, and run it again.

### Check that it works

You should see `Hayabusa v4.7.0` followed by a list of commands.

### Update the rules

New rules appear often, so do this before each new case:

```bash
./hayabusa-4.7.0-lin-x64-gnu update-rules
```

Write down the date. A later run with newer rules can give different results.

*The rest of this page uses the Linux file name. On Windows, use `.\hayabusa-4.7.0-win-x64.exe` instead, and write each command on one line.*

## 6. Your first investigation: find the most serious event

### Step 1: Prepare the evidence

Yamato Security shares logs recorded during simulated attacks. The authors warn that they may set off antivirus software.

```bash
cd ~/DFIR-Lab/Evidence/Logs
git clone --depth 1 https://github.com/Yamato-Security/hayabusa-sample-evtx.git
```

Without `git`, open [the page](https://github.com/Yamato-Security/hayabusa-sample-evtx), click **Code**, then **Download ZIP**.

We will use the 48 files in `EVTX-ATTACK-SAMPLES/Lateral Movement`. **Lateral movement** means moving from one computer to another inside a network.

### Step 2: Create the timeline

From the Hayabusa folder:

```bash
./hayabusa-4.7.0-lin-x64-gnu dfir-timeline \
  -d ~/DFIR-Lab/Evidence/Logs/hayabusa-sample-evtx/"EVTX-ATTACK-SAMPLES/Lateral Movement" \
  -w -U -s \
  -o results.csv
```

| Part | What it does |
| --- | --- |
| `dfir-timeline` | Creates the timeline |
| `-d` | The folder of logs. Use `-f` for a single file. |
| `-w` | Skips the setup questions and uses the standard rules |
| `-U` | Shows times in UTC. Without it, your computer's own time zone is used. |
| `-s` | Puts the results in time order. **Without it they are not in order.** |
| `-o` | The file to create |

### Step 3: Read the summary

| Level | Results in the test |
| --- | --- |
| Critical | 1 |
| High | 96 |
| Medium | 64 |
| Low | 55 |
| Informational | 1,038 |

Your numbers may differ slightly, because the rules are updated often.

### Step 4: Read the results

Open `results.csv` in a spreadsheet. This is the critical row:

| Column | Value | What it tells you |
| --- | --- | --- |
| Timestamp | 2019-04-29 20:59:14.447 +00:00 | When it happened, in UTC |
| RuleTitle | Malicious Named Pipe Created | Which rule matched |
| Level | crit | How serious it could be |
| Computer | IEWIN7 | Which computer recorded it |
| Channel | Sysmon | Which log it came from |
| EventID | 18 | The kind of event: here, a connection to a named pipe |
| RecordID | 8046 | The event's number in that log. Use it to find the original. |
| Details | Pipe: \46a676ab7f179e511e30dd2dc41bd388 ¦ Proc: System ¦ PID: 4 | The facts from the event itself |
| RuleID | cb1d1446-... | The exact rule, for your notes |

A **named pipe** is a way for programs to talk to each other, including from one computer to another. The rule matched because this name is known from an attack tool.

### Step 5: Check it

Do not stop at the rule's title.

1. Read what happened on IEWIN7 in the minutes before and after.
2. Find record 8046 in the original log, using Windows Event Viewer or [Velociraptor](velociraptor.md#read-a-log-file-without-a-server).
3. Ask what innocent explanation there could be, and what would rule it out.

To see how a full investigation continues, work through [One computer, three ways in](../scenarios/lateral-movement.md). It uses the same logs.

## 7. More exercises

These use the whole `EVTX-ATTACK-SAMPLES` folder. Run the command from Step 2 on that folder, and add the option shown.

| Question | Add | Result in the test | What to notice |
| --- | --- | --- | --- |
| Did anyone clear a log? | `--include-eid 1102,104` | 26 | 24 are "Log Cleared". Administrators sometimes clear logs, so ask who did it and what happened just before. |
| Were accounts created or promoted? | `--include-eid 4720,4732` | 6 | Two "Hidden User Account Created" on 16 September 2020. The account name is only `$`, which is easy to overlook in a list. |
| Were services installed? | `--include-eid 7045` | 9 | A service named `spoolsv`, like the real print service, but its program is `cmd.exe` |
| Were tasks scheduled? | `--include-eid 4698` | 3 | A task with the meaningless name `CYAlyNSS`. It is only marked `info`, so you would miss it if you read the high results alone. |
| What did PowerShell run? | `--include-eid 4104` | 13 | Read the script in the details, not only the title |

The last column of the fourth row is the most important lesson on this page. **The level is a guide to where to start, not a reason to ignore the rest.**

## 8. More you can do

| Command or option | What it does | When to use it |
| --- | --- | --- |
| `logon-summary -d <folder> -U` | Counts who signed in, from where and how often | When you suspect a stolen account |
| `-m high` | Keeps only high and critical results. In the test it left 97 rows. | For a quick first look |
| `--timeline-start "2019-04-30 20:00:00 +00:00"` | Ignores anything earlier. `--timeline-end` does the opposite. | When you know roughly when it happened |
| `-H report.html` | Also saves a summary as a web page | When you need to show someone the overview |
| `-p super-verbose` | Adds the log file name, MITRE ATT&CK codes and more | When you are ready to write up |
| `search` | Finds a word in every event, whether or not a rule matched | When you have a name or an address to look for |

## 9. Common problems

| What you see | Why | What to do |
| --- | --- | --- |
| `unrecognized subcommand 'csv-timeline'` | You are following an older guide | Use `dfir-timeline` |
| Antivirus blocks the download | The rules contain the names of attack tools | Work in a practice lab. On live computers, use the packages with `live-response` in the name, which keep the rules in an encoded file. |
| It finds no files on Windows, though the folder is right | The path contains a space | Put the path in double quotes, and leave out the final backslash |
| The results jump back and forth in time | `-s` is missing | Add `-s` |

## 10. Limits

- **No match does not mean no attack.** The logs may have been cleared, may not go back far enough, or may never have recorded the activity.
- Much of the detail in these exercises comes from Sysmon. Many computers do not have it, and you will see less.
- It reads only Windows event logs.

## 11. Sources

- [Official documentation](https://yamato-security.github.io/hayabusa/)
- [Running Hayabusa on each system](https://yamato-security.github.io/hayabusa/getting-started/running/)
- [Licence](https://github.com/Yamato-Security/hayabusa/blob/main/LICENSE.txt)
- The options come from the tool's own help, and the results come from the test.
