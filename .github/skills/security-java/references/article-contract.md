# Java security post contract

Use `_posts/YYYY-MM-DD-java-<issue>-security-update-app-service.md` for a combined post, or append `-linux` or `-windows` when split, dated to the confirmed publication date. If there is no short issue name, use `java-security-update`. Use a title such as `Java <Issue> Security Updates on Azure App Service`. The title must identify this release: use a named issue (for example, `Java4Shell`), and otherwise add the advisory date or headline CVE ID, as in `Java Security Update (<advisory date>) on Azure App Service`. Set `author_name` from intake, `category: security`, `toc: true`, and `toc_sticky: true`. Do not repeat the title as a body H1.

## Opening

- Start with dated update banners, newest first, stating confirmed progress and restart behavior per operating system. Do not present an unknown status as complete, underway, or scheduled.
- Open the prose with bold, specific reassurance: name the built-in Java stacks that receive the fix automatically and what customers must do (for example, restart on Windows). Distinguish automatic delivery from already running the fixed runtime.
- Next state confirmed non-applicability (for example, unaffected major versions). Only then describe severity and the reason for an accelerated rollout, if confirmed.
- Link the official advisory. Cross-link companion posts only once they are on `master` (see Ending).

## Body

| Section | Include |
|---|---|
| Rollout status | A table by operating system, stating that it covers platform-managed stacks only. For the Linux channel table, use these rows and wording: **Latest** receives the fix **first**, followed by the confirmed status (for example, "The rollout has started."); **Standard** (default) receives the fix through an **accelerated Safe Deployment Practices (SDP)** rollout; **Extended** follows Standard and receives the fix **last**. These rows describe the rollout order, not separate unknowns; do not add "not yet confirmed" wording for Standard or Extended. Report progress beyond that sequence only when confirmed. State that changing the channel does not change the configured release line. |
| Fixed versions | Release line and first fixed version for the shipped distribution or server, with links. Note exceptions for specific editions only when verified. |
| What you should do | Verify the runtime the running app uses; restart when required; move off unsupported lines; rebuild custom containers and bundled runtimes or servers; follow normal validation before production. Linux: always include an Extended step: Extended typically stays one release behind Standard, so it receives the fix last; recommend switching to **Standard** or **Latest**. |
| Verify your runtime version | Linux: `az webapp exec` (with the verified CLI minimum) then `java -version`. Both: log `System.getProperty("java.version")` (and the server version, if relevant) at startup and check logs across instances. Warn against exposing diagnostics on an unauthenticated endpoint. |
| What the update addresses | Concise customer-impact description of the called-out CVEs, linked to primary advisories. |

## Ending

End every post with `## Related updates`, then `## Stay informed` (one sentence on how this post will be updated, without promising updates that were not agreed), then a one-line thank-you such as `Thank you for helping us keep your <runtime> apps on Azure App Service secure.` Do not add a summary section.

Use `post_url` only for posts that are already on `master`. A `post_url` to an unmerged post, including the companion post for the other operating system, breaks the Jekyll build; leave it out and add the link in a later update after the companion merges.

Do not include locale segments such as `/en/` or `/en-us/` in links.

## Review and staging

Re-read the completed post. Verify front matter, version and CVE claims, per-platform status, restart guidance, and that reassurance precedes severity. Remove private links, internal rollout stages, incident severity labels, and research notes. Run `git diff --check -- <post-path>`, stage only with `git add -- <post-path>`, and run `git diff --cached --check -- <post-path>`. Preserve unrelated changes. Do not commit, push, create a PR, or publish unless separately requested. If a pull request is requested, create it against `master` from a branch that contains only the post file. Do not stack it on a skill branch or another unmerged branch. Use the contributor's own GitHub account setup; do not hard-code an account.
