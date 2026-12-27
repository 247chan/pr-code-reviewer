# pr-code-reviewer

AI-powered GitHub pull request reviewer. Enter a repository and a PR number, and the app fetches the diff from GitHub, sends it to Google Gemini, and shows structured feedback grouped into bugs, style violations, security issues, and optimizations.

![PR review screenshot](docs/screenshot.png)

## Features

- Fetches live PR diffs through the GitHub REST API (Octokit)
- Structured prompt design: Gemini returns JSON with four categories, each item carrying `file`, `line`, `description`, and `severity`
- Terminal-style UI with severity-coded results (high / medium / low)
- Response caching keyed by `owner/repo/PR/commit SHA`, so a repeat review of the same commit skips Gemini, and a new push to the PR triggers a fresh review
- Separate handling for Gemini errors: exponential-backoff retries on `503` (overloaded), fail-fast on `429` (quota)

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | Vue 3 (Composition API), Vite, plain CSS, native `fetch()` |
| Backend | Node.js, Express, `@octokit/rest`, `@google/genai`, `cors`, `dotenv` |
| AI | Google Gemini API |

## How It Works

```
Vue frontend  ->  Express backend  ->  GitHub API (PR metadata + diff)
                        |
                        +------------>  Gemini API (structured JSON review)
```

1. The frontend sends `{ owner, repo, pullNumber }` to `POST /api/review`.
2. The backend fetches PR metadata to get the head commit SHA and builds a cache key.
3. On a cache hit, the stored review is returned immediately.
4. On a miss, the backend fetches the diff, prompts Gemini for JSON output, caches the result, and returns it.

## Getting Started

### Prerequisites

- Node.js 18+
- A [GitHub personal access token](https://github.com/settings/tokens) (`repo` scope for private repos; public repos work with a basic token)
- A [Gemini API key](https://aistudio.google.com/apikey)

### Backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```
GITHUB_TOKEN=your_github_token
GEMINI_API_KEY=your_gemini_api_key
PORT=5000
```

Start the server:

```bash
npm run dev
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

By default the frontend may be set to use mock data. In `src/App.vue`, set `USE_MOCK = false` to call the real backend.

### Quick API test

```bash
curl -X POST http://localhost:5000/api/review \
  -H "Content-Type: application/json" \
  -d '{"owner": "OWNER", "repo": "REPO", "pullNumber": 1}'
```

## API

### `POST /api/review`

Request body:

```json
{ "owner": "octocat", "repo": "Hello-World", "pullNumber": 1 }
```

Response:

```json
{
  "feedback": {
    "bugs": [],
    "styleViolations": [
      { "file": "index.js", "line": "1", "description": "...", "severity": "low" }
    ],
    "securityIssues": [],
    "optimizations": []
  },
  "cached": false
}
```

Errors return `{ "error": "..." }` with status `400` (bad input), `404` (PR not found), `429` (Gemini quota), `503` (Gemini overloaded), or `500`.

## Limitations

- Diffs are truncated to the first 25,000 characters before being sent to Gemini, so very large PRs are only partially reviewed.
- The cache is in memory: it resets on server restart and is not shared across multiple instances.
- Feedback is AI-generated and can be wrong or incomplete. Treat it as a first pass, not a replacement for human review.
