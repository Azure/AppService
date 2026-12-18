# .NET security post contract

Use `_posts/YYYY-MM-DD-dotnet-<issue>-security-update-app-service-linux.md` and `...-app-service-windows.md`, dated to the confirmed publication date. If there is no short issue name, use `dotnet-security-update`. Use a title such as `.NET <Issue> Security Updates on Azure App Service for Linux`. The title must identify this release: use a named issue (for example, `Brotli`), and otherwise add the advisory date or headline CVE ID, as in `.NET Security Update (<advisory date>) on Azure App Service for Linux`. Keep the Linux and Windows titles parallel. Set `author_name` from intake, `category: security`, `toc: true`, and `toc_sticky: true`. Do not repeat the title as a body H1.

## Opening

- Start with a dated update banner that states confirmed rollout progress for this operating system. Do not present an unknown status as complete, underway, or scheduled.
- Open the prose with bold, specific reassurance: name the built-in runtimes that receive the patched version automatically and what, if anything, customers must do (for example, restart on Windows). Distinguish automatic delivery from already running the patched runtime.
- Next state confirmed non-applicability and default-off exposure limits (for example, ".NET Framework is not affected"; "automatic decompression is not enabled by default"). Only then describe severity and the reason for an accelerated rollout, if confirmed.
- Link the official release notes and MSRC entries. Cross-link companion posts only once they are on `master` (see Ending).

## Body

| Section | Include |
|---|---|
| What the update addresses | Concise customer-impact description of the called-out CVEs, linked to MSRC, and the affected APIs or features. Point to official notes for other fixes. |
| Patched versions | Release line, patched runtime version, and official release-note link. State that the table is not confirmation that an app already runs these versions. |
| What we are doing | Linux: for the channel table, use these rows and wording: **Latest** receives the fix **first**, followed by the confirmed status (for example, "The rollout has started."); **Standard** (default) receives the fix through an **accelerated Safe Deployment Practices (SDP)** rollout; **Extended** follows Standard and receives the fix **last**. These rows describe the rollout order, not separate unknowns; do not add "not yet confirmed" wording for Standard or Extended. Report progress beyond that sequence only when confirmed. State that changing the channel does not change the configured release line. Windows: SDP status, that Platform Release Channels do not apply, and whether a restart picks up the runtime. Scope each post to its operating system. |
| What you should do | Built-in versus customer-managed responsibility; supported release lines; pinned runtime settings and app-managed NuGet packages; rebuild self-contained deployments and custom containers. Linux: always include an Extended step: Extended typically stays one release behind Standard, so it receives the fix last; recommend switching to **Standard** or **Latest**. Windows: restart when required to pick up the runtime. |
| Verify your runtime version | Linux: `az webapp exec` (with the verified CLI minimum) then `dotnet --list-runtimes`, checking `Microsoft.NETCore.App` and `Microsoft.AspNetCore.App`. Both: log `RuntimeInformation.FrameworkDescription` from the running app. Explain that `dotnet --version` reports the SDK, and warn against exposing diagnostics on an unauthenticated endpoint. |

## Ending

End every post with `## Related updates`, then `## Stay informed` (one sentence on how this post will be updated, without promising updates that were not agreed), then a one-line thank-you such as `Thank you for helping us keep your <runtime> apps on Azure App Service secure.` Do not add a summary section.

Use `post_url` only for posts that are already on `master`. A `post_url` to an unmerged post, including the companion post for the other operating system, breaks the Jekyll build; leave it out and add the link in a later update after the companion merges.

Do not include locale segments such as `/en/` or `/en-us/` in links.

## Review and staging

Re-read each completed post. Verify front matter, version and CVE claims, operating-system scoping, dated status, and that reassurance precedes severity. Remove private links, internal rollout stages, incident severity labels, and research notes. Run `git diff --check -- <post-path>`, stage only with `git add -- <post-path>`, and run `git diff --cached --check -- <post-path>`. Preserve unrelated changes. Do not commit, push, create a PR, or publish unless separately requested. If a pull request is requested, create it against `master` from a branch that contains only the post file. Do not stack it on a skill branch or another unmerged branch. Use the contributor's own GitHub account setup; do not hard-code an account.
