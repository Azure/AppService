---
title: "End-to-end TLS encryption on Basic and Standard App Service plans"
author_name: "Byron Tardif"
toc: true
toc_sticky: true
---

# End-to-end TLS encryption on Basic and Standard App Service plans

*Protect application traffic between Azure App Service front ends and workers on Basic and Standard plans.*

Azure App Service supports end-to-end (E2E) TLS encryption on **Basic and Standard** App Service plans, as well as Premium and Isolated plans. Previously, Standard support was documented for existing deployments only. Customers on Basic and new Standard deployments can now enable the feature without moving to a higher tier solely to use E2E TLS.

## Extend encryption beyond the front end

When an app receives HTTPS requests, TLS protects traffic between clients and App Service front ends. Without E2E TLS, traffic from the front ends to the workers running the app travels unencrypted within the Azure infrastructure.

E2E TLS encrypts that front-end-to-worker traffic. The feature helps protect data across both parts of the request path: from clients to App Service front ends, and from front ends to the worker processes hosting the app.

## How E2E TLS relates to post-quantum key exchange

App Service recently began rolling out [hybrid post-quantum TLS key exchange](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html) for inbound connections. That support applies to the client-to-front-end connection. With E2E TLS enabled, the front-end-to-worker connection negotiates TLS independently, and post-quantum key exchange doesn't extend to it.

## Enable E2E TLS

You can enable E2E TLS through the Azure portal, Azure CLI, or ARM templates. For setup details, see [End-to-end TLS encryption in Azure App Service](https://learn.microsoft.com/azure/app-service/overview-tls#end-to-end-tls-encryption).

E2E TLS protects the connection from the App Service front end to the worker. Continue to configure HTTPS for incoming client connections; E2E TLS complements rather than replaces inbound TLS.

Because the worker handles TLS for the front-end-to-worker connection, E2E TLS adds encryption and decryption work on the worker and can increase CPU usage. The impact depends on the workload and connection reuse; short-lived front-end-to-worker connections can also incur more TLS handshake work. Monitor worker CPU and response times after enabling E2E TLS, especially on smaller plans.
