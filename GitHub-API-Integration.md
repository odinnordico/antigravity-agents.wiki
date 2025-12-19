# GitHub API Integration 🔌

`agent-cli` communicates directly with GitHub's REST API to discover and fetch content. It is designed to work out-of-the-box without authentication for public repositories.

## API Endpoints Used

### 1. Listing Contents
Used to discover available categories and files within a type.
- **URL**: `https://api.github.com/repos/{owner}/{repo}/contents/{path}`
- **Purpose**: Returns a JSON array of items (files and directories).
- **Tool Logic**: We filter for `type: "dir"` when listing types and `type: "file"` when downloading.

### 2. Downloading Raw Files
- **URL**: Captured from the `download_url` field in the contents response.
- **Purpose**: Direct access to the raw file bytes.
- **Tool Logic**: We perform a standard `GET` request and write the response body directly to disk.

---

## Rate Limiting

The GitHub API has a rate limit for unauthenticated requests (typically 60 requests per hour per IP).
- **Usage Impact**: A typical `get` command for one type uses 2 requests (1 to list, 1 per file). Large batch downloads might hit these limits.
- **Future Improvements**: We plan to support `GITHUB_TOKEN` environment variables to increase these limits to 5,000 requests per hour.

---

## Reliability Features

- **Error Handling**: The `internal/github` package wraps every HTTP error with context, distinguishing between 404 (Repo/Path not found), 403 (Rate limited), and connection issues.
- **Custom Repositories**: By changing the `Repo` string (via the `--repo` flag), the client automatically targets the new owner/repo path for all subsequent API calls.
