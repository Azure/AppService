# Node.js release research

## Platform triage

- Start with the Teams security triage chat designated by the user or already supplied in the conversation. Use available organizational Teams access, such as WorkIQ, and look for the specific release date, versions, or CVE IDs. Do not substitute findings from a prior release. If no chat was supplied, ask for the approved source or confirmed facts.
- Capture built-in release lines, customer actions, and the as-of status for each operating system. Treat expected dates and ordering as plans, not proof. If access is blocked, status is unclear, or sources disagree, ask the user to confirm.
- An approved internal release monitor such as Scout can corroborate versions and CVE inventory. It does not confirm Azure rollout.

## Public release facts

1. Find the security announcement in the [Node.js vulnerability blog](https://nodejs.org/en/blog/vulnerability). Confirm the release date, affected release lines, each CVE's severity as published there, and the highest severity per line.
2. Open each version's release post (`https://nodejs.org/en/blog/release/v<version>/`) to confirm patched versions and dependency or CA-certificate updates.
3. Intersect with confirmed built-in lines. Check end-of-life status against the official [Node.js release schedule](https://nodejs.org/en/about/previous-releases). Distinguish built-in runtimes from custom containers and bring-your-own Node.js binaries.
4. Verify current Microsoft Learn guidance for Platform Release Channels, `az webapp exec`, `az webapp update`, and [Node.js version configuration on Windows](https://learn.microsoft.com/azure/app-service/configure-language-nodejs?pivots=platform-windows). Do not reuse historical statuses or CLI minimum versions as current facts.
5. Check prior posts and confirm any `post_url` target resolves. Keep internal links, quotes, and incident details out of the public draft.

Stop when upstream release details, CVE scope, applicability, and every stated rollout claim are supported. Leave optional unverified claims out. If missing information changes who is affected, what customers should do, or where the fix is available, ask before staging.
