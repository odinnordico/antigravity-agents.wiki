# Troubleshooting 🔍

This guide helps you resolve common issues encountered while using `agent-cli`.

## Common Errors

### 1. `Error: invalid agent type(s)`
**Cause**: The type you requested does not exist in the repository's `agent/rules` folder.
**Solution**:
- Run `./agent-cli list --rules` to see exactly what is available.
- Check for typos.

### 2. `Error: at least one of --rules or --workflow is required`
**Cause**: You ran the `get` command without specifying what category you wanted to download.
**Solution**:
- Use the `--rules` (`-u`) or `--workflows` (`-w`) indicators.
- Example: `./agent-cli get --rules --type go`

### 3. `API Rate Limit Exceeded`
**Cause**: You have made too many requests to the GitHub API in a short period (common for unauthenticated public IPs, limit is 60/hr).
**Solution**:
- Wait for the limit to reset (usually within an hour).
- We are working on adding support for `GITHUB_TOKEN` to increase this limit.

### 4. `Error creating target directory`
**Cause**: The tool lacks permission to write to the current directory or the folder path specified by `--output`.
**Solution**:
- Check folder permissions.
- Ensure you aren't trying to write to a protected system directory.

---

## Submodule Issues

If you are a contributor and see generic errors about the `wiki/` folder:
- Run `git submodule update --init --recursive`.
- Ensure you have pushed your changes within the `wiki` directory before pushing the main repository.

---

## Feedback & Support

If your issue isn't listed here:
1. Check the [Issues Page](https://github.com/odinnordico/antigravity-agents/issues).
2. Create a new issue with your command and the error message.
