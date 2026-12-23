# KAMBOH Cricket Tournament — Android project

Is folder mein original KAMBOH web-app prototype ko Capacitor Android project ke liye prepare kiya gaya hai. Original teal/white styling, welcome panel, team photo, logo, registration form, captain application, admin demo, teams, approved players aur announcements preserve kiye gaye hain.

## APK build karne ka mobile-friendly tareeqa (GitHub Actions)

1. GitHub par sign in/create account karein.
2. Is project folder ki tamam files ek naye repository mein upload karein (repository name: `kamboh-cricket-tournament`).
3. Repository ke **Actions** tab mein jaayein.
4. **Build Kamboh Android APK** workflow select karein.
5. **Run workflow** press karein.
6. Build complete hone par run ke neeche **Artifacts** se `KAMBOH-debug-APK` download karein.
7. ZIP extract karein; `app-debug.apk` Android phone par install karein. Android agar permission maange to browser/file manager ke liye “Install unknown apps” allow karein.

## Important current limitations

- Ye debug APK workflow hai, Play Store release/signing ke liye nahi.
- Existing prototype data browser/device localStorage mein rehta hai; doosre phones ke darmiyan sync nahi hota.
- Admin screen abhi demo hai, secure login nahi. Public release se pehle Firebase Authentication, Firestore, Storage aur security rules implement karna zaroori hai.
- Profile photo currently select hoti hai, lekin upload/storage backend implemented nahi.
- Is project ko Android wrapper ke saath prepare kiya gaya hai; is ZIP mein pehle se compiled APK shamil nahi.

## Local build (computer required)

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

APK path: `android/app/build/outputs/apk/debug/app-debug.apk`
