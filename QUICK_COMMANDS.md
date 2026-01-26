# ⚡ QUICK COMMANDS REFERENCE

## 🔍 Check Current Status

```bash
cd /home/user/invoice-mainsystem-v2
git status
git log --oneline -5
```

## 📤 Push to GitHub (After repo created)

```bash
cd /home/user/invoice-mainsystem-v2
git remote add origin https://github.com/aprelay/invoice-mainsystem-v2.git
git push -u origin main
```

## 🔐 Azure AD Application Setup

**Portal:** https://portal.azure.com

**Steps:**
1. Azure Active Directory → App registrations → New registration
2. Name: `Invoice System V2`
3. Redirect URI: `https://invoice-mainsystem-v2.pages.dev/auth/callback`
4. Copy: Client ID, Tenant ID
5. Create Client Secret → Copy immediately
6. Add API permissions: User.Read, Mail.Send, Mail.ReadWrite, offline_access
7. Grant admin consent

## ☁️ Cloudflare Setup (Different Account)

```bash
# Login to your new Cloudflare account
npx wrangler login

# Create D1 Database
npx wrangler d1 create invoice-automation-v2

# Create KV Namespaces
npx wrangler kv:namespace create "PDF_CACHE_V2"
npx wrangler kv:namespace create "INVOICE_IMAGE_CACHE_V2"
npx wrangler kv:namespace create "OAUTH_TOKENS_V2"

# Update wrangler.jsonc with the IDs
```

## 🚀 Deployment Commands

```bash
cd /home/user/invoice-mainsystem-v2

# Install dependencies
npm install

# Build
npm run build

# Create Cloudflare Pages project
npx wrangler pages project create invoice-mainsystem-v2 --production-branch main

# Configure secrets
npx wrangler pages secret put OAUTH_CLIENT_ID --project-name invoice-mainsystem-v2
npx wrangler pages secret put OAUTH_CLIENT_SECRET --project-name invoice-mainsystem-v2
npx wrangler pages secret put OAUTH_TENANT_ID --project-name invoice-mainsystem-v2

# Apply migrations
npx wrangler d1 migrations apply invoice-automation-v2 --local
npx wrangler d1 migrations apply invoice-automation-v2

# Deploy
npx wrangler pages deploy dist --project-name invoice-mainsystem-v2
```

## 🧪 Testing Commands

```bash
# Test OAuth login
curl https://invoice-mainsystem-v2.pages.dev/auth/microsoft

# Test automation system
curl https://invoice-mainsystem-v2.pages.dev/automation

# Check deployment
npx wrangler pages deployment list --project-name invoice-mainsystem-v2
```

## 📊 Useful Commands

```bash
# Check secrets
npx wrangler pages secret list --project-name invoice-mainsystem-v2

# View D1 database
npx wrangler d1 execute invoice-automation-v2 --command="SELECT * FROM email_queue LIMIT 5"

# Check KV namespaces
npx wrangler kv:namespace list

# View deployment logs
npx wrangler pages deployment tail --project-name invoice-mainsystem-v2
```

## 🔄 Update Commands

```bash
# Make changes to code
cd /home/user/invoice-mainsystem-v2

# Commit changes
git add .
git commit -m "your message"
git push origin main

# Rebuild and redeploy
npm run build
npx wrangler pages deploy dist --project-name invoice-mainsystem-v2
```

## 📝 Documentation Files

- `START_HERE.md` - Quick start
- `DEPLOYMENT_READY.md` - Current status
- `COMPLETE_SETUP_GUIDE.md` - Full guide
- `CREDENTIALS_TEMPLATE.md` - Credentials template
- `QUICK_COMMANDS.md` - This file

## ⚠️ Important URLs

**Azure Portal:**
- https://portal.azure.com

**GitHub:**
- https://github.com/new (Create repo)
- https://github.com/aprelay/invoice-mainsystem-v2 (After creation)

**Production (After deployment):**
- https://invoice-mainsystem-v2.pages.dev
- https://invoice-mainsystem-v2.pages.dev/automation

## 💡 Quick Tips

1. **Always use absolute paths** when running commands
2. **Save credentials immediately** (especially Azure Client Secret)
3. **Test locally** before deploying: `npm run build && npm run dev`
4. **Check logs** if deployment fails: `npx wrangler pages deployment tail`
5. **Update Azure redirect URIs** after getting production URL

## 🆘 Troubleshooting

**Build fails?**
```bash
rm -rf node_modules dist .wrangler
npm install
npm run build
```

**Deployment fails?**
```bash
# Check authentication
npx wrangler whoami

# Verify project exists
npx wrangler pages project list

# Check secrets
npx wrangler pages secret list --project-name invoice-mainsystem-v2
```

**OAuth not working?**
- Verify Azure redirect URIs match production URL
- Check secrets are set: `npx wrangler pages secret list`
- Verify API permissions are granted in Azure

---

**Current location:** `/home/user/invoice-mainsystem-v2`
**Status:** ⏳ Waiting for GitHub repo + Azure credentials
