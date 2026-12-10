---
title: "React2Shell Security Update for Azure Static Web Apps"
author_name: "Jeff Martinez"
category: security
toc: true
toc_sticky: true
---

> **Update (10 December 2026):** A critical remote code execution vulnerability, CVE-2025-55182 (React2Shell), affects certain versions of React Server Components and frameworks that use them, including Next.js. Customers running affected applications on Azure Static Web Apps should upgrade to patched versions as soon as possible.
>
> Azure Static Web Apps is implementing additional protections to help mitigate known exploitation patterns. Customers should still update vulnerable application dependencies.

## What the React2Shell security update addresses

[CVE-2025-55182](https://www.microsoft.com/en-us/security/blog/2025/12/15/defending-against-the-cve-2025-55182-react2shell-vulnerability-in-react-server-components/) is a critical remote code execution (RCE) vulnerability with a CVSS score of **10.0**.

An unauthenticated attacker could exploit the vulnerability by sending a specially crafted HTTP request to an affected application. Successful exploitation could allow the attacker to execute code in the application's server-side environment and potentially access sensitive application data.

Applications potentially affected include:

- Next.js applications using the App Router on an affected Next.js version.
- Other applications using affected React Server Components packages.
- Azure Static Web Apps applications using affected frameworks on managed backends.

**Applications that use React exclusively for client-side rendering are not affected** by this vulnerability.

## Patched versions and official update information

The original stable releases that fixed React2Shell include:

- **React Server Components packages:** 19.0.1, 19.1.2, and 19.2.1.
- **Next.js:** 15.0.5, 15.1.9, 15.2.6, 15.3.6, 15.4.8, 15.5.7, and 16.0.7.

For the latest patched versions and upgrade guidance, see the [React security advisory](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components) and [Next.js security advisories](https://github.com/vercel/next.js/security).

## What you should do

Azure Static Web Apps is implementing platform-level request filtering to help block known React2Shell exploitation patterns. These protections provide an additional layer of defense but do not replace application updates.

1. **Review your application's dependencies.** Determine whether your application uses affected versions of React Server Components packages or Next.js.
2. **Upgrade vulnerable dependencies.** Update to the latest supported security-patched versions following the official React and Next.js guidance.
3. **Redeploy your application.** Rebuild, test, and redeploy your Azure Static Web App with the updated dependencies.
4. **Review application secrets.** If your application may have been compromised, rotate potentially exposed credentials, API keys, and other secrets.