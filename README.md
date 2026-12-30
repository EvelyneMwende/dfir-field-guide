# DFIR Field Guide

A practical guide to open source digital forensics and incident response tools. It is written to help you understand how each tool works, install it, and use it in an investigation.

## About this project

Getting started with digital forensics can be difficult. There are many tools, and each one examines a different kind of evidence. Some read computer memory. Others read disk images, Windows event logs, or activity across many computers.

This guide covers five of them, and shows you how to make a forensic copy of a disk to use them on. It does more than list commands: it explains what each tool does, shows you how to set it up, and then takes you through an exercise with safe public evidence so that you can compare your result with the one on the page.

It is for students, for security professionals who are new to a particular tool, and for anyone building a practice lab at home. You need to be comfortable using a computer. You do not need any forensic experience.

## Start with your question

| Your question | Tool | Evidence it reads |
| --- | --- | --- |
| What happened across all these computers? | [Velociraptor](tools/velociraptor.md) | Live computers |
| What was running in memory? | [Volatility 3](tools/volatility3.md) | Memory images |
| What do these Windows event logs show? | [Hayabusa](tools/hayabusa.md) | Event logs (`.evtx`) |
| How do I copy a disk safely? | [Kali USB, Guymager and dc3dd](setup/bootable-kali-usb-and-forensic-imaging.md) | A physical disk or USB stick |
| What is on this disk? | [Autopsy](tools/autopsy.md) | Disk images and folders |
| In what order did everything happen? | [Plaso](tools/plaso.md) | Almost any files, logs or disk images |

## Where to begin

1. Read [Set up a practice lab](setup/lab-setup.md). It covers virtual machines, folders, and how to handle evidence.
2. Choose one tool from the table above. You do not need all five.
3. Follow its installation steps, and confirm that it works before you go further.
4. Do the first investigation on the page and compare your result.
5. When you are ready to combine tools, work through [One computer, three ways in](scenarios/lateral-movement.md), a complete investigation using Hayabusa and Plaso.

When you have a physical disk to examine, read [Creating a Bootable Kali Linux USB and Using It for Forensic Disk Imaging](setup/bootable-kali-usb-and-forensic-imaging.md) before you connect it to anything.

If you are not sure which tool to try first, start with Hayabusa. It is quick to install, its practice files are small, and you will have a result within a few minutes.

## How the tools work together

```mermaid
flowchart LR
    A[Find affected computers<br>Velociraptor] --> B[Collect memory,<br>disks and logs<br>Guymager for disks]
    B --> C[Examine memory<br>Volatility 3]
    B --> D[Examine event logs<br>Hayabusa]
    B --> E[Examine disks<br>Autopsy]
    C --> F[Build one timeline<br>Plaso]
    D --> F
    E --> F
    F --> G[Check findings<br>and report]
```

A real case rarely needs every step, and you will often go back to an earlier one when a finding raises a new question.

## What has been tested

Every page says which steps were carried out and which come from official documentation. In short:

- The exercises for Velociraptor, Volatility 3, Hayabusa and Plaso were run on Linux on 30 December 2026. The results on those pages are the real results.
- Imaging with Guymager, `dc3dd` and `dd` was run on Ubuntu with a virtual practice disk. Making and starting the Kali USB, and using a hardware write blocker, come from official documentation.
- The Autopsy steps, and all Windows, macOS and Docker steps, come from official documentation and have not been run for this guide.

The full record is in [TESTING.md](TESTING.md).

## Working with evidence

- Only examine computers and data that you are authorised to examine.
- Work on a copy, and keep the original untouched.
- Record the hash of each piece of evidence, and check it again when you finish.
- Write down the tool, its version, the command and the time.
- Treat an alert as a lead. Confirm it with the original record or a second tool before you rely on it.

This guide is for learning and reference. It does not replace your organisation's evidence procedures.

## Contributing

If you find a mistake, a command that no longer works, or a better way to install something, please [open an issue](https://github.com/EvelyneMwende/dfir-field-guide/issues). To suggest a new tool, copy [TEMPLATE.md](TEMPLATE.md).

## Related projects

- [DFIR Python Toolkit](https://github.com/EvelyneMwende/dfir-python-toolkit): small scripts for common investigation tasks
- [The Midnight Login](https://evelynemwende.github.io/midnight-login/): an interactive investigation of a fictional breach

## Licence

The guide is shared under [CC BY 4.0](LICENSE). You may reuse and adapt it if you credit Evelyne Mwende.

The pictures in [images/autopsy](images/autopsy) belong to Sleuth Kit Labs and are shared under a [different licence](images/autopsy/README.md). Those in [images/rufus](images/rufus) belong to the Rufus project and are also under [their own licence](images/rufus/README.md). Each tool also has its own licence, named on its page.
