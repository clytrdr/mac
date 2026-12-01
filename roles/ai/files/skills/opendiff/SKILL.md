---
name: opendiff
description: Open all uncommitted files in Zed via the zed CLI.
---

Open all uncommitted files in Zed with the `zed` CLI.

Run this workflow only when the user explicitly asks to open the files.

## Instructions

1. Run `git status --porcelain` from the project root.
2. Parse each line of the output.
3. Extract the file path from each line after the two-character status code and space.
4. Skip lines with status `D` (deleted) or `!!` (ignored).
5. For renamed files (`R` status), use the destination path after `-> `.
6. If no files are listed, report that there are no uncommitted files and stop.
7. Run `zed -e` with all extracted file paths as arguments to open them in the existing Zed window.
8. If the `zed` command is not available or fails, report the error and list the paths.
9. Report the list of opened files when complete.

Do not modify any files.
