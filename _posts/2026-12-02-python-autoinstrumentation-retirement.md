---
title: "Retirement of Application Insights autoinstrumentation for Python apps on Azure App Service for Linux"
author_name: "Tulika Chaudharie"
toc: true
toc_sticky: true
---

## What's changing

In **February 2027**, Azure App Service will retire **Application Insights autoinstrumentation** for **Python apps on Linux**. After that date, App Service will no longer attach the Application Insights agent to Python apps.

> **Your app keeps running with no disruption.**
> This change doesn't cause downtime and doesn't affect how your site runs, scales or serves traffic. The only difference is that requests, dependencies, logs and metrics collected by the platform-managed agent stop flowing to Application Insights. To keep that telemetry, move to code-based instrumentation as described below.

No other language or hosting option changes. Autoinstrumentation for .NET, Java and Node.js on App Service continues as it does today.

## Why we're making this change

Python autoinstrumentation runs inside your app's process and loads its own copies of OpenTelemetry and instrumentation packages. When those versions differ from the ones in your `requirements.txt`, the result can be dependency conflicts and, in some cases, startup failures that are hard to diagnose.

When you instrument your app in code, you choose and pin every package version yourself. You also get capabilities that autoinstrumentation doesn't offer on App Service, such as Live Metrics and custom telemetry.

## Am I affected?

You're affected if your app runs **Python on App Service for Linux** (code-based deployment) and has Application Insights turned on from the **Application Insights** blade in the portal. Those apps have the app setting `ApplicationInsightsAgent_EXTENSION_VERSION` set to `~3`. To check an app with the Azure CLI:

```bash
az webapp config appsettings list \
  --resource-group <resource-group> --name <app-name> \
  --query "[?name=='ApplicationInsightsAgent_EXTENSION_VERSION']"
```

Even if you're affected, your app keeps working. Only your Application Insights telemetry is at risk.

If your app already sets up the Azure Monitor OpenTelemetry Distro (`azure-monitor-opentelemetry`) or the Microsoft OpenTelemetry Distro in code, the platform agent is already skipped, so you don't need to change anything.

## What you can do

### Option 1 (recommended): Instrument your app with the Microsoft OpenTelemetry Distro

The Microsoft OpenTelemetry Distro is now the recommended way to send telemetry from Python apps to Application Insights. It takes only a few minutes to set up:

1. Add the package to your `requirements.txt`:

   ```text
   microsoft-opentelemetry
   ```

2. Initialize the Distro at the top of your app's entry point, before you import your web framework. For example, put it in `app.py` for Flask or FastAPI, or in `wsgi.py`/`asgi.py` for Django:

   ```python
   from microsoft.opentelemetry import use_microsoft_opentelemetry

   use_microsoft_opentelemetry(enable_azure_monitor=True)
   ```

3. Keep the `APPLICATIONINSIGHTS_CONNECTION_STRING` app setting. The Distro reads your connection string from it, and the same Application Insights resource keeps receiving your data.

4. Redeploy. Then confirm in Application Insights that requests, dependencies and logs are arriving.

5. Remove the `ApplicationInsightsAgent_EXTENSION_VERSION` app setting so you don't depend on the retiring agent.

Notes:

- The Distro requires **Python 3.10 or later**. If your app runs on Python 3.9, upgrade the runtime first.
- Any `OTEL_*` app settings you already use, such as `OTEL_SERVICE_NAME` or `OTEL_TRACES_SAMPLER_ARG`, are standard OpenTelemetry settings and keep working.

### Option 2: Send telemetry through an OpenTelemetry Collector sidecar

If you want to send telemetry to more than one backend, or route it through a collector, instrument your app with OpenTelemetry. Then add an OpenTelemetry Collector as a sidecar container on your Linux app and export from it to Azure Monitor or any OTLP-compatible destination.

## Learn more

- [Enable OpenTelemetry in Application Insights (Python)](https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-enable?tabs=python)
- [microsoft-opentelemetry on PyPI](https://pypi.org/project/microsoft-opentelemetry/) and [samples on GitHub](https://github.com/microsoft/opentelemetry-distro-python)
- [Tutorial: Configure a sidecar container for a Linux app in Azure App Service](https://learn.microsoft.com/azure/app-service/tutorial-sidecar)

