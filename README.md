# Northstar CRM — Vercel deployment

This is a static, single-page CRM application.

## Deploy with Vercel
1. Extract this ZIP.
2. In Vercel, choose **Add New → Project** and import the extracted folder from a Git repository, or use the Vercel CLI from this folder.
3. Set **Framework Preset** to `Other`.
4. Leave **Build Command** and **Output Directory** empty (or use `.` as the output directory if prompted).
5. Deploy.

The app is served from `index.html` at the site root. Chart.js, Font Awesome, and Google Fonts are loaded from CDNs, so those visual assets require an internet connection.

## Data storage note
CRM records are stored in the browser's `localStorage`. Data is local to each browser/device and is not shared between users or synchronized to a server. Use the in-app JSON backup regularly. This static deployment does not provide authentication, server-side storage, or multi-user access.
