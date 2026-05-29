# BookNook: Build & Deploy Guide

**PRACTICE PROJECT**

Follow each phase in order. Every step includes the exact commands and code you need. By the end, you will have a fully working BookNook API running on Azure, a confidence-builder.

---

## Phase 1: Build the Application Locally

### 1.1 Initialise the project

```bash
mkdir booknook && cd booknook
git init
npm init -y
npm install express mssql @azure/identity @azure/keyvault-secrets \
  @azure/storage-blob multer dotenv
npm install --save-dev nodemon
```

### 1.2 Create the main server — `server.js`

```javascript
const express = require('express');
const sql = require('mssql');
const { DefaultAzureCredential } = require('@azure/identity');
const { SecretClient } = require('@azure/keyvault-secrets');
const { BlobServiceClient } = require('@azure/storage-blob');
const multer = require('multer');
require('dotenv').config();

const app = express();
app.use(express.json());
const upload = multer({ storage: multer.memoryStorage() });

let pool;            // SQL connection pool
let coverContainer;  // Blob container client

async function initServices() {
  const credential = new DefaultAzureCredential();

  // Get SQL connection string from Key Vault
  const kvUrl = process.env.KEY_VAULT_URL;
  const kvClient = new SecretClient(kvUrl, credential);
  const connSecret = await kvClient.getSecret('sql-connection-string');

  // Connect to Azure SQL
  pool = await sql.connect(connSecret.value);
  console.log('Connected to Azure SQL');

  // Connect to Blob Storage (public-read container)
  const storageUrl = process.env.STORAGE_URL;
  const blobService = new BlobServiceClient(storageUrl, credential);
  coverContainer = blobService.getContainerClient('covers');
  await coverContainer.createIfNotExists({ access: 'blob' });
  console.log('Connected to Blob Storage');
}

// ---------- HEALTH CHECK ----------
app.get('/api/health', async (req, res) => {
  try {
    await pool.request().query('SELECT 1');
    res.json({ status: 'healthy', db: 'connected', storage: 'connected' });
  } catch (err) {
    res.status(503).json({ status: 'unhealthy', error: err.message });
  }
});

// ---------- LIST BOOKS ----------
app.get('/api/books', async (req, res) => {
  const { status } = req.query;
  let query = 'SELECT * FROM Books';
  const request = pool.request();
  if (status) {
    query += ' WHERE Status = @status';
    request.input('status', sql.NVarChar, status);
  }
  query += ' ORDER BY AddedAt DESC';
  const result = await request.query(query);
  res.json(result.recordset);
});

// ---------- GET SINGLE BOOK ----------
app.get('/api/books/:id', async (req, res) => {
  const result = await pool.request()
    .input('id', sql.Int, req.params.id)
    .query('SELECT * FROM Books WHERE Id = @id');
  if (!result.recordset.length) return res.status(404).json({ error: 'Book not found' });
  res.json(result.recordset[0]);
});

// ---------- ADD BOOK ----------
app.post('/api/books', async (req, res) => {
  const { title, author, genre, notes } = req.body;
  if (!title || !author) {
    return res.status(400).json({ error: 'Title and author are required' });
  }
  const result = await pool.request()
    .input('title', sql.NVarChar, title)
    .input('author', sql.NVarChar, author)
    .input('genre', sql.NVarChar, genre || 'Fiction')
    .input('notes', sql.NVarChar, notes || '')
    .query(`INSERT INTO Books (Title, Author, Genre, Notes, Status, AddedAt)
            OUTPUT INSERTED.*
            VALUES (@title, @author, @genre, @notes, 'To Read', GETUTCDATE())`);
  res.status(201).json(result.recordset[0]);
});

// ---------- UPDATE BOOK ----------
app.put('/api/books/:id', async (req, res) => {
  const { title, author, genre, status, rating, notes } = req.body;
  const result = await pool.request()
    .input('id', sql.Int, req.params.id)
    .input('title', sql.NVarChar, title)
    .input('author', sql.NVarChar, author)
    .input('genre', sql.NVarChar, genre)
    .input('status', sql.NVarChar, status)
    .input('rating', sql.Int, rating)
    .input('notes', sql.NVarChar, notes)
    .query(`UPDATE Books SET Title=@title, Author=@author, Genre=@genre,
            Status=@status, Rating=@rating, Notes=@notes
            OUTPUT INSERTED.*
            WHERE Id = @id`);
  if (!result.recordset.length) return res.status(404).json({ error: 'Book not found' });
  res.json(result.recordset[0]);
});

// ---------- DELETE BOOK ----------
app.delete('/api/books/:id', async (req, res) => {
  await pool.request()
    .input('id', sql.Int, req.params.id)
    .query('DELETE FROM Books WHERE Id = @id');
  res.status(204).send();
});

// ---------- UPLOAD COVER IMAGE ----------
app.post('/api/books/:id/cover', upload.single('file'), async (req, res) => {
  const bookId = req.params.id;
  const file = req.file;
  if (!file) return res.status(400).json({ error: 'No file uploaded' });

  // Use a predictable blob name so updates overwrite
  const ext = file.originalname.split('.').pop();
  const blobName = `book-${bookId}.${ext}`;
  const blockBlob = coverContainer.getBlockBlobClient(blobName);

  await blockBlob.upload(file.buffer, file.size, {
    blobHTTPHeaders: { blobContentType: file.mimetype }
  });

  // Save the public URL on the book record
  const coverUrl = blockBlob.url;
  await pool.request()
    .input('id', sql.Int, bookId)
    .input('coverUrl', sql.NVarChar, coverUrl)
    .query('UPDATE Books SET CoverUrl = @coverUrl WHERE Id = @id');

  res.status(201).json({ message: 'Cover uploaded', coverUrl });
});

// ---------- START ----------
const PORT = process.env.PORT || 3000;
initServices().then(() => {
  app.listen(PORT, () => console.log(`BookNook API running on port ${PORT}`));
}).catch(err => {
  console.error('Failed to start:', err);
  process.exit(1);
});
```

### 1.3 Add scripts to `package.json`

```json
"scripts": {
  "start": "node server.js",
  "dev": "nodemon server.js"
}
```

### 1.4 Create `.gitignore`

```
node_modules/
.env
```

---

## Phase 2: Provision Azure Infrastructure

### 2.1 Resource group + Key Vault

```bash
# Resource group
az group create --name rg-booknook --location eastus \
  --tags Project=BookNook Environment=Practice Owner=YourName

# Key Vault (names must be globally unique - replace UNIQUE with random chars)
az keyvault create --name kv-booknook-UNIQUE \
  --resource-group rg-booknook --location eastus
```

> Replace `UNIQUE` with random characters (e.g. your initials + a number). Key Vault names are globally unique across all of Azure.

### 2.2 Azure SQL (serverless)

```bash
# Generate a strong password
SQL_PASS="$(openssl rand -base64 16)!"

# Save the password to Key Vault for safekeeping
az keyvault secret set --vault-name <KV_NAME> \
  --name "sql-admin-password" --value "$SQL_PASS"

# Create the SQL server
az sql server create --name sql-booknook-UNIQUE \
  --resource-group rg-booknook --location eastus \
  --admin-user sqladmin --admin-password "$SQL_PASS"

# Create the serverless database (auto-pauses after 60 minutes)
az sql db create --resource-group rg-booknook \
  --server sql-booknook-UNIQUE --name db-booknook \
  --compute-model Serverless --edition GeneralPurpose \
  --family Gen5 --capacity 1 --auto-pause-delay 60

# Allow Azure services to connect (needed for App Service)
az sql server firewall-rule create \
  --resource-group rg-booknook --server sql-booknook-UNIQUE \
  --name AllowAzure --start-ip-address 0.0.0.0 --end-ip-address 0.0.0.0

# Allow your IP so you can create tables from your machine
az sql server firewall-rule create \
  --resource-group rg-booknook --server sql-booknook-UNIQUE \
  --name AllowMyIP --start-ip-address <YOUR_IP> --end-ip-address <YOUR_IP>
```

> Find your public IP at `https://api.ipify.org` or by running `curl ifconfig.me`.

### 2.3 Create the database table

Connect using the Azure Portal Query Editor (SQL Database > Query editor) and run:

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

-- Insert sample data so the API has something to return
INSERT INTO Books (Title, Author, Genre, Status, Rating, Notes) VALUES
('The Hobbit', 'J.R.R. Tolkien', 'Fantasy', 'Finished', 5, 'A classic adventure.'),
('Project Hail Mary', 'Andy Weir', 'Sci-Fi', 'Reading', NULL, 'Loving it so far.'),
('Atomic Habits', 'James Clear', 'Non-Fiction', 'To Read', NULL, 'Recommended by a friend.'),
('Dune', 'Frank Herbert', 'Sci-Fi', 'Finished', 4, 'Dense but rewarding.');
```

### 2.4 Storage account + store connection string

```bash
# Storage account (names lowercase, no hyphens, 3-24 chars)
az storage account create --name stbooknookUNIQUE \
  --resource-group rg-booknook --location eastus \
  --sku Standard_LRS --kind StorageV2 \
  --allow-blob-public-access true

# Save the SQL connection string to Key Vault
az keyvault secret set --vault-name <KV_NAME> \
  --name "sql-connection-string" \
  --value "Server=sql-booknook-UNIQUE.database.windows.net;Database=db-booknook;User Id=sqladmin;Password=$SQL_PASS;Encrypt=true"
```

> **Why `--allow-blob-public-access true`?** Since August 2023, new storage accounts ship with anonymous blob access *disabled* by default — a "secure by default" change. Without this flag, the API's attempt to create a public-read `covers` container fails with `PublicAccessNotPermitted`, and cover URLs won't load. We opt in explicitly here because book covers aren't sensitive.

> The connection string is the only secret the app handles, and it never appears in code or config — it's stored in Key Vault and fetched at runtime via managed identity. Everything else (Key Vault reads, blob writes) is authenticated by the managed identity directly.

---

## Phase 3: Deploy to App Service

### 3.1 Create App Service with managed identity

```bash
# App Service Plan (B1 is the cheapest tier that supports custom domains)
az appservice plan create --name plan-booknook \
  --resource-group rg-booknook --sku B1 --is-linux

# Web app
az webapp create --resource-group rg-booknook \
  --plan plan-booknook --name booknook-UNIQUE \
  --runtime "NODE:18-lts"

# Enable system-assigned managed identity
az webapp identity assign --resource-group rg-booknook \
  --name booknook-UNIQUE
```

> Save the `principalId` value from the last command's output — you need it for the next step.

### 3.2 Grant RBAC permissions to the managed identity

```bash
# Get your subscription ID
SUB_ID=$(az account show --query id -o tsv)

# Key Vault - read secrets
az role assignment create --assignee <PRINCIPAL_ID> \
  --role "Key Vault Secrets User" \
  --scope /subscriptions/$SUB_ID/resourceGroups/rg-booknook/providers/Microsoft.KeyVault/vaults/<KV_NAME>

# Storage - write blobs
az role assignment create --assignee <PRINCIPAL_ID> \
  --role "Storage Blob Data Contributor" \
  --scope /subscriptions/$SUB_ID/resourceGroups/rg-booknook/providers/Microsoft.Storage/storageAccounts/<STORAGE_NAME>
```

> **Why this matters:** these two role assignments are what makes "no passwords in code" work. The managed identity becomes a real Azure principal that has explicit permissions to read Key Vault secrets and write blobs — and only those things.

### 3.3 Set app settings (URLs only, no secrets!)

```bash
az webapp config appsettings set --resource-group rg-booknook \
  --name booknook-UNIQUE --settings \
  KEY_VAULT_URL="https://<KV_NAME>.vault.azure.net" \
  STORAGE_URL="https://<STORAGE_NAME>.blob.core.windows.net"
```

> Notice we only set URLs, never passwords. The managed identity handles authentication. (The Node version is already fixed by the `--runtime "NODE:18-lts"` you set on the web app — on Linux App Service there's no need for `WEBSITE_NODE_DEFAULT_VERSION`, which only applies to Windows plans.)

### 3.4 Deploy the code

```bash
# From your booknook directory
az webapp up --resource-group rg-booknook --name booknook-UNIQUE \
  --runtime "NODE:18-lts"
```

### 3.5 Test the live API

```bash
# Health check
curl https://booknook-UNIQUE.azurewebsites.net/api/health

# List books (should return the 4 sample rows)
curl https://booknook-UNIQUE.azurewebsites.net/api/books

# Add a book
curl -X POST https://booknook-UNIQUE.azurewebsites.net/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"The Pragmatic Programmer","author":"Dave Thomas","genre":"Tech"}'

# Mark a book as finished
curl -X PUT https://booknook-UNIQUE.azurewebsites.net/api/books/2 \
  -H "Content-Type: application/json" \
  -d '{"title":"Project Hail Mary","author":"Andy Weir","genre":"Sci-Fi","status":"Finished","rating":5,"notes":"Excellent."}'

# Upload a cover image
curl -X POST https://booknook-UNIQUE.azurewebsites.net/api/books/1/cover \
  -F "file=@/path/to/cover.jpg"

# Open the returned coverUrl in your browser - it should load directly with no auth
```

---

## Phase 4: Monitoring & Governance

### 4.1 Create Log Analytics workspace and enable diagnostics

```bash
# Log Analytics workspace
az monitor log-analytics workspace create \
  --resource-group rg-booknook --workspace-name law-booknook \
  --location eastus

# Get the workspace ID
WORKSPACE_ID=$(az monitor log-analytics workspace show \
  --resource-group rg-booknook --workspace-name law-booknook \
  --query id -o tsv)

# Enable App Service diagnostic logs
az monitor diagnostic-settings create \
  --resource /subscriptions/$SUB_ID/resourceGroups/rg-booknook/providers/Microsoft.Web/sites/booknook-UNIQUE \
  --name diag-webapp \
  --workspace $WORKSPACE_ID \
  --logs '[{"category":"AppServiceHTTPLogs","enabled":true},{"category":"AppServiceConsoleLogs","enabled":true}]'
```

### 4.2 Create an alert rule for HTTP 5xx errors

In the Portal:

1. Go to **Monitor > Alerts > + Create > Alert rule**
2. Select your web app as the resource
3. Condition: **Http5xx > 0** in the last 5 minutes
4. Create an action group with your email address
5. Severity: **Warning (Sev 2)**
6. Name it `alert-booknook-5xx` and save

### 4.3 Set a $10 budget

In **Cost Management > Budgets > + Add**:

- Scope: the `rg-booknook` resource group
- Amount: **$10/month**
- Alert at **50% ($5)** and **80% ($8)**
- Add your email as the recipient

> This protects you from surprise bills while the project is live. The serverless SQL tier auto-pauses, but App Service B1 still costs about $13/month if you leave it running — so clean up when you're done.

---

## Phase 5: GitHub Actions CI/CD

### 5.1 Get the publish profile

```bash
az webapp deployment list-publishing-profiles \
  --resource-group rg-booknook --name booknook-UNIQUE --xml
```

Copy the **entire XML output**. In your GitHub repo:

1. Go to **Settings > Secrets and variables > Actions**
2. Click **New repository secret**
3. Name: `AZURE_WEBAPP_PUBLISH_PROFILE`
4. Value: paste the XML
5. Save

### 5.2 Create `.github/workflows/deploy.yml`

```yaml
name: Build and Deploy BookNook
on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '18'

      - run: npm install
      - run: npm test --if-present

      - uses: azure/webapps-deploy@v3
        with:
          app-name: 'booknook-UNIQUE'
          publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
          package: '.'
```

### 5.3 Push and verify

```bash
git add -A
git commit -m "feat: initial BookNook API"
git remote add origin https://github.com/<YOU>/booknook.git
git push -u origin main
```

Open the **Actions** tab in GitHub. Once the workflow turns green, your API is live and will automatically deploy on every push to `main`.

---

## Phase 6: Final Verification

Run through every feature to confirm everything works:

1. `GET /api/health` returns `{"status":"healthy"}`
2. `POST /api/books` adds a book and returns it with an `Id`
3. `GET /api/books` returns all books from SQL
4. `GET /api/books?status=Reading` filters correctly
5. `PUT /api/books/:id` updates a book's status to "Finished" with a rating
6. `POST /api/books/:id/cover` uploads an image and returns a public URL
7. The returned cover URL loads in a browser with no login or token
8. `DELETE /api/books/:id` removes a book
9. Push a code change to `main` and watch GitHub Actions auto-deploy
10. Check **Log Analytics** for request logs (may take 5-10 min to appear). Run this KQL query in the workspace:

    ```kql
    AppServiceHTTPLogs
    | where TimeGenerated > ago(1h)
    | project TimeGenerated, CsMethod, CsUriStem, ScStatus
    | order by TimeGenerated desc
    ```

11. Verify all resources in the Portal carry the `Project=BookNook` tag

---

## Stretch Goals (Optional)

If you finish early and want to push further before tackling the capstone, pick any of these — they all build on what you already have without introducing new services.

**Add a stats endpoint.** Create `GET /api/stats` that returns counts grouped by status:

```sql
SELECT Status, COUNT(*) AS Count FROM Books GROUP BY Status
```

Returns something like `{"toRead": 5, "reading": 2, "finished": 12}`.

**Add a search endpoint.** Make `GET /api/books?search=tolkien` match the title OR author using `LIKE`:

```sql
SELECT * FROM Books WHERE Title LIKE @search OR Author LIKE @search
```

Remember to wrap the search term with `%` wildcards.

**Add a response-time alert.** Create a second Azure Monitor alert that fires when average response time exceeds 2 seconds over a 5-minute window. This introduces you to *metric* alerts (versus log alerts).

**Add a deployment slot.** Create a `staging` slot, modify the GitHub Actions workflow to deploy there first, then manually swap to production once you've verified it works.

**Tighten SQL firewall.** Remove the `AllowAzure` rule and instead use App Service outbound IPs to whitelist only the App Service. Hint: `az webapp show --query outboundIpAddresses`.

---

## Clean Up Resources

When you are finished testing and have taken screenshots for your portfolio:

```bash
az group delete --name rg-booknook --yes --no-wait
```

This deletes everything in one command and stops all billing.

---

## What You Just Built

You have a real, deployed cloud application running on Azure. It demonstrates:

- **Compute** (App Service hosting Node.js)
- **Storage** (Blob Storage with public-read access for cover images)
- **Databases** (Azure SQL serverless with auto-pause)
- **Identity** (Managed identity, RBAC role assignments)
- **Security** (Key Vault for secrets, no passwords in code)
- **Monitoring** (Log Analytics, Azure Monitor alerts, KQL queries)
- **DevOps** (GitHub Actions auto-deploying on push)
- **Cost Management** (Serverless tier, budget with alerts)

You are now ready for the **Capstone**, which builds on this same pattern with VNet isolation, private endpoints, multi-table relationships, and SAS tokens. The architectural shape is familiar — you're just adding network security and richer data modeling on top of skills you've already practiced.

Good luck!
