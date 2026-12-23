<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `lgw.py` 0.2.1, printed from the tool's own help.

| command | what it does |
|---|---|
| [`schema`](#schema) | print the event schema or validate a JSONL file |
| [`read`](#read) | engine log or crash folder to events |
| [`query`](#query) | session log(s) to findings |
| [`agent`](#agent) | tool, skill and subagent cost from Claude Code transcripts |
| [`privacy`](#privacy) | scan a game repo for network sends and device IDs |
| [`doctor`](#doctor) | version, Python, and whether the transcripts folder is there |

## schema

Print the event schema or validate a JSONL file

<details><summary>Usage and options</summary>

```text
usage: lgw.py schema [-h] [file]

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## read

Engine log or crash folder to events

<details><summary>Usage and options</summary>

```text
usage: lgw.py read [-h] [--limit LIMIT] path

positional arguments:
  path

options:
  -h, --help     show this help message and exit
  --limit LIMIT
```

</details>

## query

Session log(s) to findings

<details><summary>Usage and options</summary>

```text
usage: lgw.py query [-h] [--build BUILD] [--grind] [--md MD] [--limit LIMIT]
                    [--struggle-deaths STRUGGLE_DEATHS] [--struggle-secs STRUGGLE_SECS]
                    target

positional arguments:
  target

options:
  -h, --help            show this help message and exit
  --build BUILD         build file or folder; warns when the log is older (unplayed build)
  --grind               add proposed grind items (never written)
  --md MD               also write findings markdown here
  --limit LIMIT
  --struggle-deaths STRUGGLE_DEATHS
                        beat.complete deaths at or above this mean struggled
  --struggle-secs STRUGGLE_SECS
                        beat.complete seconds (f.t) at or above this mean struggled
```

</details>

## agent

Tool, skill and subagent cost from Claude Code transcripts

<details><summary>Usage and options</summary>

```text
usage: lgw.py agent [-h] [--days DAYS] [--root ROOT] [transcripts ...]

positional arguments:
  transcripts

options:
  -h, --help   show this help message and exit
  --days DAYS
  --root ROOT
```

</details>

## privacy

Scan a game repo for network sends and device IDs

<details><summary>Usage and options</summary>

```text
usage: lgw.py privacy [-h] [--child] repo

positional arguments:
  repo

options:
  -h, --help  show this help message and exit
  --child     fail on any send: game for children
```

</details>

## doctor

Version, Python, and whether the transcripts folder is there

<details><summary>Usage and options</summary>

```text
usage: lgw.py doctor [-h]

options:
  -h, --help  show this help message and exit
```

</details>
