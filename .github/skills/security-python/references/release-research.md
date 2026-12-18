# Python release research

## Platform triage

- Start with the Teams security triage chat designated by the user or already supplied in the conversation. Use available organizational Teams access, such as WorkIQ, and look for the specific release date, versions, or CVE IDs. Do not substitute findings from a prior release. If no chat was supplied, ask for the approved source or confirmed facts.
- Capture built-in release lines, customer actions, and the as-of status for each channel. Treat expected dates and ordering as plans, not proof. If access is blocked, status is unclear, or sources disagree, ask the user to confirm.
- An approved internal release monitor such as Scout can corroborate versions and CVE inventory. It does not confirm Azure rollout.

## Public release facts

1. Find the release announcement on the [Python Insider blog](https://blog.python.org/) and each version's page (`https://www.python.org/downloads/release/python-<version-without-dots>/`). Confirm release date, release type (for example, expedited or security-only), and patched versions.
2. Verify each CVE you will name and its published severity using the official release notes, the [Python security page](https://www.python.org/dev/security/), and linked CVE records. Do not invent a severity that Python did not publish.
3. Record changes to bundled pip or certifi. The platform runtime update does not change packages in an app's existing virtual environment; capture the official guidance for updating them.
4. Intersect with confirmed built-in lines and check end-of-life status in the [Python version status](https://devguide.python.org/versions/) table. Distinguish built-in images from custom containers and bring-your-own runtimes.
5. Verify current Microsoft Learn guidance for Platform Release Channels, `az webapp exec`, and `az webapp update`. Confirm that built-in Python is offered only on App Service for Linux before stating it. Do not reuse historical statuses or CLI minimum versions as current facts.
6. Check prior posts and confirm any `post_url` target resolves. Keep internal links, quotes, and incident details out of the public draft.

Stop when upstream release details, CVE scope, applicability, and every stated rollout claim are supported. Leave optional unverified claims out. If missing information changes who is affected, what customers should do, or where the fix is available, ask before staging.
