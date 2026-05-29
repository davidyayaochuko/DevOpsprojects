# BookNook: Project Brief & Architecture

**PRACTICE PROJECT**

## Meet BookNook

You are a junior cloud engineer at a small online book club. The community organizer has been tracking members' reading lists in a shared spreadsheet, and it's getting messy — entries get overwritten, no one knows what anyone else is reading, and there's no way to add book cover images.

She has asked you to build **BookNook**: a small REST API where members can add books to their reading list, mark them as "reading" or "finished", rate them, and upload a cover image. It needs to run on Azure, follow good security practices, and deploy automatically when you push code.

This is a **real working project** you can demo and add to your portfolio. By the end you'll have a clean, deployed API that exercises every major Azure service you learned in the course — without overwhelming you.



## What You Will Build

### Node.js + Express REST API
A backend with endpoints to add, list, update, and rate books. Includes file upload for cover images. Deployed on **Azure App Service**.

### Azure SQL Database
Stores books and their reading status, ratings, and notes. Uses the **serverless compute tier** so it auto-pauses when idle (and stays cheap). Its connection string lives in **Key Vault** and is fetched at runtime via **managed identity** — so no secrets ever sit in your code or config files.

### Azure Blob Storage
Stores book cover images. **Public read access** so covers can be displayed directly via URL — no SAS tokens needed.

### Azure Key Vault
Stores the SQL connection string. App Service retrieves it at runtime via managed identity — **zero secrets in code or config files**.

### Basic Security Posture
App Service with **HTTPS only**, SQL firewall configured to allow only Azure services and your IP. No VNet integration or private endpoints.

### Monitoring & Alerts
**Log Analytics workspace** collecting all App Service diagnostic logs. One **Azure Monitor alert** for HTTP 5xx errors. A **$10 budget** with email alerts at 50% and 80%.

### GitHub Actions CI/CD Pipeline
Push to `main` triggers: install dependencies, run tests, deploy to App Service. Single-job workflow — easy to read, easy to debug.

---

## Architecture Diagram

```
                    Users
                      |
                  HTTPS :443
                      |
              [App Service] <-- GitHub Actions CI/CD
              (Node.js API)
                      |
              [Managed Identity]
              /       |        \
        [Key Vault] [SQL DB] [Blob Storage]
            |          |           |
        (connection  (books     (cover
          string)    table)     images,
                                public)
                      |
              [Log Analytics] <-- diagnostic logs
              [Azure Monitor] <-- 5xx alerts
              [Budget]        <-- cost alerts
```

**Why this architecture?**

- **App Service** for compute — managed PaaS, no servers to patch, scales when you need it
- **Managed identity** as the app's identity for Azure access — it reads the SQL connection string from Key Vault and writes blobs to Storage, so no keys or passwords live in your code or config (the one secret, the SQL connection string, stays in Key Vault)
- **Serverless SQL** auto-pauses after 60 minutes of inactivity, so an idle reading list costs near zero
- **Public-read Blob container** for covers — book covers aren't sensitive, and direct URLs are simpler than generating SAS tokens for every image load
- **Single resource group** with consistent tagging so you can see (and delete) everything in one place

---

## API Endpoints You Will Build

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/api/health`           | Health check (DB connectivity) |
| GET    | `/api/books`            | List all books (optional `?status=Reading` filter) |
| POST   | `/api/books`            | Add a new book |
| GET    | `/api/books/:id`        | Get a single book by ID |
| PUT    | `/api/books/:id`        | Update a book (status, rating, notes) |
| DELETE | `/api/books/:id`        | Remove a book |
| POST   | `/api/books/:id/cover`  | Upload a cover image (returns public URL) |

Seven endpoints. No joins, no second table, no SAS tokens. The point is to do each Azure service cleanly — not to juggle many at once.

---

## Data Model

One table. Approachable and easy to reason about.

```sql
CREATE TABLE Books (
    Id INT PRIMARY KEY IDENTITY(1,1),
    Title NVARCHAR(200) NOT NULL,
    Author NVARCHAR(100) NOT NULL,
    Genre NVARCHAR(50) DEFAULT 'Fiction',
    Status NVARCHAR(20) DEFAULT 'To Read',
    Rating INT NULL,
    Notes NVARCHAR(MAX) DEFAULT '',
    CoverUrl NVARCHAR(500) DEFAULT '',
    AddedAt DATETIME2 DEFAULT GETUTCDATE()
);
```

- `Status` is one of `'To Read'`, `'Reading'`, or `'Finished'`
- `Rating` is 1–5, nullable until you finish the book
- `CoverUrl` is populated automatically when you upload an image to the `/cover` endpoint

---

## Skills Applied Per Module

| Module | Applied In This Project |
|--------|-------------------------|
| 1. Cloud Concepts       | PaaS over IaaS, region selection |
| 2. Architecture         | Resource group, tags, naming conventions |
| 3. Compute              | App Service plan (B1 tier) |
| 4. Networking           | App Service HTTPS only, SQL firewall rules |
| 5. Storage              | Blob Storage with public-read container |
| 6. Identity             | Managed identity, RBAC for Key Vault and Storage |
| 7. Databases            | Azure SQL serverless, single-table schema |
| 8. App Services         | Deploy via `az webapp up`, app settings configuration |
| 9. Monitoring           | Log Analytics, Azure Monitor alert, KQL query |
| 10. Security            | Key Vault for secrets, zero passwords in code |
| 11. DevOps              | Single-job GitHub Actions workflow |
| 12. Cost                | Serverless SQL auto-pause, budget with alerts |

Every module is touched — just one piece at a time, no compound difficulty.




|                       | BookNook                   | 
|-----------------------|----------------------------|
| Endpoints             | 7                          | 
| Database tables       | 1                          |
| Blob access pattern   | Public read URLs           |
| Network security      | App Service HTTPS only     |
| GitHub Actions        | Single job                 |
| Build time            | 2–3 hours                  |
| Azure cost            | ~$1–3                      |



---

## Prerequisites

- **Node.js 18+** installed locally (for developing the API)
- **Azure CLI** installed and logged in
- **GitHub account** with a new repository for the project
- **Azure subscription** with credits remaining (free tier works)
- **VS Code** (recommended) with the Azure and REST Client extensions

---

## Estimated Time & Cost

| 2–3 hours        | ~$1–3                          |
|------------------|--------------------------------|
| Total build time | Azure cost (free tier eligible) |

> **Clean up when finished:** Delete the entire resource group when you are done to avoid ongoing charges: `az group delete --name rg-booknook --yes --no-wait`. The serverless SQL tier auto-pauses, but the App Service B1 plan still incurs charges (~$13/month) if you leave it running.

---

## What's Next

Once you've read this brief, open the **Build & Deploy Guide** for step-by-step instructions. Each phase includes the exact commands and code you need — by the end you'll have a real, deployed cloud application that you can demo, screenshot for your portfolio, and use as a confidence-builder.

Good luck — and remember to clean up your resources when you're done!
