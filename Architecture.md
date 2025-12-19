# Architecture & Internals 🏗️

`agent-cli` is built with Go, focusing on modularity, testability, and a clean CLI experience.

## Project Structure

```text
antigravity-agents/
├── cmd/                # CLI Command Definitions (Cobra)
├── internal/
│   ├── github/         # API Client Wrapper
│   ├── rules/          # Rules Management Logic
│   ├── workflows/      # Workflow Management Logic
│   └── gitignore/      # .gitignore Utility Logic
└── main.go             # Application Entry Point
```

---

## Core Components

### 1. GitHub Client (`internal/github`)
A low-level wrapper around the GitHub REST API.
- **`ListContents(path)`**: Fetches metadata for files/directories at a given path.
- **`DownloadFile(url)`**: Performs an HTTP GET to retrieve raw file content.

### 2. Managers (`internal/rules` & `internal/workflows`)
These managers encapsulate the domain logic for their respective categories.
- They are initialized with a `github.Client` and a `targetDir`.
- **`ListTypes()`**: Maps repository folders (e.g., `agent/rules/*`) to available types.
- **`Download(type)`**: Orchestrates the download of all files within a type's folder. It ensures the local directory structure exists before writing.

### 3. Gitignore Manager (`internal/gitignore`)
A defensive utility designed to protect user projects.
- **`EnsureAgentIgnored(cwd, ignoredDir)`**: 
    - Analyzes the `.gitignore` file.
    - If missing, it creates one.
    - If the output directory (e.g., `.agent/`) isn't present, it appends it with a descriptive comment.

---

## Execution Flow

1. **User Input**: Cobra parses flags and arguments.
2. **Setup**: The `Run` block determines the `targetPath` based on the `--output` flag.
3. **Initialization**: Managers are created, injecting the specific `targetPath`.
4. **Validation**: Requests available types from GitHub to validate user input.
5. **Execution**:
    - Iterates through validated types.
    - Managers create local directories (e.g., `custom_dir/rules` or `custom_dir/workflows`).
    - Files are downloaded and written sequentially.
6. **Persistence**: The `gitignore` manager is called to ensure the download directory is untracked.
7. **Cleanup**: Standard output provides feedback on every file downloaded.
