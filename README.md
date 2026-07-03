# IDAN — Deploy to Netlify

This folder is a complete, ready-to-deploy site: a static frontend (`index.html`) plus a
serverless function (`netlify/functions/claude.js`) that talks to the Anthropic API on
the server side, so your API key is never exposed in the browser.

## 1. Get an Anthropic API key

Create one at https://console.anthropic.com (Settings → API Keys). This is a **paid,
metered API key** — different from a claude.ai subscription. You'll be billed for usage
(research + plan generation + War Room chats all consume tokens).

## 2. Deploy this folder to Netlify

**Option A — drag and drop:**
1. Go to https://app.netlify.com/drop
2. Drag this whole folder in.

**Option B — Netlify CLI:**
```bash
npm install -g netlify-cli
cd idan-netlify
netlify deploy --prod
```

**Option C — Git:**
Push this folder to a GitHub repo, then "Import an existing project" in Netlify and
point it at the repo. Build command: leave blank. Publish directory: `.`

## 3. Set your API key as an environment variable

In the Netlify dashboard: **Site configuration → Environment variables → Add a variable**
- Key: `ANTHROPIC_API_KEY`
- Value: your key from step 1

Then **redeploy** (Deploys → Trigger deploy) so the function picks up the new variable.

## 4. Test it

Open your Netlify site URL, paste a goal, hit Deploy. If something's wrong you'll get a
specific error pointing at either the function (missing key / not deployed) or the API
itself (rejected request) rather than a generic failure.

## Notes & limitations

- **Storage is per-browser** (`localStorage`), not per-account. Clearing browser data or
  switching devices means starting fresh. If you want real multi-device accounts, that
  needs a database + auth layer — happy to help build that next if you want it.
- **Model + token limits** are set server-side in `netlify/functions/claude.js` (currently
  `claude-sonnet-5`, 2048 max output tokens). Check https://docs.claude.com for current
  model names if Anthropic updates them.
- **Cost control**: since anyone who visits your public URL can trigger API calls, consider
  adding basic abuse protection (rate limiting, a simple access code) before sharing it
  widely — otherwise a bot or bad actor could run up your Anthropic bill.
