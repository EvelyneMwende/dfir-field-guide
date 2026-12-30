# One computer, three ways in

A complete investigation, from the first alert to a written conclusion, using [Hayabusa](../tools/hayabusa.md) and [Plaso](../tools/plaso.md).

| | |
| --- | --- |
| You will learn | How to turn a long list of alerts into a short, supported account of what happened |
| You need | Hayabusa and Plaso, both working |
| Time | About an hour |
| Evidence | Public logs from a simulated attack |
| Tested on | Ubuntu 24.04, 30 December 2026 |

## The situation

You are asked to look at a Windows computer called **IEWIN7**. Its owner noticed nothing unusual, but a colleague suspects that someone controlled it from elsewhere on the network on the evening of 30 April 2019. You have the event logs.

You need to answer four questions:

1. Did someone run commands on this computer from another one?
2. From where?
3. How?
4. What did they do?

> **About the evidence.** The logs are real recordings of attack techniques demonstrated in a laboratory, published in the EVTX-ATTACK-SAMPLES collection. The situation above was written for this exercise. The findings below come from the logs.

## Step 1: Prepare

Follow [Step 1 on the Hayabusa page](../tools/hayabusa.md#step-1-prepare-the-evidence) to download the logs. Start a notes file, and write down the time, the tools and their versions.

## Step 2: Ask Hayabusa where to look

Limit the timeline to the evening in question:

```bash
./hayabusa-4.7.0-lin-x64-gnu dfir-timeline \
  -d ~/DFIR-Lab/Evidence/Logs/hayabusa-sample-evtx/"EVTX-ATTACK-SAMPLES/Lateral Movement" \
  -w -U -s -p super-verbose \
  --timeline-start "2019-04-30 20:00:00 +00:00" \
  --timeline-end "2019-04-30 21:00:00 +00:00" \
  -o evening.csv
```

**You should see** 86 results between 20:26:51 and 20:35:13 UTC, all from IEWIN7: 30 high, 20 medium, 14 low and 22 informational.

Do not be put off by 86. Several rules often match the same event, so there are far fewer events than results. Here, all 86 come from only 24 recorded events.

## Step 3: Look for groups

Sort by time and look at the gaps. The results fall into three short bursts:

| Burst | Time (UTC) | Length |
| --- | --- | --- |
| 1 | 20:26:51 | 3 seconds |
| 2 | 20:32:50 | 2 seconds |
| 3 | 20:35:11 | 2 seconds |

People do not work in bursts of two seconds. This looks like a tool being run three times, so treat it as three small questions instead of one large one.

## Step 4: Read each burst

Use the `Details` column. Ignore the rule titles for now, and read what the computer actually recorded.

### Burst 1: a service that is not a service

| What was recorded | What it means |
| --- | --- |
| A connection arrives from 10.0.2.19 on port 445 | Port 445 is Windows file sharing. It is also used to manage a computer remotely. |
| A new service called `hello` is registered. Its program is a long, hidden PowerShell command. | A service is a program that Windows runs in the background. Real services have a proper program file and a meaningful name. |
| `cmd.exe` starts `powershell.exe`, which starts another `powershell.exe`, all as SYSTEM | SYSTEM is the most powerful account in Windows |
| The last `powershell.exe` (process 2484) connects **out** to 10.0.2.19 on port 4444 | The computer calls back to the address that contacted it. Port 4444 is a well-known default for attack tools. |

Taken together: someone at 10.0.2.19 used file sharing to install a temporary service. It ran hidden code with full control, and that code opened a channel back to them.

### Burst 2: the same visitor, another method

| What was recorded | What it means |
| --- | --- |
| A connection from 10.0.2.19 on port 445 | The same address |
| `WmiPrvSE.exe` starts `cmd.exe` | WMI is a Windows feature for managing computers. It rarely has a reason to open a command prompt. |
| The command is `whoami /all`, and its output is sent to a file on `\\127.0.0.1\ADMIN$` | "Which account am I, and what am I allowed to do?" The answer is saved in a shared folder, where the visitor can collect it. |
| The account is IEWIN7\IEUser | A real account was used |

### Burst 3: a third method

| What was recorded | What it means |
| --- | --- |
| A connection from 10.0.2.19 on port 445 | The same address again |
| `mmc.exe` starts with the option `-Embedding` | MMC is the Windows management console. This option means that another program started it, not a person. |
| `mmc.exe` starts `cmd.exe`, which runs `whoami /all` in the same way | The same question, the same account, a different route |

## Step 5: Confirm it with a second tool

Hayabusa shows only what its rules recognise. Plaso shows everything that was recorded, so use it to look for gaps and to check the times.

Follow [Steps 1 to 4 on the Plaso page](../tools/plaso.md#step-1-prepare-the-evidence). The filter for 30 April gives 60 rows.

**You should find** the same three bursts and the same programs. The two tools read the logs with different code and different rules, so their agreement is worth more than either result alone.

## Step 6: Put the events in the right order

There is a trap here. Look at burst 1 in time order. The connection from 10.0.2.19 seems to come **after** the service it created:

```
20:26:51.981   the service "hello" is registered
20:26:53.152   connection from 10.0.2.19 on port 445
```

That is the time at which each record was **logged**. These events come from Sysmon, which also stores the time at which the thing **happened**, in a field called `UtcTime`. You can see it in Hayabusa's `ExtraFieldInfo` column. Using that field, the order makes sense:

| Happened at (UTC) | Event |
| --- | --- |
| 20:26:51.599 | Connection from 10.0.2.19 on port 445 |
| 20:26:51.934 | Service `hello` registered |
| 20:26:51.949 | `cmd.exe` starts as SYSTEM |
| 20:26:51.965 | First `powershell.exe` starts |
| 20:26:52.356 | Second `powershell.exe` starts |
| 20:26:52.794 | It connects out to 10.0.2.19 on port 4444 |
| 20:32:49.659 | Connection from 10.0.2.19 on port 445 |
| 20:32:51.168 | WMI starts `cmd.exe` |
| 20:32:51.356 | `whoami /all` runs as IEUser |
| 20:35:11.569 | Connection from 10.0.2.19 on port 445 |
| 20:35:11.856 | `mmc.exe` starts |
| 20:35:12.340 | It starts `cmd.exe` |
| 20:35:13.527 | `whoami /all` runs as IEUser |

In all three bursts the connection now comes first, as it must. **When the order matters, ask what each time actually measures.**

## Step 7: Write the conclusion

> On 30 April 2019, between 20:26 and 20:35 UTC, commands were run on IEWIN7 from another computer at 10.0.2.19, using three different methods.
>
> 1. At 20:26 a temporary service named `hello` ran hidden PowerShell code as SYSTEM, which then opened a connection back to 10.0.2.19 on port 4444.
> 2. At 20:32 WMI was used to run `whoami /all` as IEWIN7\IEUser.
> 3. At 20:35 the management console was used to run the same command as the same account.
>
> Hayabusa and Plaso, run separately on the same logs, agree on these events. The times are those recorded by Sysmon.

It is short, it gives times, and every statement can be traced to a record.

### What the evidence does not show

Say this as clearly as the findings:

- **Who** was using 10.0.2.19. An address is not a person.
- **How** they obtained access to the account. These logs start when it was already being used.
- **What happened over port 4444.** The channel opened, but its content is not in the logs.
- **Whether other computers were affected.** Only this one was examined.

### What to do next

| To find out | Look at |
| --- | --- |
| What the hidden code did | A memory image, with [Volatility 3](../tools/volatility3.md), if the computer has not been restarted |
| Whether other computers contacted 10.0.2.19 | A hunt across the network, with [Velociraptor](../tools/velociraptor.md) |
| When the account was first misused | The Security log, for sign-ins by IEUser (Event ID 4624) before 20:26 |
| What 10.0.2.19 is | Network records, and then that computer itself |

## The techniques by name

Reports often use MITRE ATT&CK, a shared catalogue of attacker behaviour.

| What was seen | Technique |
| --- | --- |
| Commands run through a new service | [T1569.002](https://attack.mitre.org/techniques/T1569/002/) Service Execution |
| Use of Windows file sharing | [T1021.002](https://attack.mitre.org/techniques/T1021/002/) SMB/Windows Admin Shares |
| Hidden PowerShell | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) PowerShell |
| Commands run through WMI | [T1047](https://attack.mitre.org/techniques/T1047/) Windows Management Instrumentation |
| Commands run through the management console | [T1021.003](https://attack.mitre.org/techniques/T1021/003/) Distributed Component Object Model |
| `whoami /all` | [T1033](https://attack.mitre.org/techniques/T1033/) System Owner/User Discovery |

## Try it yourself

The same folder holds other days and other computers. Choose one, set the start and end times, and write a conclusion of no more than ten lines. Then write the part that says what you do not know. It is usually the harder of the two.
