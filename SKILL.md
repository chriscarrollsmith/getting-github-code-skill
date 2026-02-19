---
name: getting-github-code
description: Retrieves GitHub repositories as packed and structured files so they can be analyzed and learned from.
---

## Discovering GitHub repositories with `gh`

The GitHub CLI (`gh`) can be used to discover repositories and their contents.

If `gh` is not available, you may install it, but you must then stop and ask the user to authenticate with GitHub before proceeding with your task.

## Packing GitHub repositories with `repomix`

To download a remote repository, use `repomix`. 

(If `repomix` is not available, you may install it with `npm install -g repomix`.)

```bash
repomix --remote https://github.com/dgunning/edgartools
```

This will download the repository and pack it into a single file, titled `repomix-output.txt`. You can specify a different output file name with `--output <filename>`.

Include or ignore specific files or directories using glob patterns (`--include "*.py"` or `--ignore "*.txt"`).