# IRONWROUGHT — GitHub Pages Playtest Package (v2.1.2)

## Quick Setup on GitHub (2 minutes)
1. Create a new **Public** repository on GitHub (for example, `ironwrought`).
2. Unzip this package and upload all files inside it (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.png`, `.nojekyll`, `README.md`) to the root of the `main` branch.
3. Go to **Settings → Pages → Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)` → click **Save**.
4. Wait ~1–2 minutes and open `https://<your-github-username>.github.io/<repo-name>/`.

## How Friends Install It on Their Phones
- **Android (Chrome)**: Open the link → tap the **⋮** menu → **Add to Home screen** (or **Install app**).
- **iPhone (Safari)**: Open the link → tap the **Share** button → **Add to Home Screen**.

## Pushing Future Updates
Whenever we ship a new version (v2.1.3, v2.2, etc.), just replace `index.html` in your GitHub repo and commit. Your friends will automatically load the newest build the next time they open the app, and their saves stay intact.
