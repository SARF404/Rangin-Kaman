# تاریخچهٔ تغییرات · Changelog

[English](#english) · [معرفی / Overview](README.md) · [پیش‌نویس انتشار / Release draft](RELEASE-NOTES.md)

<div dir="rtl" lang="fa">

این فهرست مسیر توسعه را از جدیدترین تغییرات به قدیمی‌ترین نشان می‌دهد. گروه‌ها بر اساس قابلیت مرتب شده‌اند و به معنی انتشار بسته‌های جداگانه نیستند. تاریخچهٔ عمومی این مخزن با مستندات شروع می‌شود.

## در دست آماده‌سازی

### نمایش هوشمند و اولویت نور

- نمایش وضعیت هنگام رویداد، طبق برنامه یا با دکمه در حالت ترکیبی کنار هم قرار گرفت. برای نمایش زمان‌دار و دکمه‌ای می‌توان نور عادی پروفایل هوشمند یا وضعیت اتصال را انتخاب کرد.
- نمایش منبع فعال نور به تب‌ها اضافه شد تا مشخص باشد چرا نور فعلی با رنگ انتخاب‌شده فرق دارد.
- اولویت هشدارهای ضروری هنگام استفاده از میانبرها اصلاح و پروفایل‌های آمادهٔ ترکیبی با رفتار نمایش هماهنگ شدند.

### طراحی و مشاهدهٔ میانبرها

- سازندهٔ الگو به خط زمان مجهز شد. نمایش زندهٔ فعالیت دکمه و دسته‌بندی فرمان‌های وضعیت به تشخیص تفاوت کلیک و نگه‌داشتن کمک می‌کنند.
- مجموعهٔ پروفایل‌های آماده گسترش یافت. انتخاب پروفایل‌های شخصی و آماده در یک نما قرار گرفت و فهرست اولیه برای دسترسی سریع کوتاه‌تر شد.
- بازه‌های نگه‌داشتن قابل تنظیم شدند و امکان مشاهدهٔ الگوها، آمار، نسخه‌های قبلی و موارد حذف‌شده اضافه شد.

### استودیوی نور و پروفایل‌ها

- جلوه‌های آب‌وهوایی به مجموعهٔ نور اضافه شدند. پروفایل‌های آمادهٔ هوشمند و ترکیبی گسترش یافتند.
- طراحی ترکیبی به انتخاب نور دستی، انتخاب رفتار هوشمند و اجرای ترکیب تقسیم شد. پیش‌نمایش مشترک کمک می‌کند نتیجهٔ انتخاب‌ها را پیش از اجرا ببینید.

### پشتیبانی از دکمهٔ فیزیکی

- برای دکمهٔ روتر، میانبرهای کلیکی، نگه‌داشتن و ترکیب این دو اضافه شد. تنظیم رفتار بازنشانی کارخانه از انتخاب فرمان میانبر جداست.
- ثبت الگو، سنجش ریتم فشار، بررسی سلامت دکمه، قفل، اجرای مشروط و زمان‌بندی پروفایل‌ها اضافه شدند.

### زیرساخت نصب و آزمون

- بررسی فهرست فایل‌های نصب و حذف، بازپخش داده‌های سلامت و آزمون مسیر ارتقا گسترش یافتند.
- کنترل دستی، قوانین، افکت‌های شروع و پیش‌نمایش از یک سرویس مشترک برای نوشتن روی چراغ استفاده می‌کنند. مسیر تنظیمات برای ارتقا حفظ شده است.

برای وضعیت آزمون‌ها و محدودیت‌های شناخته‌شده، پیش‌نویس انتشار را ببینید.

</div>

## English

These development milestones run from recent work back to the project foundations. They group related changes and do not represent separate published packages. Public repository history begins with documentation.

### In preparation

#### Smart views and lighting priority

- Hybrid now brings together event, scheduled and button views. Scheduled and button views can show either connectivity or the normal light of a Smart profile.
- Each tab identifies what currently controls the LED so you can explain why the output differs from the selected color.
- Critical alerts take precedence over shortcut feedback. Ready-made Hybrid profiles were aligned with the display behavior.

#### Shortcut design and monitoring

- The gesture builder gained a timeline. Live button activity and grouped status commands make it easier to distinguish taps from holds.
- The preset collection expanded. Personal and ready-made profiles share a view with a compact initial selection.
- Adjustable hold bands, a pattern map, usage statistics, previous revisions and a recycle bin were added.

#### Lighting studio and profiles

- Weather effects joined the lighting library. Smart and Hybrid gained more ready-made profiles.
- Hybrid setup now moves from a manual base to Smart behavior and then activation. The shared preview shows how the choices fit together.

#### Physical button support

- Tap sequences, holds and mixed gestures became programmable. Factory-reset behavior has separate controls.
- Pattern recording, timing calibration, button health checks, locking, conditions and profile schedules were added.

#### Installation and verification

- Checks expanded to cover installation and removal manifests, recorded health scenarios and upgrade behavior.
- A single service controls the LED for manual lighting, rules, startup effects and previews. The configuration path remains stable across upgrades.

See the [release draft](RELEASE-NOTES.md) for validation status and known limitations.
