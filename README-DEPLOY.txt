RASM 360 — Installable PWA deployment package

FILES
- index.html: the latest RASM 360 timetable application
- manifest.webmanifest: app name, start URL, display mode and icons
- service-worker.js: secure-origin service worker and app-shell fallback
- icons/: 192px and 512px app icons

DEPLOYMENT
1. Extract this ZIP.
2. Upload index.html, manifest.webmanifest, service-worker.js and the icons folder
   together into the SAME folder on your website hosting.
3. Serve that folder over HTTPS (not file:// and not an ordinary local file share).
4. Open the hosted index.html URL in Chrome or Edge.
5. Wait for the page to finish loading, then choose the browser's Install app option
   or use the RASM 360 Install App button.

IMPORTANT
- Do not upload only index.html; all companion files are required.
- If the app is hosted in a subfolder, keep all files together in that subfolder.
- The service worker caches the app shell only. Firebase data and other live
  application operations still require a network connection.
- After replacing files on the server, reload the site. If an old service worker
  is controlling the page, close the installed app and reload the browser tab.
- iPhone/iPad users generally install through Safari Share > Add to Home Screen.
- Installation availability depends on browser/platform support and secure HTTPS hosting.
