# Elara

Personal "already happened" audio stories (Android analog of Stella – Manifest Anything).
Capacitor 8 + a plain web app in `www/`. Every push builds a debug APK in GitHub Actions; pushes to `main` publish it in Releases.

M0 (developer mode): story text and voice come from Gemini with a key entered in Settings on the phone.
M1 moves the key to a Cloudflare Worker.

Local: `npm ci && npx cap sync android && cd android && ./gradlew assembleDebug`.
