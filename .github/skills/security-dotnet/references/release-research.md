# .NET release research

## Platform triage

- Start with the Teams security triage chat designated by the user or already supplied in the conversation. Use available organizational Teams access, such as WorkIQ, and look for the specific release date, versions, or CVE IDs. Do not substitute findings from a prior release. If no chat was supplied, ask for the approved source or confirmed facts.
- Capture built-in release lines, configurations that affect applicability, customer actions, and the as-of status for each operating system: Linux channel status, and Windows SDP progress and restart behavior. Treat expected dates and ordering as plans, not proof. If access is blocked, status is unclear, or sources disagree, ask the user to confirm.
- An approved internal release monitor such as Scout can corroborate versions and CVE inventory. It does not confirm Azure rollout. Request a confirmed summary of rollout portal information rather than assuming it is accessible by API.

## Public release facts

1. Find the release in the [.NET release notes](https://github.com/dotnet/core/tree/main/release-notes) and open each version's notes (`release-notes/<major>/<version>/<version>.md`). Confirm release date, patched runtime and ASP.NET Core versions, and the CVE list.
2. For each CVE you will name, verify the [MSRC Security Update Guide](https://msrc.microsoft.com/update-guide) entry: title, impact, severity, affected products, and whether .NET Framework is affected. Use the customer-impact description, not exploit details.
3. Record default-off or opt-in features that limit exposure, such as request or response decompression. Note app-managed NuGet packages that need separate updates.
4. Intersect the releases with confirmed built-in lines. Distinguish framework-dependent built-in runtimes from self-contained deployments, custom containers, and bring-your-own runtimes.
5. Verify current Microsoft Learn guidance for Platform Release Channels, `az webapp exec`, `az webapp update`, and Windows runtime patching before including them. Do not reuse historical rollout statuses or CLI minimum versions as current facts.
6. Check prior posts and confirm any `post_url` target resolves in the publication tree. Keep internal links, quotes, and incident details out of the public draft.

Stop when upstream release details, CVE scope, applicability, and every stated rollout claim are supported. Leave optional unverified claims out. If missing information changes who is affected, what customers should do, or where the fix is available, ask before staging.
