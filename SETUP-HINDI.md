# KASIF X DIGITAL — GitHub Pages + Firebase setup

This package contains a complete responsive static website with:
- public home, services, about, FAQ and social links
- real Firebase email/password registration and sign-in
- email verification and password reset
- a signed-in member dialog
- optional Firebase App Check using reCAPTCHA v3

## Important: what is and is not ready
The site files are ready, but real authentication cannot work until you create your own Firebase project and paste its web-app config into `index.html`. This is required because no one should create or use a Firebase project on your behalf without your account authorization.

GitHub Pages only hosts static files. Firebase handles password storage and authentication. This site does not store passwords in HTML, JavaScript, GitHub, or browser local storage.

App Check with reCAPTCHA v3 is invisible score-based bot protection. It does not show a checkbox puzzle. Do not add a secret key to this file. Only the public site key belongs in the HTML.

## 1. Create Firebase project
1. Open https://console.firebase.google.com/
2. Create a project (use a project name you control).
3. In the project, add a Web App (`</>` icon).
4. Copy the Firebase web config object.

## 2. Enable real email/password login
1. Firebase Console → Authentication → Get started.
2. Open Sign-in method / Providers.
3. Enable Email/Password and save.
4. In Authentication settings, add your GitHub Pages hostname to Authorized domains after you know your published URL.
5. Review email templates and set a recognizable sender/project name.

## 3. Paste Firebase config
Open `index.html` and find `const FIREBASE_CONFIG`.
Replace:
- `PASTE_FIREBASE_API_KEY`
- `PASTE_PROJECT_ID`
- `PASTE_FIREBASE_APP_ID`
- `PASTE_PROJECT_ID` in `authDomain` with your real project ID

Firebase web config values are public identifiers. Security must come from Firebase Authentication and correct backend rules/settings, not from hiding this config.

## 4. Set up bot protection (recommended)
1. Create a reCAPTCHA v3 site key for your website hostname.
2. In Firebase Console → App Check, register your web app with reCAPTCHA v3.
3. Keep the reCAPTCHA secret key only in the provider/Firebase console. Never paste the secret key into `index.html`.
4. Copy the PUBLIC site key and replace `PASTE_PUBLIC_RECAPTCHA_V3_SITE_KEY` in `index.html`.
5. Deploy and test first. Check App Check metrics before enabling enforcement for supported Firebase products.

reCAPTCHA v3 is invisible and score-based; users are not asked to solve a checkbox challenge. App Check enforcement availability depends on the Firebase product and project configuration.

## 5. Add your GitHub Pages domain
1. Create a public GitHub repository.
2. Upload `index.html` to the repository root.
3. Repository → Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.
4. Wait for GitHub Pages to publish the site.
5. Copy the published hostname (for example `yourname.github.io`) and add it under Firebase Authentication → Settings → Authorized domains.
6. Add the same hostname to your reCAPTCHA key's allowed domains.

## 6. Social links
The Instagram profile, Instagram broadcast channel, Telegram channel, Telegram support, WhatsApp and email URLs were carried over from the HTML file you supplied. Facebook currently points to Facebook's home page because your specific Facebook profile/page URL was not present. Search in `index.html` for `facebook.com/` and replace it with your exact public page URL.

To change social/contact links, search for `const SOCIAL` and/or the corresponding anchor `href` values in `index.html`.

## Security reminders
- Never put a Firebase Admin SDK private key, service-account JSON, reCAPTCHA secret, passwords, OTPs or recovery codes in GitHub.
- Do not ask website visitors to send passwords or OTPs to support.
- Do not add admin privileges or private user-data features without proper backend authorization and database security rules.
- This package does not include payment collection, wallet balances, admin controls or private customer records.
