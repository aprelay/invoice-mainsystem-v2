# 📋 **AZURE AD CREDENTIALS TEMPLATE**

## Copy this template and fill in your actual values

---

## **Azure AD Application Credentials**

### **From Azure Portal → App Registration → Overview**

```
Application (client) ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
Directory (tenant) ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### **From Azure Portal → Certificates & secrets**

```
Client Secret Value: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Client Secret Expiry: YYYY-MM-DD
```

---

## **Cloudflare D1 Database**

### **After running:** `npx wrangler d1 create invoice-automation-v2`

```
Database Name: invoice-automation-v2
Database ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

---

## **Cloudflare KV Namespaces**

### **After running KV creation commands:**

#### **PDF Cache**
```
KV Namespace Name: PDF_CACHE_V2
KV Namespace ID: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

#### **Invoice Image Cache**
```
KV Namespace Name: INVOICE_IMAGE_CACHE_V2
KV Namespace ID: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

#### **OAuth Tokens**
```
KV Namespace Name: OAUTH_TOKENS_V2
KV Namespace ID: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

---

## **GitHub Repository**

```
Repository URL: https://github.com/aprelay/invoice-mainsystem-v2
```

---

## **Production URLs**

### **After Cloudflare deployment:**

```
Production URL: https://invoice-mainsystem-v2.pages.dev
Preview URL: https://xxxxxxxx.invoice-mainsystem-v2.pages.dev
Automation URL: https://invoice-mainsystem-v2.pages.dev/automation
```

---

## 🔐 **SECURITY NOTES**

1. ⚠️ **NEVER commit these credentials to git**
2. ⚠️ **Store Client Secret securely** (you can only see it once)
3. ⚠️ **Use Cloudflare secrets** for production deployment
4. ⚠️ **Rotate secrets** regularly (every 6-12 months)

---

## ✅ **CHECKLIST**

Before deployment, verify you have:

- [ ] Azure Client ID
- [ ] Azure Client Secret
- [ ] Azure Tenant ID
- [ ] Cloudflare D1 Database ID
- [ ] Cloudflare KV Namespace IDs (3 total)
- [ ] GitHub repository created
- [ ] Azure redirect URIs configured

---

## 🎯 **PASTE YOUR CREDENTIALS BELOW**

When you have your credentials, paste them here (in this file only, DO NOT commit to git):

```
CLIENT_ID=
CLIENT_SECRET=
TENANT_ID=
D1_DATABASE_ID=
KV_PDF_CACHE_ID=
KV_IMAGE_CACHE_ID=
KV_OAUTH_TOKENS_ID=
```

---

**Status:** Waiting for Azure AD credentials
**Next:** Run setup commands after credentials are provided
