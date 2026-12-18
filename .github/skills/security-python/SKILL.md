---
name: security-python
description: Prepare and stage Azure App Service Team Blog posts about Python security releases for the built-in Python runtimes on App Service for Linux. Use for Python runtime or bundled pip patch announcements, impact guidance, or rollout updates.
---

# Python security releases on Azure App Service

Produce one customer-facing App Service on Linux post for a Python security release. Azure Functions is out of scope; link to a confirmed companion post when one exists.

Read [release research](references/release-research.md) and the [article contract](references/article-contract.md).

## Intake before release research

Use `ask_user` to confirm release-specific inputs before querying sources or drafting. Prefill facts the user supplied and ask about gaps; do not make the user repeat confirmed answers. Offer `Unknown` or `Not applicable` where appropriate.

| Ask for | What to capture |
|---|---|
| Release and byline | Upstream release date, CVE or incident identifiers, preferred publication date, and author. |
| Product scope | Which Python release lines are built into App Service on Linux for this release, which upstream lines to exclude, and whether bundled pip, certifi, or other packages changed. |
| Combined post | If Node.js ships a security release the same day, ask whether to combine them in one Linux post. |
| Rollout | As-of date and confirmed status for the Latest and Standard channels. Record unknowns. |
| Impact and CVE scope | Confirmed applicability caveats, which advisories to call out, and the approved source or designated Teams triage chat. |
| Related coverage | Confirmed companion paths (Node.js, certificate, or other same-day updates) and whether to include channel-switch steps. |

## Workflow

1. After intake, consult the designated Teams triage chat first for platform impact and rollout. Research the upstream release independently. If triage is ambiguous, unavailable, or incomplete, use `ask_user` to confirm the missing product facts.
2. Check `_posts` for existing coverage. Update a confirmed target only when requested; do not silently overwrite an existing post or duplicate coverage.
3. Keep a private evidence summary that separates upstream release facts, App Service applicability, and confirmed rollout status. Upstream availability does not mean the platform has shipped it.
4. Draft using the article contract. For a combined Node.js and Python post, also follow the `security-node` research and contract for the Node.js sections. Open for review when an editor is available and re-read any reviewed file before staging.
5. Stage only the intended post after validation. If a necessary fact remains unknown, report the blocker instead of staging unsupported claims.

Return the staged path (or why nothing was staged), material rollout caveats, and companion link status. Do not commit, push, create a PR, or publish unless separately requested.
