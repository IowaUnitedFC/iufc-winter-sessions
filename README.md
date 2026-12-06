# Iowa United FC Coaching Academy

Permanent coaching resource for Iowa United FC.

Website: https://huston345.github.io/iufc-coaching-academy/

## Original manual

`index.html` is an unchanged copy of `IUFC_Winter_Camp_2027_Academy_v18.html`, including its existing camp title, branding, content, graphics, navigation, and functionality. The repository and hosting are intended to remain a permanent academy resource beyond the winter camp.

Original SHA-256: `D99A6120FBF2D6FFE8AF7CA0E994227C13636DAF39066E25DC3F94074D8262D7`.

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
