New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. logwright itself, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

Clone the repository and run the script directly:

```sh
git clone https://github.com/m4bwav/logwright.git
python logwright/scripts/lgw.py doctor
```

`doctor` prints one JSON object with `"ok": true` and the Python version. To use it as a plugin, add the cloned folder as a local plugin in your agent.

## A first query

```sh
python logwright/scripts/lgw.py query path/to/Player.log --md findings.md
```

It groups the log's errors and writes the findings to `findings.md`. Or ask the agent: "what went wrong in this play session?".
