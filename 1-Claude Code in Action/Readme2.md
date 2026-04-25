# Claude Code in Action

## What Claude Code Can Do

Claude Code is an agentic coding tool that uses a set of internal tools to autonomously find, fix, and explain code problems.

---

## Example 1 — Bug Finding & Fixing

Claude uses different tools to locate and fix bugs in your codebase.

> **See:** `image3.png`, `image4.png` (problem), `image5.png` (solution), `image6.png` (tool usage)

It uses tools like file search, code reading, and editing in sequence to diagnose and resolve issues — you can see each tool call it makes along the way.

---

## Example 2 — Working with Notebooks & Datasets

Claude can work with Jupyter notebooks — not just writing code into cells, but also **executing** them and reading the results of those executions.

> **See:** `image7.png` (problem), `image8.png` (dataset), `image9.png` (notebook execution)

Useful for data analysis tasks where you want Claude to explore a dataset and report findings end-to-end.

---

## Example 3 — Custom Tool Sets

You can give Claude a new set of tools beyond its defaults, expanding what it can interact with.

> **See:** `image10.png` (setup), `image11.png`, `image12.png`, `image13.png` (solution steps)

---

## Example 4 — Claude Code Inside GitHub Actions

Claude Code can run inside a GitHub Action and be **triggered automatically** based on events like:
- Creating a pull request
- Being mentioned directly inside an issue (`@claude`)

> **See:** `image14.png` (trigger setup), `image15.png` (PR review example)

When running on GitHub, Claude gets access to additional GitHub-specific tools:
- Creating comments
- Creating commits
- Opening pull requests

**Common use case:** Automatically review every pull request when it's opened.

---

## Integration Options

### Option 1 — Call the API directly in a workflow step

```yaml
- name: Run Claude
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
  run: |
    curl https://api.anthropic.com/v1/messages \
      -H "x-api-key: $ANTHROPIC_API_KEY" \
      -H "anthropic-version: 2023-06-01" \
      -H "content-type: application/json" \
      -d '{
        "model": "claude-sonnet-4-20250514",
        "max_tokens": 1024,
        "messages": [{"role": "user", "content": "Review this PR for issues"}]
      }'
```

---

### Option 2 — Use the official `claude-code-action`

Lets team members tag `@claude` in PR comments and get a response.

```yaml
name: Claude PR Review
on:
  issue_comment:
    types: [created]

jobs:
  claude:
    if: contains(github.event.comment.body, '@claude')
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

---

### Option 3 — Autonomous code changes

Claude can make code changes itself — e.g., fix failing tests and commit the result.

```yaml
- uses: anthropics/claude-code-action@v1
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    prompt: "Fix any failing tests and commit the result"
```

---

## Setup

1. Add `ANTHROPIC_API_KEY` to **Settings → Secrets and variables → Actions**
2. Reference it as `${{ secrets.ANTHROPIC_API_KEY }}`

---

## Cloud Provider Docs

- **AWS Bedrock:** https://code.claude.com/docs/en/amazon-bedrock
- **Google Cloud Vertex:** https://code.claude.com/docs/en/google-vertex-ai