# ساخت فایل نصبی «نجات» (اندروید APK و آیفون IPA)

## روش کار
۱. همین پوشه را در یک مخزن (Repository) در GitHub بارگذاری کنید (`index.html` ریشه، `package.json`، پوشه‌های `scripts` و `.github`).
۲. در GitHub به تب **Actions** بروید.
۳. **Build Android APK** را انتخاب و **Run workflow** بزنید. پس از چند دقیقه در پایین صفحه‌ی اجرا، بخش **Artifacts** فایل `taali-android-apk` (شامل APK) آماده دانلود است.
۴. برای آیفون **Build iOS IPA** را اجرا کنید (توضیح امضا در پایین).

با هر بار تغییر `index.html` و اجرای دوباره، نسخه‌ی جدید ساخته می‌شود. اسکریپت `scripts/prepare.js` کتابخانه‌های اکسل/زیپ و فونت وزیرمتن را دانلود و داخل برنامه قرار می‌دهد تا برنامه **کاملاً آفلاین** کار کند. ذخیره‌ی فایل‌های خروجی در نسخه‌ی نصبی داخل پوشه‌ی `Documents/Taali` انجام و منوی اشتراک‌گذاری باز می‌شود.

## اندروید
- **Debug APK**: بدون هیچ تنظیمی ساخته می‌شود و برای نصب مستقیم روی گوشی کافی است (نصب از منابع ناشناس را مجاز کنید).
- **Release امضاشده** (برای انتشار): یک Keystore بسازید (`keytool -genkey -v -keystore release.keystore -alias taali -keyalg RSA -keysize 2048 -validity 10000`) و در GitHub ← Settings ← Secrets این مقادیر را بگذارید:
  `ANDROID_KEYSTORE_BASE64` (خروجی `base64 release.keystore`)، `ANDROID_KEYSTORE_PASSWORD`، `ANDROID_KEY_ALIAS`.

## آیفون (iOS)
- نصب روی آیفون **بدون حساب Apple Developer (۹۹ دلار در سال) ممکن نیست**؛ این محدودیت اپل است.
- بدون Secrets: فقط یک آرشیو بدون امضا ساخته می‌شود (برای اطمینان از کامپایل؛ روی دستگاه نصب نمی‌شود).
- با حساب توسعه‌دهنده این Secrets را بگذارید: `IOS_CERT_P12_BASE64`، `IOS_CERT_PASSWORD`، `IOS_PROVISION_PROFILE_BASE64`، `IOS_PROVISION_PROFILE_NAME`، `IOS_TEAM_ID`. شناسه‌ی برنامه `ir.taali.app` است و باید با Provisioning Profile شما یکی باشد (در `capacitor.config.json` قابل تغییر). برای انتشار در App Store روش `method` را در workflow به `app-store` تغییر دهید.

## نکته‌ها
- این زیرساخت در محیط من اجرا و آزمایش نشد (دسترسی شبکه نبود)؛ اولین اجرا ممکن است به اصلاح جزئی (مثلاً نسخه‌ی افزونه‌ها) نیاز داشته باشد.
- شناسه‌ی برنامه (`appId`) و نام را در `capacitor.config.json` می‌توانید تغییر دهید.
