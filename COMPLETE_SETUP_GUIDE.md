# 🚀 **INVOICE-MAINSYSTEM-V2 - COMPLETE SETUP GUIDE**

## ✅ **WHAT'S BEEN DONE**

1. ✅ **Copied entire system** from `/home/user/webapp` → `/home/user/invoice-mainsystem-v2`
2. ✅ **Updated project name** in `wrangler.jsonc` to `invoice-mainsystem-v2`
3. ✅ **Initialized git repository** with initial commit
4. ✅ **Ready for GitHub push** (repo needs to be created manually)

---

## 📋 **WHAT YOU NEED TO DO**

### **Step 1: Create GitHub Repository (MANUAL)**

**Go to:** https://github.com/new

**Settings:**
- **Repository name**: `invoice-mainsystem-v2`
- **Description**: Invoice Main System V2 - Separate Instance
- **Visibility**: Public or Private (your choice)
- **Initialize**: ❌ **DO NOT** initialize with README, .gitignore, or license

**Click**: "Create repository"

---

### **Step 2: Push Code to GitHub**

After creating the repo, run these commands in the sandbox:

```bash
cd /home/user/invoice-mainsystem-v2
git remote add origin https://github.com/aprelay/invoice-mainsystem-v2.git
git push -u origin main
```

**Expected output:**
```
✅ Branch 'main' set up to track remote branch 'main' from 'origin'
✅ Code pushed to GitHub
```

**Verify:** https://github.com/aprelay/invoice-mainsystem-v2

---

### **Step 3: Create NEW Azure AD Application**

**Go to:** https://portal.azure.com

#### **3.1 Create App Registration**

1. Navigate to: **Azure Active Directory** → **App registrations** → **New registration**

2. **Settings:**
   - **Name**: `Invoice System V2`
   - **Supported account types**: Accounts in any organizational directory (Any Azure AD directory - Multitenant)
   - **Redirect URI**: 
     - **Platform**: Web
     - **URL**: `https://invoice-mainsystem-v2.pages.dev/auth/callback`

3. Click **Register**

#### **3.2 Copy Application Credentials**

After registration, you'll see:

```
Application (client) ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
Directory (tenant) ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

**Save these values!**

#### **3.3 Create Client Secret**

1. Go to: **Certificates & secrets** → **Client secrets** → **New client secret**
2. **Description**: `Invoice System V2 Secret`
3. **Expires**: 24 months (recommended)
4. Click **Add**
5. **⚠️ COPY THE SECRET VALUE IMMEDIATELY** (you can't see it again!)

```
Client Secret Value: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

#### **3.4 Configure API Permissions**

1. Go to: **API permissions** → **Add a permission**
2. Select: **Microsoft Graph** → **Delegated permissions**
3. Add these permissions:
   - ✅ `User.Read`
   - ✅ `Mail.Send`
   - ✅ `Mail.ReadWrite`
   - ✅ `offline_access`

4. Click: **Grant admin consent for [Your Organization]**
5. Wait for status to show: ✅ **Granted**

---

### **Step 4: Create NEW Cloudflare Resources**

**⚠️ IMPORTANT**: You said you'll use a **different Cloudflare account/API**

#### **4.1 Create D1 Database**

**If using the SAME Cloudflare account:**
```bash
npx wrangler d1 create invoice-automation-v2
```

**If using a DIFFERENT Cloudflare account:**
1. Login to your new Cloudflare account: `npx wrangler login`
2. Create database: `npx wrangler d1 create invoice-automation-v2`

**Output:**
```
✅ Successfully created DB 'invoice-automation-v2'
Database ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

**Copy the Database ID** and update `wrangler.jsonc`:

```jsonc
{
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "invoice-automation-v2",
      "database_id": "YOUR-NEW-DATABASE-ID-HERE"
    }
  ]
}
```

#### **4.2 Create KV Namespaces**

**Create 3 KV namespaces:**

```bash
# 1. PDF Cache
npx wrangler kv:namespace create "PDF_CACHE_V2"
# Output: id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"

# 2. Invoice Image Cache
npx wrangler kv:namespace create "INVOICE_IMAGE_CACHE_V2"
# Output: id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"

# 3. OAuth Tokens
npx wrangler kv:namespace create "OAUTH_TOKENS_V2"
# Output: id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

**Update `wrangler.jsonc`:**

```jsonc
{
  "kv_namespaces": [
    {
      "binding": "PDF_CACHE",
      "id": "YOUR-PDF-CACHE-ID"
    },
    {
      "binding": "INVOICE_IMAGE_CACHE",
      "id": "YOUR-IMAGE-CACHE-ID"
    },
    {
      "binding": "OAUTH_TOKENS",
      "id": "YOUR-OAUTH-TOKENS-ID"
    }
  ]
}
```

#### **4.3 Create Cloudflare Pages Project**

```bash
cd /home/user/invoice-mainsystem-v2
npx wrangler pages project create invoice-mainsystem-v2 --production-branch main
```

**Output:**
```
✅ Successfully created the 'invoice-mainsystem-v2' project.
```

---

### **Step 5: Configure Cloudflare Secrets**

**Set Azure AD credentials as Cloudflare secrets:**

```bash
cd /home/user/invoice-mainsystem-v2

# Set Client ID
npx wrangler pages secret put OAUTH_CLIENT_ID --project-name invoice-mainsystem-v2
# Paste your Azure Client ID when prompted

# Set Client Secret
npx wrangler pages secret put OAUTH_CLIENT_SECRET --project-name invoice-mainsystem-v2
# Paste your Azure Client Secret when prompted

# Set Tenant ID
npx wrangler pages secret put OAUTH_TENANT_ID --project-name invoice-mainsystem-v2
# Paste your Azure Tenant ID when prompted
```

**Verify secrets:**
```bash
npx wrangler pages secret list --project-name invoice-mainsystem-v2
```

**Expected output:**
```
✅ OAUTH_CLIENT_ID
✅ OAUTH_CLIENT_SECRET
✅ OAUTH_TENANT_ID
```

---

### **Step 6: Apply Database Migrations**

**Apply migrations to your NEW D1 database:**

```bash
cd /home/user/invoice-mainsystem-v2
npx wrangler d1 migrations apply invoice-automation-v2 --local
npx wrangler d1 migrations apply invoice-automation-v2
```

**Expected output:**
```
✅ Migrations applied successfully
```

---

### **Step 7: Build and Deploy**

```bash
cd /home/user/invoice-mainsystem-v2

# Install dependencies (if needed)
npm install

# Build the project
npm run build

# Deploy to Cloudflare Pages
npx wrangler pages deploy dist --project-name invoice-mainsystem-v2
```

**Expected output:**
```
✨ Deployment complete! 
🌎 https://xxxxxxxx.invoice-mainsystem-v2.pages.dev
```

---

### **Step 8: Configure Azure Redirect URI (CRITICAL!)**

**After deployment, you'll get a production URL:**
```
https://invoice-mainsystem-v2.pages.dev
```

**Go back to Azure Portal:**

1. Azure AD → App registrations → **Invoice System V2**
2. Authentication → Redirect URIs → **Add URI**
3. Add:
   - `https://invoice-mainsystem-v2.pages.dev/auth/callback`
   - `https://xxxxxxxx.invoice-mainsystem-v2.pages.dev/auth/callback` (preview URL from deployment)

4. Click **Save**

---

### **Step 9: Test the System**

#### **9.1 Test OAuth Login**

1. Go to: `https://invoice-mainsystem-v2.pages.dev`
2. Click: **Add Microsoft Account**
3. Login with Microsoft credentials
4. **Expected**: Account added successfully

#### **9.2 Test Invoice Generation**

1. Enter invoice details
2. Click: **Generate Invoice**
3. **Expected**: Invoice generated and email sent

#### **9.3 Test Automation System**

1. Go to: `https://invoice-mainsystem-v2.pages.dev/automation`
2. Click: **Sync OAuth Accounts**
3. Select accounts
4. Paste test email addresses
5. Click: **TEST** (up to 10 emails)
6. **Expected**: All emails sent successfully

---

## 📊 **SUMMARY OF CREDENTIALS NEEDED**

### **Azure AD Application**
- ✅ Client ID: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`
- ✅ Client Secret: `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
- ✅ Tenant ID: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`

### **Cloudflare Resources**
- ✅ D1 Database ID: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`
- ✅ KV Namespace (PDF_CACHE): `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
- ✅ KV Namespace (INVOICE_IMAGE_CACHE): `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
- ✅ KV Namespace (OAUTH_TOKENS): `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

### **GitHub Repository**
- ✅ Repo: `https://github.com/aprelay/invoice-mainsystem-v2`

---

## 🎯 **CURRENT STATUS**

| Task | Status |
|------|--------|
| Copy code | ✅ DONE |
| Update project name | ✅ DONE |
| Initialize git | ✅ DONE |
| Create GitHub repo | ⏳ WAITING (you need to create manually) |
| Push to GitHub | ⏳ WAITING (after repo created) |
| Create Azure AD App | ⏳ WAITING (you need to create) |
| Create Cloudflare resources | ⏳ WAITING (you need to create with your account) |
| Configure secrets | ⏳ WAITING (after Azure AD created) |
| Deploy to Cloudflare | ⏳ WAITING (after all setup) |
| Test system | ⏳ WAITING (after deployment) |

---

## ⚠️ **IMPORTANT NOTES**

### **Different Cloudflare Account**
- You mentioned using a **different Cloudflare account/API**
- Make sure you login with: `npx wrangler login` (use your NEW account)
- All Cloudflare resources will be created in the NEW account

### **Separate Databases**
- This system uses **completely separate databases**
- No data is shared with the original system
- You can test independently

### **Original System Untouched**
- Original repo: `https://github.com/aprelay/invoice-system` ✅ Untouched
- Original production: `https://invoice-system-7fc.pages.dev` ✅ Still running
- Original database: Still active ✅

---

## 🚀 **NEXT STEPS**

1. **Create GitHub repo** manually at: https://github.com/new
2. **Tell me when ready** and I'll push the code
3. **Create Azure AD app** following Step 3
4. **Provide credentials**: Client ID, Secret, Tenant ID
5. **I'll help configure** Cloudflare resources
6. **Deploy and test**

---

## 📞 **READY TO PROCEED?**

**Tell me when you've:**
1. ✅ Created GitHub repo `invoice-mainsystem-v2`
2. ✅ Ready to provide Azure AD credentials

**Then I'll:**
1. Push code to GitHub
2. Help configure Cloudflare
3. Set up secrets
4. Deploy to production
5. Verify everything works

---

**Current location:** `/home/user/invoice-mainsystem-v2`
**Git status:** ✅ Initialized with initial commit
**Ready for:** GitHub repo creation → push → Azure setup → Cloudflare deployment
