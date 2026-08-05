# Studio Dashboard — Vercel Deploy

Static site. Reads live pipeline data from the public Claude/Dropshipping-Studio folder in Google Drive via the Drive API.

## One-time setup (~5 min)

### 1. Make the Drive folder link-readable
Google Drive → `Claude/Dropshipping-Studio` → Share → General access: **Anyone with the link — Viewer**.
(This exposes pipeline/trend data to anyone with the dashboard URL. Memos and kits in the folder become readable too.)

### 2. Create a Google API key
1. console.cloud.google.com → create project (any name)
2. APIs & Services → Library → enable **Google Drive API**
3. APIs & Services → Credentials → Create credentials → **API key**
4. Restrict it: API restrictions → Google Drive API only. After step 3 below, add a website restriction for your Vercel domain (`https://<your-app>.vercel.app/*`).

### 3. Deploy
vercel.com/new → drag this folder (`studio-dashboard-web`) onto the page → Deploy. No build settings needed.

### 4. First load
Open the site, paste the API key when prompted. It's stored in your browser's localStorage only — not in the deployed code. Use "Change API key" (top right) to rotate.

## Notes
- The key is visible to anyone using the page's network requests, which is why the referrer restriction + Drive-API-only restriction matter. With a link-public folder, the key grants nothing beyond what the public link already allows.
- Data updates whenever the studio's scheduled scans write new files; hit Reload on the page.
- The Cowork sidebar artifact remains the private, zero-setup version of this same dashboard.
