# Portfolio V2 — Cloud Technology
Static website; no backend, API key, build command or paid hosting required.

## Deploy safely
1. Extract the ZIP. In your existing GitHub repository create `feature/portfolio-v2` from `main`.
2. Switch to that branch. Upload the CONTENTS of the extracted folder (index.html, css, js, assets, README.md, .nojekyll), not the enclosing folder. Replace existing index.html. Keep any existing resume or other assets until reviewed.
3. Add your actual resume as `assets/resume.pdf`. The download button appears when the server returns a PDF. For local testing use an HTTP server, not file://.
4. Commit to the feature branch, open a pull request targeting main, review changes, then merge. In Settings > Pages select Deploy from a branch, main, /(root). Check Actions for the deployment result and use the URL displayed in Pages settings. A project repository may have a URL with a repository-name suffix.

## Local test
Run `python -m http.server 8000` from this directory and open http://localhost:8000.

## Editing guide
- index.html: text, experience, education, skills, links. Search visible text with Ctrl+F.
- css/style.css: colors (variables at top), layout and responsive styles.
- js/particles.js: animated network background.
- js/calendar.js: blockedDates and time options (time options are in index.html). Mountain Time uses America/Denver and automatically accounts for daylight saving; India uses Asia/Kolkata. Calendar requests open the visitor's email client, not an automatic booking. No live calendar connection.
- js/main.js: navigation and resume detection.
- assets/profile.jpg: cropped supplied photograph.

## Before publishing
Verify employment details and skills. Employment dates, numerical achievements and certifications are intentionally omitted pending confirmation. Project cards are focus areas/lab ideas, not claims of completed public projects. Initials are used instead of official logos. Resume not supplied in this package; add it yourself. Review public contact information and photo. Test links, calendar and mobile layout on the feature branch locally before merging.
