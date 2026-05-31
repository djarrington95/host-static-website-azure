# Lab 01: Hosting Your First Static Website in Azure

> Deploying a public-facing static website using Azure Blob Storage — an introduction to serverless / PaaS hosting where you focus on content and Azure handles the infrastructure.

**Platform:** Microsoft Azure &nbsp;|&nbsp; **Difficulty:** Beginner &nbsp;|&nbsp; **Time:** ~30 min

---

## Objective

Deploy a public-facing website **without building or managing a server**. Instead of provisioning a VM and a web stack to serve a few static files, this lab uses **Azure Blob Storage's static website hosting** feature.

This introduces the core idea of **PaaS (Platform as a Service)** and serverless hosting: you provide the content, and the cloud platform handles the servers, scaling, and availability behind the scenes.

---

## Architecture

```
        User (Internet)
              |
              |  HTTPS request
              v
        Public Endpoint URL
   (https://<account>.web.core.windows.net/)
              |
              v
   +-----------------------------+
   |   Azure Storage Account     |
   |                             |
   |   [ $web container ]        |
   |        |                    |
   |        +--> index.html      |
   |        +--> 404.html        |
   +-----------------------------+
```

---

## Resources Deployed

| Resource | Name | Details |
|---|---|---|
| Resource Group | `rg-lab01` | Container for all lab resources |
| Storage Account | `stlab01<name>` | Standard performance, LRS redundancy |
| Container | `$web` | Auto-created when static hosting is enabled |
| Index Document | `index.html` | Default page served at the root URL |
| Error Document | `404.html` | Served for not-found paths (optional) |

> **Note:** Storage account names must be **globally unique** across all of Azure, all **lowercase**, and contain **only letters and numbers**.

---

## Build Steps

### Phase 1 — Create the Resource Group
Created `rg-lab01` in the **East US** region to hold all resources for the lab. Grouping resources this way makes cleanup a single action later.

### Phase 2 — Create the Storage Account
Created a storage account (`stlab01<name>`) with:
- **Performance:** Standard
- **Redundancy:** Locally-redundant storage (LRS) — the most cost-effective option for a lab

### Phase 3 — Enable Static Website Hosting
Under **Data management → Static website**, switched hosting from *Disabled* to **Enabled** and configured:
- **Index document:** `index.html`
- **Error document:** `404.html`

Saving this generated the **Primary endpoint URL** — the public address of the site:
```
https://stlab01<name>.z13.web.core.windows.net/
```

### Phase 4 — Create the Website File
Authored a simple `index.html` page locally:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Cloud Site</title>
    <style>
        body { font-family: sans-serif; text-align: center; margin-top: 50px; background-color: #f0f0f0; }
        h1 { color: #0078d4; }
    </style>
</head>
<body>
    <h1>Hello from the Cloud!</h1>
    <p>This site is hosted on Azure Blob Storage.</p>
    <p>Deployed by: [Your Name]</p>
</body>
</html>
```

### Phase 5 — Upload Content
Opened the auto-created **`$web`** container and uploaded `index.html` into it. Enabling static hosting in Phase 3 is what creates this special container — it's the only place the static site serves content from.

### Phase 6 — Validation
Navigated to the Primary endpoint URL in a browser and confirmed the **"Hello from the Cloud!"** page rendered successfully — a live, publicly accessible serverless website.

---

## Troubleshooting & Lessons Learned

Common issues and how to resolve them:

### 1. `404 - The requested content does not exist`
**Cause:** The file name didn't exactly match the configured index document, or it was uploaded to the wrong container.
**Fix:** Azure is **case-sensitive** — the file must be named exactly `index.html` (not `Index.html` or `index.txt`), and it must live in the **`$web`** container, not a different one.

### 2. `Storage account name is already taken`
**Cause:** Storage account names are unique across **all of Azure**, not just your subscription.
**Fix:** Append random numbers to make it unique (e.g., `stlab01name99`).

---

## Key Concepts Demonstrated

- **PaaS vs IaaS** — letting the platform manage infrastructure instead of running your own server.
- **Serverless static hosting** with Azure Blob Storage.
- **The `$web` container** and how static website hosting is enabled and served.
- **Resource Groups** for organizing and cleanly tearing down resources.
- **Global naming constraints** and redundancy/performance tiers in Azure Storage.

---

## Clean Up

To avoid ongoing charges, all resources were removed by deleting the resource group:

```bash
az group delete --name rg-lab01 --yes --no-wait
```

(Or via the portal: open the `rg-lab01` resource group, click **Delete resource group**, and type the name to confirm.)

---

*Lab completed as part of a hands-on Azure cloud learning track.*
