# 🚀 Deployment Guide — Pradeep Kumar Portfolio

## Option 1: Deploy to Vercel (Recommended — Free & Fast)

### Step 1: Push to GitHub
Open PowerShell and run:
```powershell
cd pradeep-portfolio
git init
git add .
git commit -m "Initial portfolio commit"
gh repo create pradeep-portfolio --public --source=. --push
```
> If you don't have `gh` CLI: install from https://cli.github.com

### Step 2: Deploy on Vercel
1. Go to https://vercel.com and sign in with GitHub
2. Click **"Add New Project"**
3. Select your `pradeep-portfolio` repository
4. Click **Deploy** — Vercel auto-detects Next.js
5. Your site is live at `https://pradeep-portfolio.vercel.app` 🎉

---

## Option 2: Run Locally (PowerShell)

```powershell
# Navigate to the project
cd pradeep-portfolio

# Install dependencies
npm install

# Run development server
npm run dev
```
Open http://localhost:3000 in your browser.

```powershell
# Build for production
npm run build
npm start
```

---

## Option 3: Deploy to GitHub Pages (Static Export)

Add to `next.config.mjs`:
```js
output: 'export'
```

Then:
```powershell
npm run build
# Upload the /out folder to GitHub Pages
```

---

## Custom Domain
After Vercel deployment:
1. Go to Vercel Dashboard → Your Project → Settings → Domains
2. Add your domain (e.g. pradeepkumar.dev)
3. Update DNS records as shown

## Environment
- Node.js 18+
- npm 9+
