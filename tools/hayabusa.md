# Hayabusa

> **The question it answers:** What do these Windows event logs show?

| | |
| --- | --- |
| Version checked | 4.7.0 |
| Date and system | 30 December 2026, Linux |
| Licence | Reciprocal Public License 1.5. The detection rules use the Detection Rule License 1.1. |
| Official site | [github.com/Yamato-Security/hayabusa](https://github.com/Yamato-Security/hayabusa) |

## In plain words

Windows records thousands of events, and most are ordinary. Hayabusa compares them with more than 4,000 known patterns and gives you a timeline of the ones worth reading, each with a level from informational to critical.

## Use it when

- you have Windows event log files, which end in `.evtx`
- you need to know quickly where to look first

## Choose something else when

- your logs come from Linux, a firewall or a cloud service
- you need every event in time order, not only the ones that match a pattern: use [Plaso](plaso.md)

## Steps

1. Download the package for your system from the [official releases page](https://github.com/Yamato-Security/hayabusa/releases), and unpack it.
2. Copy the event logs into a folder of their own. On Windows they are normally kept in `C:\Windows\System32\winevt\Logs`.
3. Open a terminal in the Hayabusa folder and update the rules. On Windows, replace the file name with the `.exe` file you downloaded, here and below.
   ```
   ./hayabusa-4.7.0-lin-x64-gnu update-rules
   ```
4. Create the timeline:
   ```
   ./hayabusa-4.7.0-lin-x64-gnu dfir-timeline -d "path/to/logs" -w -U -s -o results.csv
   ```

   | Part | Meaning |
   | --- | --- |
   | `-d` | the folder of logs. Use `-f` for a single file. |
   | `-w` | skip the setup questions |
   | `-U` | show times in UTC. Without it, your computer's local time is used. |
   | `-s` | put events in time order. This uses more memory. |
   | `-o` | the file to save |

5. Open `results.csv` in a spreadsheet. Start with the `crit` and `high` rows, then read what happened around the same time.

Two more useful commands:

- See who signed in, from where and how often:
  ```
  ./hayabusa-4.7.0-lin-x64-gnu logon-summary -d "path/to/logs" -U
  ```
- Keep only the most serious results by adding `-m high` to the timeline command.

On Linux and macOS, first run `chmod +x` on the Hayabusa file so that it can start.

## Practice example

Yamato Security shares a [collection of sample logs](https://github.com/Yamato-Security/hayabusa-sample-evtx) from simulated attacks. Its authors warn that antivirus software may raise a false alarm, because the logs mention the names of attack tools. Use a test computer.

1. Download the collection.
2. Run the timeline command on the folder `EVTX-ATTACK-SAMPLES/Lateral Movement`.

What the test run found in its 48 files:

| Level | Results |
| --- | --- |
| Critical | 1 |
| High | 96 |
| Medium | 64 |
| Low | 55 |
| Informational | 1,038 |

The critical result was "Malicious Named Pipe Created" on the computer IEWIN7, on 29 April 2019 at 20:59:14 UTC. Your numbers may differ slightly, because the rules are updated often.

## Read the result with care

- **A match is a lead, not a verdict.** Open the original event and read what surrounds it.
- **No match does not mean no attack.** The logs may have been cleared, may be too short, or may never have recorded the activity.
- **Without `-s`, the file is not in time order.** The test confirmed this.
- **Write down the rule date.** A later run with newer rules can give different results.

## If something goes wrong

- **"Unrecognized subcommand `csv-timeline`".** Older guides use this command. In version 4.7.0 it is `dfir-timeline`.
- **Antivirus blocks the download.** The rule files contain the names of attack tools. The official guide explains this and offers special `live-response` packages for Windows.
- **A folder path fails on Windows.** Put it in double quotes, and leave out the final backslash.

## Sources

- [Official documentation](https://yamato-security.github.io/hayabusa/)
- [Licence](https://github.com/Yamato-Security/hayabusa/blob/main/LICENSE.txt)
- The options come from the tool's own help, and the figures come from the test run.
