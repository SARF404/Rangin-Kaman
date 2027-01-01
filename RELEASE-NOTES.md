# پیش‌نویس انتشار · Release draft

[English](#english) · [راهنما / User guide](USER-GUIDE.md) · [نصب / Installation](INSTALL.md) · [تغییرات / Changes](CHANGELOG.md)

<div dir="rtl" lang="fa">

**وضعیت فعلی — فقط مستندات.** این صفحه پیش‌نویس معرفی اولین بستهٔ عمومی رنگین‌کمان در این مخزن است. فعلاً فایل نصب، سورس برنامه، برچسب یا تاریخ قطعی برای دریافت وجود ندارد. فایل ZIP خودکار مخزن شامل برنامه نیست.

## چه چیزی در انتظار شماست؟

چراغ و دکمهٔ Google WiFi را از پنل دوزبانهٔ LuCI در OpenWrt تنظیم کنید. برای نمونه، یک نور کم‌مصرف شبانه بسازید، برای قطع اینترنت هشدار تعریف کنید و با دو کلیک نتیجهٔ آزمون شبکه را ببینید.

- **خانه** — منبع فعلی نور، روشنایی اعمال‌شده، تایمر، وضعیت سرویس و منابع روتر را کنار هم ببینید.
- **دستی** — از رنگ ثابت یا افکت آماده شروع کنید. برای نور اختصاصی از توالی چندمرحله‌ای یا سبک‌های گیمینگ استفاده کنید.
- **هوشمند** — کیفیت ارتباط، دسترسی به اینترنت، وضعیت سرویس و بار دستگاه را به قوانین دارای اولویت وصل کنید.
- **ترکیبی** — نور دلخواه را نگه دارید و وضعیت را هنگام رویداد، در فاصله‌های زمانی یا با دکمه نمایش دهید.
- **میانبرها** — الگوهای فشار را به فرمان‌های نور، شبکه و سرویس‌های پشتیبانی‌شده اختصاص دهید.

## سازگاری و موارد مهم ارتقا

دستگاه مرجع Google WiFi با نام سخت‌افزاری Gale است. وجود LuCI و پشتیبانی سخت‌افزاری از کانال‌های RGB و دکمه ضروری است. نصب موفق بسته روی دستگاه دیگر به‌تنهایی سازگاری سخت‌افزار را ثابت نمی‌کند.

پیش از ارتقا، تنظیمات و بستهٔ سالم قبلی را خارج از روتر نگه دارید. پس از ارتقا ابتدا نور دستی و وضعیت سرویس را بررسی کنید. سپس پروفایل‌ها، زمان‌بندی و الگوی دکمه را مرور کنید. فعال‌سازی میانبرها رفتار فشار کوتاه را تغییر می‌دهد. فرمان‌های شبکه ممکن است نشست مدیریت را قطع کنند.

## آزمون و محدودیت‌ها

- بررسی‌های آفلاین رابط، ساخت آزمایشی، نحو اسکریپت‌ها، فهرست نصب و حذف و هشت سناریوی بازپخش سلامت انجام شده‌اند. این بررسی‌ها جای آزمون سخت‌افزار را نمی‌گیرند.
- نتیجهٔ نهایی پایش شبانه‌روزی، اعتبارسنجی VPN و سنجش در مرورگر واقعی هنوز تأیید نشده‌اند. در دسترس بودن هر پایشگر به سرویس و پیکربندی آن بستگی دارد.
- پیش از انتشار باید بستهٔ نهایی، ارتقا با تنظیمات موجود، راه‌اندازی مجدد و بازگشت به وضعیت قبلی ارزیابی شوند. نتایج بیلد آزمایشی به‌صورت خودکار به بستهٔ نهایی نسبت داده نمی‌شوند.

## دریافت و بازخورد

برای نصب یا ارتقا، فایل APK برای apk و فایل IPK برای opkg در نظر گرفته شده است. روش آفلاین با انتقال یک فایل به `/tmp` و اجرای یک دستور انجام می‌شود. فرمان آنلاین هر بسته همراه همان انتشار در `INSTALL-ONLINE.txt` قرار می‌گیرد. نصب واقعی IPK هنوز تأیید نشده است.

پس از انتشار، فایل نصب، بایگانی سورس و بستهٔ کامل را از بخش Releases همان مخزن بگیرید. در بستهٔ کامل، فهرست SHA256SUMS را با فایل‌های استخراج‌شده بررسی کنید. فایل ناسازگار یا نامعتبر را نصب نکنید. مشکلات عادی را با قالب باگ و موارد امنیتی را مطابق راهنمای امنیت گزارش کنید.

</div>

## English

**Documentation preview.** This is a draft for the first public package in this repository. There is no installer, application source, release tag or confirmed date here yet. GitHub’s automatic repository ZIP does not contain the application.

### What to expect

Configure the Google WiFi light and button through bilingual OpenWrt LuCI pages. For example, design a dim night light, interrupt it with an outage alert and check connectivity with two taps.

- **Home** brings together the current lighting source, applied brightness, timer, service state and router resources.
- **Manual** offers solid colors, presets, multi-step sequences and gaming styles.
- **Smart** connects link quality, connectivity, service state and router load to prioritized lighting rules.
- **Hybrid** keeps your preferred lighting and shows status on events, at intervals or on demand.
- **Shortcuts** maps gestures to lighting, network and supported service actions.

### Compatibility and upgrade impact

The reference device is Google WiFi, hardware name Gale. LuCI and hardware support for the RGB channels and button are required. Successful package installation on another device does not establish hardware compatibility.

Keep your configuration and the previous working package off the router. After upgrading, check manual lighting and service health first, then review profiles, schedules and button mappings. Enabling shortcuts changes the normal short press. Network actions can disconnect your management session.

### Validation and limitations

- Offline checks covered the UI, a temporary package build, shell syntax, installation and removal manifests, and eight health replay scenarios. These are separate from hardware tests.
- The full-day observation, VPN checks and real-browser measurements await final review. Monitor availability depends on installed services and configuration.
- The final package still needs validation of upgrades with existing settings, restart behavior and recovery. Candidate results do not certify the final build.

### Download and feedback

Use APK for apk or IPK for opkg. Offline installation and upgrades take one command after copying the file to `/tmp`. The release-specific online commands will be in `INSTALL-ONLINE.txt`. IPK installation still needs device validation.

After publication, use this repository’s Releases area for the installer, source archive and complete bundle. Verify extracted files against SHA256SUMS in the complete bundle. Do not install a mismatched or incompatible file. Use the bug form for ordinary problems and follow [private reporting guidance](SECURITY.md) for security issues.
