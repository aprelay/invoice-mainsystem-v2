# 📋 **AZURE AD CREDENTIALS - INVOICE-MAINSYSTEM-V2**

## ⚠️ **FILL IN AFTER CREATING AZURE AD APP**

```
===========================================
AZURE AD APPLICATION CREDENTIALS
===========================================

Application Name: Invoice Main System V2

Client ID (Application ID):
_______________________________________________

Client Secret (Value):
_______________________________________________

Tenant ID (Directory ID):
_______________________________________________

Redirect URI:
https://invoice-mainsystem-v2.pages.dev/auth/callback

===========================================
```

## 📝 **HOW TO CREATE AZURE AD APP:**

1. **Portal**: https://portal.azure.com
2. **Path**: Azure Active Directory → App registrations → New registration
3. **Name**: `Invoice Main System V2`
4. **Supported accounts**: Multitenant
5. **Redirect URI**: `https://invoice-mainsystem-v2.pages.dev/auth/callback`

## 🔑 **API PERMISSIONS NEEDED:**

- ✅ Mail.Send
- ✅ Mail.ReadWrite
- ✅ offline_access
- ✅ User.Read

## 🚀 **AFTER YOU HAVE CREDENTIALS:**

Run these commands to set Cloudflare secrets:

```bash
cd /home/user/invoice-mainsystem-v2

# Set Client ID
npx wrangler pages secret put OAUTH_CLIENT_ID --project-name invoice-mainsystem-v2

# Set Client Secret
npx wrangler pages secret put OAUTH_CLIENT_SECRET --project-name invoice-mainsystem-v2

# Set Tenant ID
npx wrangler pages secret put OAUTH_TENANT_ID --project-name invoice-mainsystem-v2
```

---

**After setting secrets, deploy:**
```bash
cd /home/user/invoice-mainsystem-v2
npm run build
npx wrangler pages deploy dist --project-name invoice-mainsystem-v2
```
