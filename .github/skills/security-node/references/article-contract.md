# Node.js security post contract

Use `_posts/YYYY-MM-DD-node-security-release-app-service-linux.md` and `...-app-service-windows.md`, dated to the confirmed publication date. Use the title `Critical Node.js <major> Security Update (<identifier>) for Azure App Service on Linux` (or `on Windows`). The identifier makes the title specific to this release: use the advisory date in the same format as the body dates (for example, `December 17, 2026`), or the CVE ID when one CVE is the headline. Use `Critical` only when the advisory supports it, and keep the Linux and Windows titles parallel. Set `author_name` from intake, `category: security`, `toc: true`, and `toc_sticky: true`. Do not repeat the title as a body H1.

## Opening

- Start with a dated update banner that states confirmed rollout progress for this operating system. Do not present an unknown status as complete, underway, or scheduled.
- Open the prose with bold, specific reassurance: name the built-in Node.js runtimes that receive the patched version automatically and whether customers must act. Distinguish automatic delivery from already running the patched runtime.
- Next state confirmed applicability limits. Only then describe upstream severity and the reason for an accelerated rollout, if confirmed.
- Link the official security announcement. Cross-link companion posts only once they are on `master` (see Ending).

## Body

| Section | Include |
|---|---|
| Patched versions | Highest severity per line, a short summary of the notable fixes, and a table of release line, patched version, and release-post link. State that the table is not confirmation that an app already runs these versions. Point to the announcement for the full list. |
| What we are doing | Linux: for the channel table, use these rows and wording: **Latest** receives the fix **first**, followed by the confirmed status (for example, "The rollout has started."); **Standard** (default) receives the fix through an **accelerated Safe Deployment Practices (SDP)** rollout; **Extended** follows Standard and receives the fix **last**. These rows describe the rollout order, not separate unknowns; do not add "not yet confirmed" wording for Standard or Extended. Report progress beyond that sequence only when confirmed. State that changing the channel does not change the configured release line. Windows: confirmed SDP status, and that Platform Release Channels (Latest, Standard, Extended) do not apply. Scope each post to its operating system. |
| What you should do | Built-in versus customer-managed responsibility; move off EOL release lines; review pinned versions as described in current Microsoft Learn guidance; rebuild custom containers and update bring-your-own binaries. Linux: always include an Extended step: Extended typically stays one release behind Standard, so it receives the fix last; recommend switching to **Standard** or **Latest**. Windows: restart after the rollout reaches the app. |
| Verify your runtime version | Linux: `az webapp exec` (with the verified CLI minimum) then `node --version`; use the interactive shell, not detached execute mode. Windows: log `process.version` at startup and check logs across instances. Warn against exposing diagnostics on an unauthenticated endpoint. |

## Ending

End every post with `## Related updates`, then `## Stay informed` (one sentence on how this post will be updated, without promising updates that were not agreed), then a one-line thank-you such as `Thank you for helping us keep your <runtime> apps on Azure App Service secure.` Do not add a summary section.

Use `post_url` only for posts that are already on `master`. A `post_url` to an unmerged post, including the companion post for the other operating system, breaks the Jekyll build; leave it out and add the link in a later update after the companion merges.

Do not include locale segments such as `/en/` or `/en-us/` in links.

## Review and staging

Re-read each completed post. Verify front matter, version and severity claims, operating-system scoping, dated status, and that reassurance precedes severity. Remove private links, internal rollout stages, incident severity labels, and research notes. Run `git diff --check -- <post-path>`, stage only with `git add -- <post-path>`, and run `git diff --cached --check -- <post-path>`. Preserve unrelated changes. Do not commit, push, create a PR, or publish unless separately requested. If a pull request is requested, create it against `master` from a branch that contains only the post file. Do not stack it on a skill branch or another unmerged branch. Use the contributor's own GitHub account setup; do not hard-code an account.
