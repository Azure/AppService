---
title: "Find vulnerable Python packages in your app with Secure Build"
author_name: "Tulika Chaudharie"
toc: true
---

A typical Python app depends on dozens of open-source packages. Each one is a small bet that nobody has found a serious bug in it yet. When someone does, a CVE gets published, and the question becomes: *is the version I deployed affected?*

Answering that usually means running a scanner in your pipeline or remembering to run `pip-audit` before you ship. Both are good habits. But when a new advisory lands and you want to know whether your running app is exposed, you shouldn't have to go digging.

**Secure Build** is now in preview for Python apps on Azure App Service for Linux. It scans the packages in your latest deployment, checks them against the [GitHub Advisory Database](https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/github-advisory-database), and tells you which ones have open critical CVEs and which version fixes them. You can see the report in Kudu, get it from the Azure CLI, or call an API.

## Open Secure Build

In Kudu, go to **Monitoring > Secure Build**. You can also go straight there:

```
https://<app-name>.scm.azurewebsites.net/securebuild
```

![Secure Build in Kudu showing the vulnerability overview and security advisories for a Python app]({{ site.baseurl }}/media/2026/12/secure-build-kudu.png)

## Critical CVEs only

Secure Build reports **critical** vulnerabilities only. That's a deliberate choice. A full dependency audit can return hundreds of low and moderate findings, and the issues that really matter get lost in the noise. By sticking to critical CVEs, everything on the list is worth your attention, and an empty list means no package in your deployment has a known critical issue.

It does not mean your dependencies are free of every known issue. For a complete picture across all severity levels, keep a full scanner in your CI pipeline.

## Read the report

The page has two parts.

**Overview** tells you which deployment was scanned and when, then gives you four numbers:

- **Vulnerabilities**: the total number of critical advisories found
- **Affected components**: how many packages have at least one
- **Packages scanned**: how many packages were checked
- **Python runtime**: the runtime version your app is running on

**Security Advisories** lists every affected package with the version you deployed, the first patched version, and the number of GitHub advisories against it. The packages with the most advisories sit at the top, so you know where to start. Expand a row to drill into its advisories.

In the sample app above, Secure Build scanned 125 packages and flagged 7 of them. One was `pillow` 2.4.0, with 13 advisories and a fix in 13.0.0. Another was `h2o`, which shows **No fix listed**. That means no patched version exists yet, so upgrading won't help. You'll need to decide whether to mitigate, replace the package, or accept the risk for now.

Select **Rescan** to refresh the results.

## Download the report as JSON

Select **Download** to save the report as a JSON file. It's useful when you want to:

- Share the findings with your security team
- Attach them to a work item or a pull request
- Feed them into your own tooling, such as a dashboard or a script that opens tickets for each finding

## Get the report from the Azure CLI

You don't have to open Kudu to see the report. Use `az webapp secure-build show`:

```bash
az webapp secure-build show \
  --resource-group <resource-group> \
  --name <app-name>
```

By default you get the full report as JSON. Add `--output table` for a quick, readable summary of up to 20 findings.

The command uses a cached report when one is available. Add `--rescan` to run a fresh analysis instead. A rescan can take several minutes.

You can also see the results right after you deploy. Add `--show-secure-build` to `az webapp deploy`, and the CLI prints a Secure Build summary and a link to the full report once the deployment finishes:

```bash
az webapp deploy \
  --resource-group <resource-group> \
  --name <app-name> \
  --src-path app.zip \
  --show-secure-build
```

Expect the analysis to add a few minutes to the deployment.

Make sure you're using the latest version of the Azure CLI.

## Get the report from the API

If you'd rather call it from your own scripts or tools, the report is also available from the Kudu API:

```
GET https://<app-name>.scm.azurewebsites.net/api/securebuild
```

For example, with an access token from the Azure CLI:

```bash
TOKEN=$(az account get-access-token --query accessToken --output tsv)

curl -H "Authorization: Bearer $TOKEN" \
  https://<app-name>.scm.azurewebsites.net/api/securebuild
```

## Keep checking

A clean report today doesn't mean your app is safe tomorrow. New CVEs are published all the time, often against package versions that have been out for years. Your code doesn't have to change for your app to become vulnerable.

So don't treat Secure Build as a one-time check. Run `az webapp secure-build show --rescan` or call the API on a schedule, such as a nightly pipeline job, and alert your team when a new critical finding shows up.

## Fix what it finds

For most packages the fix is simple. Raise the version in your `requirements.txt` to at least the first patched version:

```text
pillow>=13.0.0
```

Then redeploy and check Secure Build again to confirm the advisories are gone.

Watch out for big version jumps. Going from `pillow` 2.4.0 to 13.0.0 crosses several major releases, and some APIs will have changed along the way. Test the upgrade before it goes to production.

## Try it out

Secure Build is available in preview for Python apps on Azure App Service for Linux. Open Kudu on one of your apps and see what's in your dependencies. You might be surprised.

It doesn't replace dependency scanning in your CI pipeline. Think of it as a quick, always-there check for critical issues in what you actually deployed.

Python is just the start. We'll be adding support for more languages in the coming months.
