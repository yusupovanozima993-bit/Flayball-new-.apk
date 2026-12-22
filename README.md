# FLYBALL MASTER — loyiha papkasi

Bu papka yuborilgan `FLYBALL_MASTER_V9.html` faylidan qayta yig‘ilgan boshlang‘ich Android/Capacitor loyihasidir.

## Tuzilishi
- `www/index.html` — o‘yinning bitta HTML fayli (ichidagi CSS/JS bilan).
- `www/config.js` — ilova sozlamalari (`updateUrl` hozircha bo‘sh).
- `package.json` — Capacitor bog‘liqliklari va buyruqlar.
- `capacitor.config.json` — Android ilova identifikatori va web papkasi.
- `.github/workflows/android-apk.yml` — GitHub Actions orqali APK yig‘ish.

## Muhim
Asl yuborilgan HTML bitta yig‘ilgan fayl bo‘lgani uchun undan o‘yinning oldingi alohida manba fayllari (masalan, asl `src/`, `assets/`, alohida CSS/JS modullari) avtomatik tiklanmaydi. Ushbu loyiha kerakli Android qobig‘i va boshlang‘ich konfiguratsiyani yaratadi; asl alohida fayllar o‘rnini bosmaydi.

`www/config.js` dagi `updateUrl` bo‘sh. Yangilanish tizimi ishlashi uchun o‘yinning kodi ushbu qiymatni amalda o‘qishi va `version.json` manzili to‘g‘ri joylashtirilishi kerak.

## Lokal tayyorlash
Node.js 20+ va Android SDK talab qilinadi:
1. `npm install`
2. `npx cap add android` (faqat Android papkasi hali yaratilmagan bo‘lsa)
3. `npx cap sync android`
4. Android Studio orqali ochib APK yig‘ing.

GitHub Actions workflow ham birinchi marta Android loyihasini yaratib, debug APK artifact sifatida chiqaradi.
