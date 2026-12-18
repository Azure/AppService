# PHP release research

## Platform triage

- Start with the Teams security triage chat designated by the user or already supplied in the conversation. Use available organizational Teams access, such as WorkIQ, and look for the specific release date, versions, or advisory IDs. Do not substitute findings from a prior release. If no chat was supplied, ask for the approved source or confirmed facts.
- Capture supported built-in lines, configurations that affect applicability, confirmed unaffected components, customer-owner actions, and the as-of status for each relevant channel. Treat provisional discussions, release ordering, and expected dates as plans, not proof of rollout. If access is blocked, the status is unclear, or sources disagree, ask the user to confirm; do not guess.
- An approved internal release monitor such as Scout can corroborate versions and CVE inventory. It is not a substitute for verified Azure rollout status. Request a confirmed summary of rollout portal information rather than assuming it is accessible by API.

## Public release facts

1. Find the announcement and any advance notice in the year-specific php.net news archive (for example, the [2025 archive](https://www.php.net/archive/2025.php)). Match the exact release date and versions to the [PHP 8 change log](https://www.php.net/ChangeLog-8.php) or the official change log for the relevant major line, and open the individual php.net release notes.
2. Cross-check applicable release entries against [PHP security advisories](https://github.com/php/php-src/security/advisories). The GitHub repository security-advisories listing can help locate entries; publication recency alone is not evidence that an advisory belongs to a release. Verify affected and fixed versions, CVE-to-GHSA mapping, severity, and CVSS v4 score where published. Label a missing v4 score as not published, never substitute another scoring scale. Use short impact summaries, not exploit instructions or reproduction details.
3. Intersect the verified releases with confirmed built-in App Service lines. Distinguish built-in images from customer-managed containers and runtimes. Where relevant, verify the current image stack before saying an Apache-module advisory does not apply to a built-in Nginx image; do not extend that assurance to custom images or other CVEs.
4. Verify current Microsoft Learn guidance for Platform Release Channels, PHP versions, and CLI/portal steps before including them. Do not reuse historical rollout statuses, supported lines, CLI minimum versions, or command availability as current facts.
5. Check prior posts and confirm any `post_url` target resolves in the publication tree. Keep internal source links, quotes, and incident details out of the public draft.

Stop when upstream release details, the published CVE scope, applicability, and any stated rollout claims are supported. Leave optional unverified claims out. If missing information changes who is affected, what customers should do, or where the fix is available, ask before staging.
