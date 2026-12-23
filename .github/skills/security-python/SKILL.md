---
name: security-python
description: Prepare and stage Azure App Service Team Blog posts about Python security releases for the built-in Python runtimes on App Service for Linux. Use for Python runtime or bundled pip patch announcements, impact guidance, or rollout updates.
---

# Python security releases on Azure App Service

Produce one customer-facing App Service on Linux post for a Python security release, one post per run and session. Built-in Python is Linux-only today; if Windows applicability is ever confirmed, draft that post in a separate session with its own branch and PR. Cover only Python. Other runtimes released the same day get their own posts from their own skills; reference them only as links. Azure Functions is out of scope; link to a confirmed companion post when one exists.

Read [release research](references/release-research.md) and the [article contract](references/article-contract.md).

## Intake before release research

Use `ask_user` to confirm release-specific inputs before querying sources or drafting. Prefill facts the user supplied and ask about gaps; do not make the user repeat confirmed answers. Offer `Unknown` or `Not applicable` where appropriate.

| Ask for | What to capture |
|---|---|
| Release and byline | Upstream release date, CVE or incident identifiers, preferred publication date, and author. |
| Product scope | Which Python release lines are built into App Service on Linux for this release, which upstream lines to exclude, and whether bundled pip, certifi, or other packages changed. |
| Rollout | As-of date and confirmed Latest status (Standard and Extended follow the standard sequence in the article contract; ask only whether anything beyond it is confirmed). Record unknowns. |
| Impact and CVE scope | Confirmed applicability caveats, which advisories to call out, and the approved source or designated Teams triage chat. |
| Related coverage | Paths of related posts to link that are already on `master` (for example, earlier Python or certificate security posts) and whether to include channel-switch steps. |

## Workflow

1. After intake, consult the designated Teams triage chat first for platform impact and rollout. Research the upstream release independently. If triage is ambiguous, unavailable, or incomplete, use `ask_user` to confirm the missing product facts.
2. Check `_posts` for existing coverage. Update a confirmed target only when requested; do not silently overwrite an existing post or duplicate coverage.
3. Keep a private evidence summary that separates upstream release facts, App Service applicability, and confirmed rollout status. Upstream availability does not mean the platform has shipped it.
4. Draft using the article contract. Open for review when an editor is available and re-read any reviewed file before staging.
5. Stage only the intended post after validation. If a necessary fact remains unknown, report the blocker instead of staging unsupported claims.

Return the staged path (or why nothing was staged), material rollout caveats, and companion link status. Do not commit, push, create a PR, or publish unless separately requested. If a pull request is requested, create it against `master` from a branch that contains only the post file. Do not stack it on a skill branch or another unmerged branch. Use the contributor's own GitHub account setup; do not hard-code an account.
