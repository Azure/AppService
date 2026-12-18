# Python security post contract

Use `_posts/YYYY-MM-DD-python-security-release-app-service-linux.md`, or `_posts/YYYY-MM-DD-node-python-security-release-app-service-linux.md` for a combined post, dated to the confirmed publication date. Use a title such as `Python Security Release (<release date>): Updates for Azure App Service for Linux`; add `Emergency` or `Critical` only when supported by upstream evidence. Set `author_name` from intake, `category: security`, `toc: true`, and `toc_sticky: true`. Do not repeat the title as a body H1.

## Opening

- Start with a dated update banner that states confirmed rollout progress by channel. Do not present an unknown status as complete, underway, or scheduled.
- Open the prose with bold, specific reassurance: name the built-in Python runtimes that receive the patched version automatically and whether customers must act. Distinguish automatic delivery from already running the patched runtime.
- Next state confirmed applicability limits. Only then describe upstream severity and the reason for an accelerated rollout, if confirmed.
- Link the official release announcement. Cross-link companion posts only when confirmed and resolvable.

## Body

| Section | Include |
|---|---|
| Patched versions | A short summary of the fixes, and a table of release line, updated version, and release-page link. State that the table is not confirmation that an app already runs these versions. |
| App dependencies | In bold, state that updating the platform runtime does not update packages in existing virtual environments. Link official guidance for updating pip, certifi, or affected packages, then rebuild and redeploy. |
| What we are doing | Channel status table, and that changing channel does not change the configured release line. |
| What you should do | Built-in versus customer-managed responsibility; move off EOL release lines; update app-managed packages; rebuild custom containers and update bring-your-own runtimes; channel guidance only when verified. |
| Verify your runtime version | `az webapp exec` (with the verified CLI minimum) then `python --version`; use the interactive shell, not detached execute mode. |
| Related updates and Stay informed | Verified `post_url` links. Do not promise updates that were not agreed. |

## Review and staging

Re-read the completed post. Verify front matter, version and CVE claims, dated status, and that reassurance precedes severity. Remove private links, internal rollout stages, incident severity labels, and research notes. Run `git diff --check -- <post-path>`, stage only with `git add -- <post-path>`, and run `git diff --cached --check -- <post-path>`. Preserve unrelated changes. Do not commit, push, create a PR, or publish unless separately requested.
