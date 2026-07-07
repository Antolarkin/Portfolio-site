# Anto Larkin — Portfolio

A single-page portfolio site. No build step, no dependencies — just static files.

## Files
- `index.html` — the site
- `favicon.ico`, `favicon-512.png` — browser tab icon
- `og-image.png` — preview image shown when the link is shared on LinkedIn, WhatsApp, Twitter/X, etc.

## Deploy with GitHub Pages (free, ~2 minutes)

1. Create a new GitHub repo — for a URL like `antolarkinx.github.io`, name the repo exactly `antolarkinx.github.io` (replace with your GitHub username). Any other name works too, it'll just live at `username.github.io/repo-name`.
2. Upload these files to the repo (drag-and-drop on github.com works, or via git):
   ```
   git init
   git add .
   git commit -m "Add portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**.
5. Wait 1–2 minutes — your site will be live at:
   - `https://<your-username>.github.io/` (if the repo is named `<your-username>.github.io`), or
   - `https://<your-username>.github.io/<repo-name>/` (any other repo name)

## After it's live
- Add the URL to your LinkedIn profile, resume, and email signature.
- Share the link anywhere and it'll show the OG preview image automatically (Slack, LinkedIn, iMessage, WhatsApp all support this).
- To update content later, just edit `index.html` and push — Pages redeploys automatically.
