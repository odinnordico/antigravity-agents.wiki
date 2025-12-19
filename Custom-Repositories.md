# Custom Repositories 🌐

One of the most powerful features of `agent-cli` is its ability to fetch content from any compatible GitHub repository, not just the official `antigravity-agents` repo.

## Why Use Custom Repositories?

1. **Company Standards**: Maintain a private fork with security policies and coding standards specific to your organization.
2. **Experimentation**: Test new rules in a personal repository before proposing them to the official collection.
3. **Alternative Workflow Sets**: Use a repository dedicated to specific CI/CD pipelines or deployment scripts.

---

## How to Specify a Repository

You can use the `--repo` (shorthand `-r`) flag with any command. The format must be `owner/repository`.

### Example: Using a Fork
```bash
./agent-cli list --repo myusername/my-agents-fork
./agent-cli get --rules --type go --repo myusername/my-agents-fork
```

---

## Repository Structure Requirements

For `agent-cli` to correctly identify and download content, your repository must follow this specific directory structure:

```text
.
├── agent/
│   ├── rules/
│   │   ├── type-name-1/       # e.g., "go"
│   │   │   ├── rule1.md
│   │   │   └── rule2.md
│   │   └── type-name-2/
│   └── workflows/
│       ├── workflow-1/        # e.g., "git"
│       │   ├── steps.yml
│       │   └── config.json
│       └── workflow-2/
```

### Key Rules:
- **Base Folders**: Rules **must** be under `agent/rules/`. Workflows **must** be under `agent/workflows/`.
- **Nesting**: The CLI expects one level of subdirectories under `rules/` or `workflows/`. Each subdirectory name becomes a valid `--type`.
- **Files**: All files within the type directory will be downloaded verbatim.

---

## Troubleshooting Custom Repos

If the tool cannot find your repository, verify:
1. **Public/Private Access**: The CLI currently assumes the repository is public or your environment has pre-configured Git credentials for HTTPS access.
2. **Spelling**: Ensure the `owner/repo` string is exactly correct.
3. **Branch**: The CLI defaults to the repository's default branch (usually `main`).
