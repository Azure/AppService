---
name: security-php
description: Prepare and stage Azure App Service Team Blog posts about PHP security releases for built-in PHP on App Service on Linux. Use for PHP runtime patch announcements, impact guidance, or rollout updates; use security-wp for the official WordPress image.
---

# PHP security releases on Azure App Service

Produce one customer-facing App Service on Linux post. Do not generate a WordPress post from this workflow.

Read [release research](references/release-research.md) and the [article contract](references/article-contract.md).

## Intake before release research

Use `ask_user` to confirm release-specific inputs before querying sources or drafting. Prefill facts the user supplied and ask about gaps; do not make the user repeat confirmed answers. Offer `Unknown` or `Not applicable` where appropriate.

| Ask for | What to capture |
|---|---|
| Release and byline | Release date, version lines or advisory identifiers, preferred publication date if different, and author. |
| Product scope | Which PHP lines are built into App Service on Linux for this release, which upstream lines to exclude, and which deployment types the message covers. |
| Rollout | As-of date and confirmed Latest, Standard, and Extended status; whether to include channel recommendations and switch steps. Record unknowns per channel. |
| Impact and CVE scope | Customer-facing applicability or configuration caveats already confirmed; which severities to call out (suggest Critical only, with upstream release notes for the rest); approved impact/rollout source or designated Teams triage chat. |
| Related coverage | Whether Windows, Azure Stack Hub, and WordPress callouts are in scope; WordPress companion path if it is already on `master`. |

## Workflow

1. After intake, consult the designated Teams triage chat first for platform impact and rollout. Research the upstream PHP release independently. If triage is ambiguous, unavailable, or incomplete, use `ask_user` to confirm the missing product facts.
2. Check `_posts` for existing coverage. Update a confirmed target only when requested; do not silently overwrite an existing post or duplicate coverage.
3. Keep a private evidence summary that separates upstream release facts, App Service applicability, and confirmed rollout status. Never assume that upstream availability means the platform has shipped.
4. Draft using the article contract. Open for review when an editor is available and re-read any reviewed file before staging.
5. Stage only the intended post after validation. If a necessary fact remains unknown, report the blocker instead of staging unsupported claims.

Return the staged path (or why no post was staged), material rollout caveats, and the companion link status. Do not commit, push, create a PR, or publish unless separately requested. If a pull request is requested, create it against `master` from a branch that contains only the post file. Do not stack it on a skill branch or another unmerged branch. Use the contributor's own GitHub account setup; do not hard-code an account.
