---
title: "React2Shell Security Update for Azure Static Web Apps"
author_name: "Jeff Martinez"
category: security
toc: true
toc_sticky: true
---

CVE-2025-55182 (React2Shell), a critical remote code execution vulnerability affecting React Server Components and frameworks that use them, including Next.js, was disclosed in December 2025. If your Azure Static Web Apps application still runs an affected version, update it as soon as possible. Azure Static Web Apps is taking additional steps to help protect customers, but these do not replace application updates.

## What the React2Shell security update addresses

[CVE-2025-55182](https://www.microsoft.com/en-us/security/blog/2025/12/15/defending-against-the-cve-2025-55182-react2shell-vulnerability-in-react-server-components/) is a critical remote code execution (RCE) vulnerability with a CVSS score of **10.0**.

An unauthenticated attacker could exploit the vulnerability by sending a specially crafted HTTP request to an affected application. Successful exploitation could allow the attacker to execute code in the application's server-side environment and potentially access sensitive application data.

Applications potentially affected include:

- Next.js 15.x, 16.x, and 14.3.0-canary.77 or later canary releases using the App Router.
- Other applications using affected versions of `react-server-dom-webpack`, `react-server-dom-parcel`, or `react-server-dom-turbopack`.

**Applications that use React exclusively for client-side rendering are not affected** by this vulnerability. Next.js 13.x and 14.x stable, Pages Router applications, and Next.js sites deployed to Azure Static Web Apps as a static export (`output: 'export'`) are also not affected by this RCE. However, Next.js 13.3 and later are affected by the follow-up denial-of-service vulnerabilities and should be updated.

## Patched versions and official update information

The first stable releases that fixed React2Shell were:

- **React Server Components packages:** 19.0.1, 19.1.2, and 19.2.1.
- **Next.js:** 15.0.5, 15.1.9, 15.2.6, 15.3.6, 15.4.8, 15.5.7, and 16.0.7.

Follow-up vulnerabilities in React Server Components (CVE-2025-55183, CVE-2025-55184, CVE-2025-67779, and CVE-2026-23864) were fixed in later releases. **Upgrade to the latest patched version in your release line**, not only these minimum versions. See the [React security advisory](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components) and the [Next.js security update](https://nextjs.org/blog/security-update-2025-12-11) for current versions.

## What you should do

Azure Static Web Apps does not manage your application's npm dependencies. Updating them is required to fully remediate this vulnerability.

1. **Review your application's dependencies.** Determine whether your application uses affected versions of React Server Components packages or Next.js. Follow the manual identification guidance for [CVE-2025-55182](https://www.microsoft.com/en-us/security/blog/2025/12/15/defending-against-the-cve-2025-55182-react2shell-vulnerability-in-react-server-components/#mitigation-and-protection-guidance) to check for affected packages and versions.
2. **Upgrade vulnerable dependencies.** Update to the latest supported security-patched versions following the official React and Next.js guidance.
3. **Redeploy your application.** Rebuild, test, and redeploy your Azure Static Web App with the updated dependencies.
4. **Rotate application secrets.** If your application was online and running an affected version at any time after December 4, 2025, rotate its secrets **after** you redeploy the patched version. This includes application settings, connection strings for linked backends and databases, and API keys, starting with the most critical.
