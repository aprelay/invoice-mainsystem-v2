# ✅ **INVOICE-MAINSYSTEM-V2 - COPY COMPLETE!**

## 🎯 **WHAT'S DONE:**

✅ **Copied entire system** from `/home/user/webapp` → `/home/user/invoice-mainsystem-v2`
✅ **Updated all project names** to `invoice-mainsystem-v2`
✅ **Git repository initialized** with clean history
✅ **Setup guides created** (SETUP_GUIDE_V2.md, AZURE_CREDENTIALS_TEMPLATE.md)
✅ **Placeholders added** for new Cloudflare resources
✅ **Ready for deployment**

---

## 📂 **PROJECT LOCATION:**

```
/home/user/invoice-mainsystem-v2
```

---

## 📋 **NEXT STEPS - YOU NEED TO DO:**

### **1️⃣ Create GitHub Repository**

**Go to:** https://github.com/new

**Settings:**
- Repository name: `invoice-mainsystem-v2`
- Description: `Invoice Main System V2 - Complete invoice automation`
- Visibility: **Public**
- **DO NOT** check any boxes (no README, .gitignore, license)

**Then run:**
```bash
cd /home/user/invoice-mainsystem-v2
git remote add origin https://github.com/aprelay/invoice-mainsystem-v2.git
git push -u origin main
```

---

### **2️⃣ Create Azure AD Application**

**Portal:** https://portal.azure.com

**Path:** Azure Active Directory → App registrations → New registration

**Settings:**
- **Name**: `Invoice Main System V2`
- **Supported accounts**: Multitenant (Any Azure AD directory)
- **Redirect URI**: 
  - Type: `Web`
  - URL: `https://invoice-mainsystem-v2.pages.dev/auth/callback`

**After creation, get:**
- ✅ Client ID (Application ID)
- ✅ Client Secret (create in "Certificates & secrets")
- ✅ Tenant ID (Directory ID)

**Add API Permissions:**
- Mail.Send
- Mail.ReadWrite
- offline_access
- User.Read

**Grant admin consent** (if you're admin)

---

### **3️⃣ Create Cloudflare Resources**

**Run these commands:**

```bash
cd /home/user/invoice-mainsystem-v2

# Create D1 Database
npx wrangler d1 create invoice-automation-v2

# Copy the database_id and update wrangler.jsonc

# Create KV Namespaces
npx wrangler kv:namespace create PDF_CACHE
npx wrangler kv:namespace create INVOICE_IMAGE_CACHE
npx wrangler kv:namespace create OAUTH_TOKENS

# Copy each KV ID and update wrangler.jsonc
```

---

### **4️⃣ Apply Database Migrations**

```bash
cd /home/user/invoice-mainsystem-v2

# Local test
npx wrangler d1 migrations apply invoice-automation-v2 --local

# Production
npx wrangler d1 migrations apply invoice-automation-v2
```

---

### **5️⃣ Set Cloudflare Secrets**

```bash
cd /home/user/invoice-mainsystem-v2

# Azure AD credentials
npx wrangler pages secret put OAUTH_CLIENT_ID --project-name invoice-mainsystem-v2
npx wrangler pages secret put OAUTH_CLIENT_SECRET --project-name invoice-mainsystem-v2
npx wrangler pages secret put OAUTH_TENANT_ID --project-name invoice-mainsystem-v2
```

---

### **6️⃣ Deploy to Cloudflare Pages**

```bash
cd /home/user/invoice-mainsystem-v2

# Install dependencies
npm install

# Build
npm run build

# Create Pages project
npx wrangler pages project create invoice-mainsystem-v2 \
  --production-branch main \
  --compatibility-date 2026-01-15

# Deploy
npx wrangler pages deploy dist --project-name invoice-mainsystem-v2
```

---

### **7️⃣ Configure Bindings in Cloudflare Dashboard**

**Go to:** Cloudflare Dashboard → Pages → invoice-mainsystem-v2

**Settings → Functions:**

**D1 Binding:**
- Variable: `DB`
- Database: `invoice-automation-v2`

**KV Bindings:**
- Variable: `PDF_CACHE` → Your PDF_CACHE namespace
- Variable: `INVOICE_IMAGE_CACHE` → Your INVOICE_IMAGE_CACHE namespace
- Variable: `OAUTH_TOKENS` → Your OAUTH_TOKENS namespace

**Save**

---

### **8️⃣ Update Production URL in Code**

**File:** `/home/user/invoice-mainsystem-v2/src/index.tsx`

**Find (around line 5680):**
```typescript
const productionUrl = 'https://invoice-system-7fc.pages.dev'
```

**Change to:**
```typescript
const productionUrl = 'https://invoice-mainsystem-v2.pages.dev'
```

**Redeploy:**
```bash
cd /home/user/invoice-mainsystem-v2
npm run build
npx wrangler pages deploy dist --project-name invoice-mainsystem-v2
```

---

## 📝 **CREDENTIALS TO FILL:**

```
===========================================
INVOICE-MAINSYSTEM-V2 CREDENTIALS
===========================================

AZURE AD:
-----------
Client ID:     ________________________
Client Secret: ________________________
Tenant ID:     ________________________

CLOUDFLARE:
-----------
D1 Database ID:              ________________________
KV PDF_CACHE ID:             ________________________
KV INVOICE_IMAGE_CACHE ID:   ________________________
KV OAUTH_TOKENS ID:          ________________________

URLs:
-----------
GitHub:      https://github.com/aprelay/invoice-mainsystem-v2
Production:  https://invoice-mainsystem-v2.pages.dev
Automation:  https://invoice-mainsystem-v2.pages.dev/automation
```

---

## ⚠️ **IMPORTANT:**

- ✅ **Original system UNTOUCHED** - This is a complete separate instance
- ✅ **New databases required** - Don't reuse old D1/KV IDs
- ✅ **New Azure AD app required** - Don't reuse old credentials
- ✅ **Test thoroughly** before production use

---

## 📚 **DETAILED GUIDES:**

- **Full Setup**: `/home/user/invoice-mainsystem-v2/SETUP_GUIDE_V2.md`
- **Azure Credentials**: `/home/user/invoice-mainsystem-v2/AZURE_CREDENTIALS_TEMPLATE.md`

---

## ✅ **READY TO START?**

1. Create GitHub repo
2. Push code
3. Create Azure AD app
4. Create Cloudflare resources
5. Deploy!

**Let me know when you're ready to proceed with any step!** 🚀
