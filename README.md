# GitHub Statistics

Small script to count unique days with commits per author for a GitHub repository (a proxy for
“days of coding”) using the GitHub REST API.

## What this tool does

- **Developer-days per author**: counts how many distinct calendar days each author committed.
- **Calendar days with activity**: how many days had at least one commit.
- **Commit totals**: total commits in the selected period.
- **Pull request summary**: counts of open, closed, and merged pull requests.
- **Date filtering**: optional `--since` / `--until` filters by commit/PR dates.
- **Repo auto-detection**: if you run it inside a git repo with a GitHub `origin`,
  it can infer the `owner/repo` automatically.

## Requirements

- **Python**: `>=3.10, <4.0`
- **Poetry**: for dependency management and running the script
- **Git**: needed if you want the repo to be auto-detected from `origin`
- **GitHub token (recommended)**:
  - Public repos: optional but increases rate limits
  - Private repos: required

## Installation

From the repository root:

```bash
poetry install
```

This will create a virtual environment and install the dependencies defined in
`pyproject.toml` (notably `python-dotenv`).

## Configuration (`.env`)

Create a `.env` file at the repository root (you can create a personal access
token from your GitHub account settings under **Developer settings → Personal
access tokens**):

```bash
GITHUB_TOKEN=ghp_your_personal_access_token_here
```

Notes:

- The token needs at least `repo` scope for private repositories.
- For public repositories, no token is required.

## Usage

General form (from the repository root):

```bash
poetry run python scripts/github-coding-days.py [owner/repo] [--since YYYY-MM-DD] [--until YYYY-MM-DD]
```

Examples:

```bash
# Explicit repo
poetry run python scripts/github-coding-days.py chairemobilite/evolution --since 2024-01-01

# Auto-detect repo from git remote "origin"
cd /path/to/some/repo
poetry run python /home/sam/Code/github_statistics/scripts/github-coding-days.py --since 2024-01-01 --until 2024-12-31
```

Arguments:

- **`repo` (positional, optional)**: `owner/repo` string. If omitted, the script
  tries to infer it from `git remote get-url origin`.
- **`--since YYYY-MM-DD`**: only include commits on or after this date.
- **`--until YYYY-MM-DD`**: only include commits on or before this date.

If both `--since` and `--until` are provided, `--since` must be on or before
`--until`.

## Output

The script prints a human-readable report, for example:

- **Summary**:
  - Repository name
  - First/last commit dates in range
  - Calendar days with at least one commit
  - Developer-days (sum of each author’s active days)
  - Total commits
- **Pull requests**:
  - Total PRs
  - Open / closed / merged counts
- **Days per author**:
  - For each author: days with commits and total commit count

## Limitations and notes

- Uses the GitHub REST API and is subject to rate limits.
- Only looks at the repository’s default branch (as exposed by the commits API).
- Date filters apply to commit timestamps (and PR `created_at` for PR filtering).
- Network issues or missing permissions will surface as GitHub API errors.

## Development

- Main script: `scripts/github-coding-days.py`
- Dependency management: `poetry` via `pyproject.toml`
- To add new scripts, prefer:
  - Placing them under `scripts/`
  - Using `poetry` for any new dependencies

Feel free to open issues or PRs to improve the scripts or documentation.

## License

This project is licensed under the MIT License. See `LICENSE` for details.
