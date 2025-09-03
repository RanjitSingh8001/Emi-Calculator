Two Wheeler EMI Calculator - PWA Package
=========================================

INSTALLATION INSTRUCTIONS:
--------------------------

1. DEPLOYMENT OPTIONS:
   a) Upload all files to any web hosting service (GitHub Pages, Netlify, Vercel, etc.)
   b) Run locally with any HTTP server

2. FOR LOCAL TESTING:
   - Install Node.js
   - Run: npx http-server . -p 8080
   - Open: http://localhost:8080

3. PWA INSTALLATION:
   - Open the web app on Android Chrome
   - Look for "Add to Home Screen" or "Install App" prompt
   - Tap "Install" to add to home screen
   - App will work offline once installed

FILES INCLUDED:
---------------
- index.html (Main app file)
- manifest.json (PWA configuration)
- sw.js (Service worker for offline functionality)
- icon-192.png & icon-512.png (App icons)
- assets/ (CSS and JavaScript bundles)
- index.js (Express server for full deployment)

FEATURES:
---------
✓ Manual EMI calculation mode
✓ Indian currency formatting (₹ with commas)
✓ Multiple tenure support (12-48 months)
✓ Copy scheme to clipboard
✓ Share scheme as image
✓ Offline functionality
✓ Installable as PWA on Android devices
✓ Local storage persistence (values saved during multitasking)

The app calculates EMI using simple interest formula:
Interest = Loan Amount × (ROI% ÷ 100) × (Tenure ÷ 12)
EMI = (Loan Amount + Interest) ÷ Tenure