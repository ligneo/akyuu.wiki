In debug mode, Akyuu writes more detail about what it is doing to its log file. This helps to
find the cause of a problem.

## Running in debug mode

```sh
akyuu --debug
```

The window title shows `[debug]` while it is on.

## Where the log is

```
~/.local/share/akyuu/data/logs/Akyuu_YYYY-MM-DD.log
```

There is one file per day. In portable mode, the folder is `bin/data/logs`.

Without `--debug`, only warnings and errors are written.

## Before sharing a log

Read the file before you post it anywhere. Remove anything that looks like a token, a password,
an email address or a file path you would rather keep private. If in doubt, send it in a private
message instead of a public issue.

## Other options

| Option | What it does |
|---|---|
| `--minimized` | Start in the system tray without showing the window |
| `--debug` | Enable debug mode |
