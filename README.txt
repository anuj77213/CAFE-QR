Test: www/index.html ko Chrome me kholo.
APK (Node.js + Android Studio chahiye):
  npm install
  npx cap add android
  npx cap open android
  Android Studio me: Build > Build APK

APK bina Android Studio (GitHub):
  Saari files (.github folder bhi) GitHub repo me daalo > Actions tab > Build APK > cafe-qr-apk download karo.
Web app (Firebase Hosting):
  npm install -g firebase-tools
  firebase login
  firebase use --add
  firebase deploy --only hosting
  Link phone me kholo > Add to Home Screen.
