# Iowa United FC Coaching Academy

Permanent coaching resource for Iowa United FC.

Website: https://iowaunitedfc.github.io/iufc-coaching-academy/

## Current manual

`index.html` is based on `IUFC_Winter_Camp_2027_Academy_v20.html`. Weekly thumbnails show available fields (3 for Weeks 1–5; 2 for Weeks 6–8) and session times. Clicking a weekly thumbnail jumps to its Baseline session at a glance panel, including clicking the currently selected week again. The original coaching content, title, branding, and graphics are preserved. The repository and hosting are intended to remain a permanent academy resource beyond the winter camp.

Source v20 SHA-256: `C748AF55B41D712B06A007B5B66DB3907ED5EDD92437BE7044C6A991C382EAB2`.

## Publish future updates

1. Keep a backup of the current manual. Prepare and preview the revised HTML locally. Preserve embedded images and scripts.
2. Rename the approved updated HTML to `index.html`.
3. Open this repository on GitHub. On the Code tab choose **Add file > Upload files** and upload the new `index.html` at the repository root. This replaces the existing file; do not put it in a subfolder.
4. Enter a descriptive commit message, then commit to `main` (or use a branch and pull request for review, then merge into `main`).
5. Open **Actions** and wait for the **pages build and deployment** run for that commit to succeed.
6. Open the website and refresh. Test Program Overview, Weeks 1–8, back-to-navigation links, and graphics on desktop and mobile. If an older version is cached, hard refresh or use a private window.

Pages configuration: **Settings > Pages > Deploy from a branch > main > / (root)**. `.nojekyll` tells Pages to serve the HTML without Jekyll processing. Every published change to `main` triggers deployment automatically. No build tools, paid services, custom domain, or subscriptions are required.

## Restore an earlier version

Use the file's GitHub History to find a known-good `index.html`, download that version, and upload it again as `index.html` in a new commit. Wait for the Pages deployment to succeed and repeat the checks. Keep the repository name and owner unchanged to preserve the website URL.
