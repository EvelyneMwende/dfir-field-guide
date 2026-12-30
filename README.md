# DFIR Field Guide

Which open source tool to use in a digital forensics or incident response case, how to use it, and how to check what it tells you.

Each page starts with a question an investigator needs to answer. It then gives simple steps, a practice example with safe public data, and the limits to keep in mind.

## Start with your question

| Your question | Tool | Steps on the page |
| --- | --- | --- |
| What happened across all these computers? | [Velociraptor](tools/velociraptor.md) | Run and confirmed |
| What was running in memory? | [Volatility 3](tools/volatility3.md) | Run and confirmed |
| What do these Windows event logs show? | [Hayabusa](tools/hayabusa.md) | Run and confirmed |
| What is on this disk image? | [Autopsy](tools/autopsy.md) | Taken from the official guide, not yet run |
| In what order did everything happen? | [Plaso](tools/plaso.md) | Run and confirmed |

**Run and confirmed** means that the practice example was carried out on Linux on 30 December 2026, with the version named on the page. Commands for Windows come from each tool's official documentation.

## Before you start

1. **Get permission.** Only examine computers and data that you are authorised to examine.
2. **Work on a copy.** Keep the original evidence untouched, and record its hash before and after.
3. **Practise first.** Use a test computer or virtual machine, never a live case.
4. **Download from the official source.** Every page links to it.
5. **Write down what you did.** Note the tool, its version, the command and the time.

## How the tools fit together

1. **Find** the affected computers with Velociraptor.
2. **Collect** memory and disk images from them. This guide does not cover collection tools.
3. **Examine** memory with Volatility 3, event logs with Hayabusa and disks with Autopsy.
4. **Combine** the times into one timeline with Plaso.
5. **Check** each important finding with a second tool or by reading the original record.

Not every case needs every step.

## Accuracy

Tools change, and commands that worked last year may fail today. Each page names the version it was checked with and links to its sources. If something is out of date, please [open an issue](https://github.com/EvelyneMwende/dfir-field-guide/issues).

To suggest a new page, copy [TEMPLATE.md](TEMPLATE.md).

## Related projects

- [DFIR Python Toolkit](https://github.com/EvelyneMwende/dfir-python-toolkit): small scripts for common investigation tasks
- [The Midnight Login](https://evelynemwende.github.io/midnight-login/): an interactive investigation of a fictional breach

## Licence

The guide is shared under [CC BY 4.0](LICENSE). You may reuse and adapt it if you credit Evelyne Mwende. Each tool has its own licence, named on its page.
