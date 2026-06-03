# TenderIQ – AI-Powered Tender Intelligence

## 🚀 Deploy to Vercel (5 minutes)

### Option A – Drag & Drop (Easiest)
1. Go to [vercel.com](https://vercel.com) and create a free account
2. From your dashboard, click **"Add New Project"**
3. Choose **"Deploy from CLI or drag folder"**
4. Drag the entire `tenderiq` folder into the drop zone
5. Vercel auto-detects Vite — click **Deploy**
6. Your app is live at `https://tenderiq-xxxx.vercel.app` 🎉

### Option B – GitHub (Recommended for updates)
1. Push this folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → **Add New Project** → Import from GitHub
3. Select the repo — Vercel auto-configures everything
4. Click **Deploy**
5. Every future `git push` auto-redeploys ✨

## ⚙️ Adding Your Anthropic API Key

The app uses the Anthropic API. To keep your key secure in production:

1. In Vercel dashboard → your project → **Settings → Environment Variables**
2. Add: `VITE_ANTHROPIC_API_KEY` = your key from [console.anthropic.com](https://console.anthropic.com)
3. Redeploy

> ⚠️ Note: For a production app with paying users, route API calls through a backend (e.g. Vercel Edge Functions) to keep your key private.

## 🛠 Local Development

```bash
npm install
npm run dev
```

Then open http://localhost:5173
