# Java release research

## Platform triage

- Start with the Teams security triage chat designated by the user or already supplied in the conversation. Use available organizational Teams access, such as WorkIQ, and look for the specific release date, versions, or CVE IDs. Do not substitute findings from a prior release. If no chat was supplied, ask for the approved source or confirmed facts.
- Capture the shipped JDK distribution and versions, affected application servers, customer actions, and the as-of status and restart behavior for each operating system. Treat expected dates and ordering as plans, not proof. If access is blocked, status is unclear, or sources disagree, ask the user to confirm.
- An approved internal release monitor such as Scout can corroborate versions and CVE inventory. It does not confirm Azure rollout.

## Public release facts

1. For the JDK, use [OpenJDK vulnerability advisories](https://openjdk.org/groups/vulnerability/advisories/) and the relevant Oracle Critical Patch Update or Security Alert for severity and affected versions. Confirm the fixed versions App Service ships in the [Microsoft Build of OpenJDK release notes](https://learn.microsoft.com/java/openjdk/release-notes). Do not assume another distribution's version numbers match.
2. For Tomcat or JBoss EAP, use the official Apache Tomcat security pages or Red Hat security advisories. Confirm affected and fixed versions.
3. Verify which major lines are unaffected using primary sources. Prefer vendor or project advisories over third-party analyses; cite a third party only when it adds needed public context and the user approves.
4. Intersect with confirmed built-in lines. Distinguish built-in stacks from custom containers and apps that bundle their own runtime or server.
5. Verify current Microsoft Learn guidance for [Java on App Service](https://learn.microsoft.com/azure/app-service/configure-language-java-deploy-run), including automatic version updates and restart behavior, Platform Release Channels, and `az webapp exec`. Do not reuse historical statuses or CLI minimum versions as current facts.
6. Check prior posts and confirm any `post_url` target resolves. Keep internal links, quotes, and incident details out of the public draft.

Stop when upstream release details, CVE scope, applicability, and every stated rollout and restart claim are supported. Leave optional unverified claims out. If missing information changes who is affected, what customers should do, or where the fix is available, ask before staging.
