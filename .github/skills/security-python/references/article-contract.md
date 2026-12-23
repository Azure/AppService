# Python security post contract

Use `_posts/YYYY-MM-DD-python-security-release-app-service-linux.md`, dated to the confirmed publication date. Use a title such as `Python Security Release (<release date>): Updates for Azure App Service for Linux`; add `Emergency` or `Critical` only when supported by upstream evidence. Set `author_name` from intake, `category: security`, `toc: true`, and `toc_sticky: true`. Do not repeat the title as a body H1.

## Opening

- Start with a dated update banner that states confirmed rollout progress by channel. Do not present an unknown status as complete, underway, or scheduled.
- Open the prose with bold, specific reassurance: name the built-in Python runtimes that receive the patched version automatically and whether customers must act. Distinguish automatic delivery from already running the patched runtime.
- Next state confirmed applicability limits. Only then describe upstream severity and the reason for an accelerated rollout, if confirmed.
- Link the official release announcement. Cross-link companion posts only once they are on `master` (see Ending).

## Body

| Section | Include |
|---|---|
| Patched versions | A short summary of the fixes, and a table of release line, updated version, and release-page link. State that the table is not confirmation that an app already runs these versions. |
| App dependencies | In bold, state that updating the platform runtime does not update packages in existing virtual environments. Link official guidance for updating pip, certifi, or affected packages, then rebuild and redeploy. |
| What we are doing | For the channel table, use these rows and wording: **Latest** receives the fix **first**, followed by the confirmed status (for example, "The rollout has started."); **Standard** (default) receives the fix through an **accelerated Safe Deployment Practices (SDP)** rollout; **Extended** follows Standard and receives the fix **last**. These rows describe the rollout order, not separate unknowns; do not add "not yet confirmed" wording for Standard or Extended. Report progress beyond that sequence only when confirmed. State that changing the channel does not change the configured release line. |
| What you should do | Built-in versus customer-managed responsibility; move off EOL release lines; update app-managed packages; rebuild custom containers and update bring-your-own runtimes. Always include an Extended step: Extended typically stays one release behind Standard, so it receives the fix last; recommend switching to **Standard** or **Latest**. |
| Verify your runtime version | `az webapp exec` (with the verified CLI minimum) then `python --version`; use the interactive shell, not detached execute mode. |

## Ending

End every post with `## Related updates`, then `## Stay informed` (one sentence on how this post will be updated, without promising updates that were not agreed), then a one-line thank-you such as `Thank you for helping us keep your <runtime> apps on Azure App Service secure.` Do not add a summary section.

Use `post_url` only for posts that are already on `master`. A `post_url` to an unmerged post, including the companion post for the other operating system, breaks the Jekyll build; leave it out and add the link in a later update after the companion merges.

Do not include locale segments such as `/en/` or `/en-us/` in links.

## Review and staging

Re-read the completed post. Verify front matter, version and CVE claims, dated status, and that reassurance precedes severity. Remove private links, internal rollout stages, incident severity labels, and research notes. Run `git diff --check -- <post-path>`, stage only with `git add -- <post-path>`, and run `git diff --cached --check -- <post-path>`. Preserve unrelated changes. Do not commit, push, create a PR, or publish unless separately requested. If a pull request is requested, create it against `master` from a branch that contains only the post file. Do not stack it on a skill branch or another unmerged branch. Use the contributor's own GitHub account setup; do not hard-code an account.
