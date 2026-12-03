NOCTURNE PWA — INSTALLATION

This folder contains the installable web app package.

IMPORTANT:
A Progressive Web App must be served from HTTPS (or localhost) to install and use its offline service worker. Opening index.html directly from Downloads is not enough.

EASIEST FREE HOSTING OPTION:
1. On a computer, create a free GitHub account if you do not have one.
2. Create a new public repository named nocturne-budget.
3. Upload all files and folders from this package (index.html, manifest.webmanifest, service-worker.js, icons/).
4. In the repository, open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch, select main and / (root), then Save.
6. Wait for GitHub Pages to publish your site. Open the published HTTPS URL on your Android phone in Chrome.
7. In Chrome, tap the three-dot menu and choose Install app or Add to Home screen.

DATA:
Nocturne stores your budgeting data in browser storage on the device. Use the app's Export Backup feature regularly. Clearing Chrome site data or using a different browser/device may remove or not show your data. The backup is important.

This is a local-first personal budgeting prototype. It does not connect to banks automatically.
