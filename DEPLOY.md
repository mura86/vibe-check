# Deploy Vibe Check (2 minutes, no tools required)

You have two ways to put this live on GitHub Pages. Pick one.

## Option A — Browser only (no git, no terminal)
1. Go to https://github.com/new
2. Repository name: **vibe-check**  ·  visibility: **Public**  ·  do NOT add a README.  Click **Create repository**.
3. On the new repo page, click **"uploading an existing file"** (or go to `https://github.com/<you>/vibe-check/upload/main`).
4. Drag in ALL of these files from this folder:
   - index.html
   - favicon.svg
   - og-image.png
   - og-source.svg
   - README.md
   - LICENSE
   - .nojekyll
5. Click **Commit changes**.
6. Go to **Settings → Pages**. Under "Build and deployment", Source = **Deploy from a branch**, Branch = **main**, folder = **/ (root)**. Click **Save**.
7. Wait ~1 minute, then open: **https://<you>.github.io/vibe-check/**

## Option B — Terminal (git or GitHub CLI)
```powershell
cd "D:\Users\Mura\Desktop\Claude Sandbox\product-pipeline\inputs\ideas\Mini-app"
git init -b main
git add .
git commit -m "Vibe Check - client-side aura reader MVP"
# With GitHub CLI:
gh repo create vibe-check --public --source=. --push
gh api -X POST "repos/$(gh api user -q .login)/vibe-check/pages" -f "source[branch]=main" -f "source[path]=/"
# Without gh: create the empty 'vibe-check' repo on github.com first, then:
# git remote add origin https://github.com/<you>/vibe-check.git
# git push -u origin main   (then enable Pages in Settings)
```

## After it's live (optional, 30 sec — improves social previews)
In `index.html`, change the og:image line to the absolute URL:
`<meta property="og:image" content="https://<you>.github.io/vibe-check/og-image.png" />`
Commit that one change. Now link unfurls (Twitter/iMessage/Discord) show the aura banner.

## Make money the right way
Open `index.html`, find `const TIP_URL` near the top of the <script>, and set it to your
Ko-fi / Buy Me a Coffee / Stripe Payment Link / PayPal.me. That's the footer tip button.
