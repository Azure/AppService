---
name: security-java
description: Prepare and stage Azure App Service Team Blog posts about Java security releases (JDK, Tomcat, or JBoss EAP) for the built-in Java stacks on App Service for Linux and Windows. Use for Java runtime patch announcements, impact guidance, or rollout updates.
---

# Java security releases on Azure App Service

Produce a customer-facing App Service post for a security release in the JDK or a built-in Java application server. Cover only Java. Other runtimes released the same day get their own posts from their own skills; reference them only as links. Azure Functions and Azure Spring Apps are out of scope; link to a confirmed companion post when one exists.

Read [release research](references/release-research.md) and the [article contract](references/article-contract.md).

## Intake before release research

Use `ask_user` to confirm release-specific inputs before querying sources or drafting. Prefill facts the user supplied and ask about gaps; do not make the user repeat confirmed answers. Offer `Unknown` or `Not applicable` where appropriate.

| Ask for | What to capture |
|---|---|
| Release and byline | Upstream release date, CVE identifiers, a short issue name if one is used (for example, `Java4Shell`), preferred publication date, and author. |
| Component scope | JDK (which distribution App Service ships, such as the Microsoft Build of OpenJDK), Tomcat, or JBoss EAP; affected and unaffected major lines. |
| Operating systems | Linux, Windows, or both. Default to one post covering both with a per-platform status table; ask before splitting. If split, draft one operating system per run and session, in that session's own worktree, so its diff can be reviewed on its own. If both are in scope, ask which to draft first and offer to start a separate session for the other. Each operating system post gets its own branch and PR because they ship at different times. |
| Rollout | As-of date and confirmed status per operating system and Linux channel; whether apps restart automatically or must be restarted to pick up the update. Record unknowns. |
| Impact and CVE scope | Confirmed applicability caveats (for example, unaffected major versions), which advisories to call out, and the approved source or designated Teams triage chat. |
| Related coverage | Paths of related posts to link that are already on `master` and whether to include channel-switch steps. |

## Workflow

1. After intake, consult the designated Teams triage chat first for platform impact and rollout. Research the upstream release independently. If triage is ambiguous, unavailable, or incomplete, use `ask_user` to confirm the missing product facts.
2. Check `_posts` for existing coverage. Update a confirmed target only when requested; do not silently overwrite an existing post or duplicate coverage.
3. Keep a private evidence summary that separates upstream release facts, App Service applicability, and confirmed rollout and restart behavior for each operating system. Upstream availability does not mean the platform has shipped it.
4. Draft using the article contract. Open for review when an editor is available and re-read any reviewed file before staging.
5. Stage only the intended post after validation. If a necessary fact remains unknown, report the blocker instead of staging unsupported claims.

Return the staged path (or why nothing was staged), material rollout caveats, and companion link status. Do not commit, push, create a PR, or publish unless separately requested. If a pull request is requested, create it against `master` from a branch that contains only the post file. Do not stack it on a skill branch or another unmerged branch. Use the contributor's own GitHub account setup; do not hard-code an account.
