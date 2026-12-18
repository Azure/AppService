# Node.js security post contract

Use `_posts/YYYY-MM-DD-node-security-release-app-service-linux.md` and `...-app-service-windows.md`, or `_posts/YYYY-MM-DD-node-python-security-release-app-service-linux.md` for a combined Linux post, dated to the confirmed publication date. Use a title such as `Node.js Security Release (<release date>): Updates for Azure App Service for Linux`; add `Emergency` or `Critical` only when supported by upstream evidence. Set `author_name` from intake, `category: security`, `toc: true`, and `toc_sticky: true`. Do not repeat the title as a body H1.

## Opening

- Start with a dated update banner that states confirmed rollout progress for this operating system. Do not present an unknown status as complete, underway, or scheduled.
- Open the prose with bold, specific reassurance: name the built-in Node.js runtimes that receive the patched version automatically and whether customers must act. Distinguish automatic delivery from already running the patched runtime.
- Next state confirmed applicability limits. Only then describe upstream severity and the reason for an accelerated rollout, if confirmed.
- Link the official security announcement. Cross-link companion posts only when confirmed and resolvable.

## Body

| Section | Include |
|---|---|
| Patched versions | Highest severity per line, a short summary of the notable fixes, and a table of release line, patched version, and release-post link. State that the table is not confirmation that an app already runs these versions. Point to the announcement for the full list. |
| What we are doing | Linux: channel status table and that changing channel does not change the configured release line. Windows: SDP status and that Platform Release Channels do not apply. Scope each post to its operating system. |
| What you should do | Built-in versus customer-managed responsibility; move off EOL release lines; review pinned versions as described in current Microsoft Learn guidance; rebuild custom containers and update bring-your-own binaries; channel guidance only when verified. |
| Verify your runtime version | Linux: `az webapp exec` (with the verified CLI minimum) then `node --version`; use the interactive shell, not detached execute mode. Windows: log `process.version` at startup and check logs across instances. Warn against exposing diagnostics on an unauthenticated endpoint. |
| Related updates and Stay informed | Verified `post_url` links. Do not promise updates that were not agreed. |

## Review and staging

Re-read each completed post. Verify front matter, version and severity claims, operating-system scoping, dated status, and that reassurance precedes severity. Remove private links, internal rollout stages, incident severity labels, and research notes. Run `git diff --check -- <post-path>`, stage only with `git add -- <post-path>`, and run `git diff --cached --check -- <post-path>`. Preserve unrelated changes. Do not commit, push, create a PR, or publish unless separately requested.
