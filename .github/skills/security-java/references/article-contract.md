# Java security post contract

Use `_posts/YYYY-MM-DD-java-<issue>-security-update-app-service.md` for a combined post, or append `-linux` or `-windows` when split, dated to the confirmed publication date. If there is no short issue name, use `java-security-update`. Use a title such as `Java <Issue> Security Updates on Azure App Service`. Set `author_name` from intake, `category: security`, `toc: true`, and `toc_sticky: true`. Do not repeat the title as a body H1.

## Opening

- Start with dated update banners, newest first, stating confirmed progress and restart behavior per operating system. Do not present an unknown status as complete, underway, or scheduled.
- Open the prose with bold, specific reassurance: name the built-in Java stacks that receive the fix automatically and what customers must do (for example, restart on Windows). Distinguish automatic delivery from already running the fixed runtime.
- Next state confirmed non-applicability (for example, unaffected major versions). Only then describe severity and the reason for an accelerated rollout, if confirmed.
- Link the official advisory. Cross-link companion posts only when confirmed and resolvable.

## Body

| Section | Include |
|---|---|
| Rollout status | A table by operating system (and Linux channel when relevant), stating that it covers platform-managed stacks only. |
| Fixed versions | Release line and first fixed version for the shipped distribution or server, with links. Note exceptions for specific editions only when verified. |
| What you should do | Verify the runtime the running app uses; restart when required; move off unsupported lines; rebuild custom containers and bundled runtimes or servers; follow normal validation before production. |
| Verify your runtime version | Linux: `az webapp exec` (with the verified CLI minimum) then `java -version`. Both: log `System.getProperty("java.version")` (and the server version, if relevant) at startup and check logs across instances. Warn against exposing diagnostics on an unauthenticated endpoint. |
| What the update addresses | Concise customer-impact description of the called-out CVEs, linked to primary advisories. |
| Related updates | Verified `post_url` links. |

## Review and staging

Re-read the completed post. Verify front matter, version and CVE claims, per-platform status, restart guidance, and that reassurance precedes severity. Remove private links, internal rollout stages, incident severity labels, and research notes. Run `git diff --check -- <post-path>`, stage only with `git add -- <post-path>`, and run `git diff --cached --check -- <post-path>`. Preserve unrelated changes. Do not commit, push, create a PR, or publish unless separately requested.
