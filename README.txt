Volleyball Stat Tracker (PWA)

Files: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png
Keep them together in the same folder.

Install on Android:
1. Upload the folder to any free HTTPS host (GitHub Pages, Netlify Drop, Cloudflare Pages).
   A PWA cannot be installed from a file on your phone; it must be served over https.
2. Open the site's address in Chrome on your phone.
3. Menu (three dots) > Install app / Add to Home screen.
4. Open it once with a connection; after that it works offline.

Updating: change the version name in sw.js (vb-stats-v10 -> vb-stats-v11) whenever you edit
index.html, otherwise phones keep showing the cached old version.

Stats are stored on the device in the app's browser storage.
