# Padhai with Lugai - Android APK

Is project mein tumhari `index.html` Capacitor ke through Android app mein pack hai.
APK GitHub Actions apne aap bana deta hai.

## APK banane ke steps (laptop par kuch install nahi karna)

1. GitHub par ek **nayi repo** banao (jaise `padhai-apk`).
2. Is folder ki **saari files** us repo mein upload karo.
   Dhyan rakho: `.github` folder bhi upload ho (hidden folder hai).
3. Repo mein **Actions** tab kholo. Build apne aap chalna shuru ho jaata hai (3-6 minute).
   Na chale to "Build Android APK" > **Run workflow** dabao.
4. Build khatam hone par us run ko kholo. Neeche **Artifacts** mein
   `PadhaiWithLugai-apk` milega. Download karo, zip kholo, andar `app-debug.apk` hai.
5. APK ko phone mein bhejo aur install karo
   (Settings mein "Install unknown apps" allow karna padega).

## Site update hone par
`www/index.html` ko nayi file se replace karo aur commit karo. APK dobara ban jaayega.

## Firebase ke liye
Firebase Console > Authentication > Settings > **Authorized domains** mein `localhost` add kar do.
App Android par `https://localhost` se chalti hai.
