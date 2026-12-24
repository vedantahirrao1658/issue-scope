# IssueScope

A lightweight, single-file browser tool that analyzes raw GitHub issues before you start working on them—running completely client-side with no API keys required.

## Who It Helps

- **First-time open-source contributors** unsure whether an issue has enough detail or matches their current skillset.
- **SWoC (Social Winter of Code) contributors** who want to quickly vet issues, spot missing information, and leave a clear first comment.

## Features

- **Readiness Score (0–100):** Evaluates how clear and actionable an issue description is.
- **What May Be Missing:** Highlights gaps such as missing reproduction steps, expected behavior, or screenshots/logs.
- **Skill Match & Other Tech Mentioned:** Compares the issue text against your listed skills and flags other technologies mentioned.
- **Suggested Comment:** Drafts a polite, copy-ready GitHub comment to claim the issue or ask for clarification.
- **Copy Full Report & Load Sample:** Export the full analysis as Markdown or test the tool with a built-in sample issue in one click.

## How to Use

1. Open `index.html` directly in your browser (or visit the live GitHub Pages site).
2. Paste a GitHub issue's title and description into the **GitHub issue** box—or click **+ Load sample**.
3. Enter your skills as a comma-separated list (for example, `HTML, CSS, JavaScript`).
4. Click **Analyze Issue** to review the readiness score, missing details, skill matches, and suggested comment.
