EXAMPORTAL DEMO - NO DATABASE
Files: index.html, styles.css, app.js.
Run locally: open index.html in a browser, or from this folder run `py -m http.server 8000` and open http://localhost:8000.
Azure App Service: create a Web App and deploy these three files to the site's wwwroot folder (or ZIP deploy with the files at the ZIP root). This is a static front-end demo; no database connection is needed.
Features: 10 sample MCQs, 30-minute timer, question navigation, mark-for-review, browser localStorage answer persistence, 60% pass threshold, result summary, answer review and text result download.
Limitations: no database, server-side authentication, admin backend, secure scoring, multi-user persistence or production-grade exam integrity. localStorage is browser/device-specific and can be cleared by the user. This is for a functional UI demonstration only, not real examinations or 100,000-user capacity testing.
