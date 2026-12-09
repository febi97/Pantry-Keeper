# Pantry Keeper (installable PWA)
Works offline. Data is saved on the device.

## Try it locally
    python3 -m http.server 8080   # open http://localhost:8080

## Put it on your phone
1. Upload this folder to any HTTPS host (Netlify Drop, GitHub Pages, Cloudflare Pages, Firebase Hosting).
2. Open the link in Chrome on Android, tap the menu, then "Install app" / "Add to Home screen".
   On iPhone: Safari, Share, "Add to Home Screen".

## Optional: real Android APK
Paste your hosted URL into https://www.pwabuilder.com and choose Android, or wrap with Capacitor:
    npm i @capacitor/core @capacitor/cli @capacitor/android
    npx cap init Pantry com.example.pantry --web-dir .
    npx cap add android && npx cap open android
