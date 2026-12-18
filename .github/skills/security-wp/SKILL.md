---
name: security-wp
description: Prepare and stage Azure App Service Team Blog posts about verified security fixes shipped in the official WordPress on App Service image, including PHP, WordPress core, and bundled components. Use security-php for the built-in PHP runtime post.
---

# WordPress security releases on Azure App Service

Produce one customer-facing post about the official WordPress on App Service image. An upstream fix alone is not proof the image includes it. Do not generate a separate PHP post from this workflow.

Read [release research](references/release-research.md) and the [article contract](references/article-contract.md).

## Intake before release research

Use `ask_user` before querying sources or drafting. Prefill facts already provided and ask about gaps; do not make the user repeat confirmed answers. Offer `Unknown` or `Not applicable` where appropriate.

| Ask for | What to capture |
|---|---|
| Release and byline | Component (PHP, WordPress core, or another bundled component), advisory/version identifiers, release date, preferred publication date if different, and author. |
| Image scope | Official image variants, affected and fixed component versions if known, eligible automatic updates, and variants with a different migration or patch path. For a PHP incident, ask which built-in PHP lines are relevant if the post references them; do not assume the WordPress image matches them. |
| Rollout | As-of date and confirmed status by image or channel, if channels apply to the offering; whether to include channel guidance. Do not assume the built-in PHP channel model applies. |
| Impact and CVE scope | Confirmed applicability or configuration caveats, how much advisory detail to include (suggest linking to the PHP companion for PHP cases), and the approved source or designated Teams triage chat. |
| Related coverage | PHP companion path when relevant and already on `master`, and whether to include Windows, Azure Stack Hub, or other platform callouts. |

## Workflow

1. After intake, consult the designated Teams triage chat first for image applicability and rollout. Verify the upstream component's release independently and confirm the fix in an official image build and its rollout state separately. Use `ask_user` if triage or image status is unclear or unavailable.
2. Check `_posts` for existing coverage. Update a confirmed target only when requested; do not silently overwrite an existing post or duplicate coverage.
3. Keep a private evidence summary. Do not infer this offering's status from the built-in PHP rollout or copy its CVE table by default.
4. Draft using the article contract. Open for review when an editor is available and re-read any reviewed file before staging.
5. Validate and stage only the intended post. If a necessary fact remains unknown, report the blocker instead of staging unsupported claims.

Return the staged path (or why no post was staged), material rollout caveats, and the companion link status. Do not commit, push, create a PR, or publish unless separately requested. If a pull request is requested, create it against `master` from a branch that contains only the post file. Do not stack it on a skill branch or another unmerged branch. Use the contributor's own GitHub account setup; do not hard-code an account.
