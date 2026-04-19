# Life OS — Vercel Deployment Guide

## Project Structure
```
life-os/
├── api/
│   └── chat.js        ← Vercel serverless function (secures your API key)
├── public/
│   └── index.html     ← The full Life OS app
├── vercel.json        ← Vercel routing config
└── README.md
```

## Deployment Steps

### Step 1 — Get your Anthropic API key
1. Go to https://console.anthropic.com
2. Click "API Keys" in the sidebar
3. Click "Create Key" and copy it

### Step 2 — Upload to GitHub
1. Go to https://github.com and create a new repository (name it `life-os`)
2. Upload all three files maintaining the folder structure:
   - `api/chat.js`
   - `public/index.html`
   - `vercel.json`

### Step 3 — Deploy on Vercel
1. Go to https://vercel.com and sign in
2. Click "Add New Project"
3. Import your `life-os` GitHub repository
4. Click "Deploy" (no build settings needed)

### Step 4 — Add your API key
1. In Vercel, go to your project → Settings → Environment Variables
2. Add a new variable:
   - Name:  `ANTHROPIC_API_KEY`
   - Value: your key from Step 1
3. Click Save, then go to Deployments and click "Redeploy"

### Step 5 — Open your app
Your Life OS is now live at your Vercel URL (e.g. `life-os.vercel.app`).
Open it, click "Initialize Notion Databases", and you are ready.

## Notes
- The API key is stored as a Vercel environment variable — it is never exposed to the browser.
- All AI calls go through `/api/chat` on your own Vercel deployment.
- Notion sync requires your Notion account to be authorized when you first set it up.
- The free Vercel plan is more than enough for personal use.
