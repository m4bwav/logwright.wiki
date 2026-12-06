Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `lgw.py` starts.** The Python is older than 3.9. Install a newer one.
- **`No such file or directory` for `lgw.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.

## Other

- **`python lgw.py doctor` shows `"transcripts_root_exists": false`.** The `agent` verb looks for session transcripts under `~/.claude/projects`. Pass the transcript path to `agent` directly.
- **Exit code 2.** A usage error: check the verb and its arguments with `python lgw.py <verb> --help`. Exit code 1 means a check failed, such as `privacy --child` finding a network send.
