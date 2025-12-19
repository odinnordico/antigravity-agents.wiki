# Welcome to the Antigravity Agent CLI Wiki! 🚀

The **Antigravity Agent CLI** (`agent-cli`) is a versatile tool designed to streamline the management of agent-based rules and workflows. By fetching curated content directly from GitHub, it enables developers to maintain high standards of code quality and automation consistency across projects.

> **Inspiration:** This project draws inspiration from **Google's Antigravity Agent-First IDE** ([antigravity.codes](https://antigravity.codes/)) and its comprehensive library of [predefined rules](https://antigravity.codes/rules).

## Quick Links

- [[Commands]]: Learn how to use `list` and `get`.
- [[Architecture]]: Deep dive into the internal structure and managers.
- [[GitHub-API-Integration]]: Technical details on how we fetch data.
- [[Gitignore-Management]]: How the tool keeps your project clean.
- [[Custom-Repositories]]: Using your own forks or private repos.
- [[Troubleshooting]]: Solutions to common issues.

## Getting Started

### Installation
Ensure you have Go 1.21+ installed, then:

```bash
git clone https://github.com/odinnordico/antigravity-agents.git
cd antigravity-agents
go build -o agent-cli .
```

### Your First Download
To get the latest Go coding rules:

```bash
./agent-cli get --rules --type go
```

This will create a `.agent/rules` folder in your current directory with the relevant markdown files.

---

## Core Philosophy

1. **Simplicity First**: Flags are logical and consistent.
2. **Safety by Default**: Files are automatically ignored by Git to prevent bloat.
3. **Extensibility**: Support for custom repositories allows teams to maintain their own standards.

Join us in building better agentic systems! 🤖
