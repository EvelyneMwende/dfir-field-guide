# Plaso

> **The question it answers:** In what order did everything happen?

| | |
| --- | --- |
| Version checked | 20260720 |
| Date and system | 30 December 2026, Linux with Python 3.13 |
| Licence | Apache 2.0 |
| Official site | [plaso.readthedocs.io](https://plaso.readthedocs.io) |

## In plain words

Almost everything on a computer leaves a time behind: files, logs, web visits, settings. Plaso collects those times from many sources and puts them into one long timeline, so you can see what happened before and after an event. Its main program is called `log2timeline`.

## Use it when

- you need one timeline from many kinds of evidence
- you already know roughly when something happened and want the details around it

## Choose something else when

- you want the suspicious events picked out for you: start with [Hayabusa](hayabusa.md) for Windows logs
- you want to browse files and pictures: use [Autopsy](autopsy.md)

## Steps

### 1. Install it

**The official way is Docker**, which works on Windows, macOS and Linux. Install [Docker](https://docs.docker.com/get-docker/), then run:

```
docker pull log2timeline/plaso
```

Docker was not available for the test on this page, so these commands come from the official guide.

**Without Docker, on Linux**, download [plaso-requirements.txt](../setup/plaso-requirements.txt) from this guide and run:

```
python3 -m venv plaso
source plaso/bin/activate
pip install -r plaso-requirements.txt
```

> **Why the list?** On 30 December 2026, a plain `pip install plaso` installed parts that did not work together, and the tool stopped with an error. The list holds the exact versions that worked in the test. It was made with Python 3.13 on Linux and may not suit other systems.

### 2. Collect the times

Replace `evidence` with your folder or disk image.

```
log2timeline --storage-file timeline.plaso evidence
```

With Docker, if your files are in `/data/evidence`:

```
docker run -v /data/:/data log2timeline/plaso log2timeline --storage-file /data/timeline.plaso /data/evidence
```

### 3. Write the timeline

```
psort -o dynamic -w timeline.csv timeline.plaso
```

With Docker:

```
docker run -v /data/:/data log2timeline/plaso psort -o dynamic -w /data/timeline.csv /data/timeline.plaso
```

### 4. Narrow it down

A full timeline can be very long. Keep only the dates you need:

```
psort -o dynamic -w day.csv timeline.plaso "date > datetime('2019-04-30T00:00:00') AND date < datetime('2019-05-01T00:00:00')"
```

To show times for Nairobi instead of UTC, add `--output-time-zone Africa/Nairobi`.

**In a hurry?** `psteal` does steps 2 and 3 together:

```
psteal --source evidence -o dynamic -w timeline.csv
```

Older guides, and parts of the official one, write these names with `.py` at the end, such as `psort.py`.

## Practice example

The test used the same 48 sample logs as the [Hayabusa page](hayabusa.md#practice-example), copied into a folder called `evidence`.

- The full timeline held 2,819 events.
- Keeping only 30 April 2019 (UTC) reduced it to 60.
- Running it again gave the same number of events.

## Read the result with care

- **Always count your events.** During testing, one mix of versions finished with "Processing completed" but wrote an empty timeline. If the count looks too low, do not trust it.
- **Very old dates are usually empty dates.** The test timeline contained events dated 1 January 1601, which is where Windows starts counting time. It normally means that no time was recorded.
- **Read the `timestamp_desc` column.** It says what each time means. A file's creation time and its last access time tell different stories.
- **Date filters use UTC**, even when you ask for another time zone in the output.
- **More events do not mean more evidence.** The same action can appear several times from different sources.

## If something goes wrong

- **"Definition already set for alias: TIME_ZONE_INFORMATION".** The installed parts do not match. Use Docker or the list above.
- **It is very slow.** The guide suggests keeping the evidence on a fast local disk and reading only the file types you need, using `--parsers`.

## Sources

- [Official user guide](https://plaso.readthedocs.io/en/latest/sources/user/Users-Guide.html)
- [Installing with Docker](https://plaso.readthedocs.io/en/latest/sources/user/Installing-with-docker.html)
- [Using psort](https://plaso.readthedocs.io/en/latest/sources/user/Using-psort.html)
- The commands without Docker, and the figures, come from the test run.
