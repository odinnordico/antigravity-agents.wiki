# Gitignore Management 🛡️

One of the core features of `agent-cli` is ensuring that curated rules and workflows remain local to your development environment and are not accidentally committed to your project's history.

## How it Works

When the `get` command completes, it invokes the `internal/gitignore` manager. 

### 1. Detection
The tool looks for a `.gitignore` file in your Current Working Directory (CWD).

### 2. Creation
If no `.gitignore` is found, the tool creates a new one.

### 3. Smart Appending
The manager checks if the destination folder (specified by `--output`, default `.agent`) is already listed. 
- It handles both folder variants: `folder/` and `folder`.
- If missing, it appends a block:
```text
# Agent rules/workflows downloaded by agent-cli (do not commit)
.agent/
```

---

## Manual Overrides

If you **want** to commit the downloaded files (e.g., to share standards within a team without requiring everyone to use the CLI), you can simply remove the entry from `.gitignore` or specify the `--output` flag to a directory that is already tracked.

> [!WARNING]
> If you delete the `.agent/` entry, the CLI will re-add it the next time you run a `get` command unless you have a line matching the exact output folder name.

---

## Technical Implementation Details

The logic is located in `internal/gitignore/manager.go`. It uses a `bufio.Scanner` to read the file line-by-line, ensuring high performance even with very large `.gitignore` files.
