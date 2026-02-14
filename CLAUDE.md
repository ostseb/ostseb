# CLAUDE.md

## Project Overview

This is **Sebastian Österberg's GitHub profile repository** (`ostseb/ostseb`). It is a special GitHub repository whose `README.md` is displayed on the owner's GitHub profile page.

- **Owner:** Sebastian Österberg (kattfanse@gmail.com)
- **Location:** Kalmar, Sweden
- **Business:** [Codebrain](https://github.com/goa-codebet) — a tech agency

## Repository Structure

```
.
├── README.md      # The GitHub profile content (only tracked file)
└── CLAUDE.md      # This file — guidance for AI assistants
```

This is a single-file content repository. There is no application code, no dependencies, no build system, and no CI/CD pipeline.

## Key Facts

- **Language:** GitHub-flavored Markdown only
- **Build tools:** None
- **Package manager:** None
- **Tests:** None
- **Linting/Formatting:** None
- **CI/CD:** None
- **Dependencies:** None

## Development Guidelines

### Editing the Profile

The only functional file is `README.md`. It contains:
- A greeting and introduction
- An embedded image from `https://s7n.se/cb.png` (Codebrain logo)
- A link to the Codebrain GitHub organization (`goa-codebet`)
- A commented-out GitHub profile template section

### Conventions

- The README uses emoji sparingly for personality (👋, 🤓)
- External links use full URLs (e.g., `https://github.com/goa-codebet`), not relative paths
- The Codebrain logo is right-aligned using an `<img>` tag with `align=right`

### Things to Avoid

- Do not remove the commented-out template section at the bottom of README.md — it is standard for GitHub profile repos
- Do not change the external image URL without confirming the new URL is valid
- Do not add build tooling or CI — this is a static content repository
