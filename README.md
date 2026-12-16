# LocalSetu public legal website

A static, responsive, dependency-free GitHub Pages project. Only the public policy pages and assets are included. No Firebase credentials, admin panel, app code, user database, or signature records belong in this repository.

## Important: before public hosting
This is a pre-launch review preview, not approved production content. The pages include the owner-supplied business address, support email and telephone and grievance officer name. Confirm you want them publicly visible, or replace them with suitable public business contact details before uploading. A public GitHub repository has visible commit history: do not upload any private contact address or information you do not want permanently public. The HTML includes draft indicators and search-engine noindex; this does NOT make the site private.

Complete/finalize the actual operative policies, any bracketed review notes, retention schedule, identity proof handling, payment decisions and effective date before Play Console submission. Confirm the email inbox is monitored and the production deletion procedure actually works for outside-app requests. Replace draft notice and noindex only when approved. Do not submit this draft as your final Play policy.

## Preview on Windows
Extract the ZIP. Open index.html in Chrome, or in PowerShell inside the extracted folder run:

    python -m http.server 8000

Open http://localhost:8000 and http://localhost:8000/delete-account.html. Ctrl+C stops the server.

## Publish on GitHub Pages
1. Sign in to GitHub. Create a new PUBLIC repository called localsetu-legal (separate from the app/admin code).
2. Upload the CONTENTS of this ZIP at repository root: index.html, delete-account.html, style.css, assets, .nojekyll and README.md. Do not upload the ZIP itself. If .nojekyll is hidden, create an empty file with that exact name in the repository.
3. Commit changes; go to Settings > Pages > Build and deployment.
4. Source: Deploy from a branch. Branch: main, folder: /(root). Save.
5. Once GitHub reports the deployment URL, use:
   - Privacy Policy: https://YOUR-GITHUB-USERNAME.github.io/localsetu-legal/
   - Account Deletion: https://YOUR-GITHUB-USERNAME.github.io/localsetu-legal/delete-account.html
   These are example paths; test both from a signed-out browser and on a phone. Enable HTTPS if offered.
6. Use the actual publicly accessible URLs in the Play Console (privacy policy and Data safety account deletion fields) and in the app once final. No new custom domain required.

Official GitHub setup: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
Google Play external deletion resource: https://support.google.com/googleplay/android-developer/answer/13327111
Google Play User Data: https://support.google.com/googleplay/android-developer/answer/10144311

## Account deletion
The request button opens a prefilled email draft addressed to the supplied support inbox. Sending still requires the user's email app and action; users may send an ordinary email manually. It never collects data on the static page, stores it in GitHub, or claims an automatic deletion. The operator needs to verify requests securely and process real deletion through the production backend, including associated data, with lawful exceptions disclosed. Do not just archive user accounts.

## Keeping policies consistent
The LocalSetu Super Admin panel remains the authoritative publication workflow. These HTML pages currently contain static copies of the private English review drafts, with relative links and an accessible email request option. They are not connected to Firebase or auto-synchronized. On publication of an approved policy version, copy the exact approved text and version/effective date into the matching page and commit it to GitHub. Verify the app and website show consistent text. Do not expose a private draft or change a previously signed receipt. A future export/sync can use an approved production read-only endpoint, but do not use local emulator URLs or publish credentials.
