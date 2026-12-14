# Layer Farm Records – free setup (no cost, no subscription)

All steps below use free accounts. Do them once.

## 1. Put the app online (GitHub Pages, free)
1. Create a free account at github.com.
2. Create a new public repository. Name it `YOURUSERNAME.github.io`
   (this exact name makes the Android app open without a browser bar).
3. Upload every file from this zip, including `.nojekyll`.
4. Repository Settings -> Pages -> Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
5. After a minute the app is live at `https://YOURUSERNAME.github.io/`.

## 2. Google sign-in (free)
1. Go to console.cloud.google.com and create a project (no billing needed).
2. APIs & Services -> Library: enable **Google Sheets API**.
3. OAuth consent screen: User type External, fill in app name and your email. Leave it in "Testing".
4. Under Test users, add the Gmail address of **every person/account** who will use the app.
5. Credentials -> Create credentials -> OAuth client ID -> Web application.
   Authorized JavaScript origins: `https://YOURUSERNAME.github.io`
6. Copy the Client ID.

## 3. Make the APK (free)
1. Go to pwabuilder.com, enter `https://YOURUSERNAME.github.io/`, press Start.
2. Choose Package for stores -> Android -> Generate. Download the zip.
3. Copy the `.apk` to your phone, open it, and allow "install unknown apps" when asked.
4. Keep the signing key file from the zip somewhere safe, you need it for future updates.
5. Optional: PWABuilder gives you an `assetlinks.json`. Put it in a `.well-known` folder in your repo to hide the address bar.

## 4. First use
1. Open the app -> Drive tab -> paste the Client ID -> Save settings -> Sign in & sync now.
2. Open the created Google Sheet, Share it as **Editor** with the other Google accounts.
3. In the Drive tab tap "Copy connection link" and send it to the other phones.
   Opening that link connects them. They tap "Sign in & sync now".

## Notes
- Sign-in shows "Google hasn't verified this app". That is normal for a personal app: Advanced -> Continue.
- In Testing mode Google asks you to sign in again about once a week.
- App updates: upload new files to the repo, then reopen the app twice.
