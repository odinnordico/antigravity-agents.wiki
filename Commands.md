# Command Reference 🛠️

`agent-cli` provides two primary commands: `list` and `get`. All commands support global repository configuration.

## Global Flags

| Flag | Shorthand | Description | Default |
|---|---|---|---|
| `--repo` | `-r` | GitHub repository (owner/repo) | `odinnordico/antigravity-agents` |
| `--help` | `-h` | Help for any command | N/A |

---

## `list` Command

Lists available agent types (rules) and workflow types from the repository.

### Usage
```bash
agent-cli list [flags]
```

### Flags
- `--rules` (`-u`): List only agent types (rules).
- `--workflows` (`-w`): List only workflow types.

### Example
```bash
./agent-cli list --rules
```

---

## `get` Command

Downloads rule and/or workflow files for specified types.

### Usage
```bash
agent-cli get [flags]
```

### Required Indicators
You must specify at least one category to download:
- `--rules` (`-u`): Download agent rules.
- `--workflows` (`-w`): Download workflows.

### Specific Flags
- `--type` (`-t`): **(Required)** Comma-separated list of types to download.
- `--output` (`-o`): Destination folder for downloads (Default: `.agent`).

### Examples

**Download specific rules:**
```bash
./agent-cli get --rules --type go,python
```

**Download workflows into a custom folder:**
```bash
./agent-cli get --workflows --type git --output automate
```

**Download both for a single type:**
```bash
./agent-cli get --rules --workflows --type testing
```

---

## Validation Logic
The `get` command performs several validation steps before starting a download:
1. **Indicator Check**: Errors if neither `--rules` nor `--workflows` is provided.
2. **Type Check**: Errors if `--type` is empty.
3. **Availability Check**: Queries the GitHub API to ensure every requested type exists. If any type is invalid, the command fails early with a list of available options.
