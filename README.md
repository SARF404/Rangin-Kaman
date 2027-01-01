# 🌈 Rangin Kaman | رنگین‌کمان

**کنترل چراغ روتر با OpenWrt و LuCI** · [English](#english)

رنگین‌کمان چراغ روتر را به نشانگر وضعیت شبکه تبدیل می‌کند. مثلاً می‌توانید برای شب نور آبی کم‌رنگ انتخاب کنید، هنگام قطع اینترنت چراغ را قرمز و چشمک‌زن کنید و پس از برگشت اتصال، دوباره همان نور شب را ببینید.

> **وضعیت پروژه**

> آزمون پایداری روی Google WiFi (Gale) ادامه دارد. زمان انتشار و شمارهٔ نسخهٔ بعدی هنوز مشخص نشده‌اند.

## حالت‌های کنترل

| حالت | کاربرد | نمونه |
| ---: | ---: | ---: |
| دستی | انتخاب رنگ، روشنایی و افکت | نور گرم و ثابت برای شب |
| هوشمند | تغییر نور بر اساس وضعیت شبکه یا روتر | نور نارنجی وقتی تأخیر شبکه زیاد می‌شود |
| ترکیبی | اجرای افکت دلخواه همراه با هشدارهای اولویت‌دار | توقف موقت افکت تنفسی هنگام قطع اینترنت |

## امکانات

- **داشبورد** — مشاهدهٔ وضعیت چراغ و قانون فعال، کنترل سریع و تنظیم تایمر
- **استودیوی نور** — ساخت توالی رنگ‌ها، تنظیم زمان هر مرحله و پیش‌نمایش روی چراغ
- **قوانین** — ترکیب شرط‌های اتصال اینترنت، پینگ، از دست رفتن بسته‌ها، دما و مصرف پردازنده
- **زمان‌بندی** — تنظیم برنامهٔ هفتگی برای تغییر رفتار چراغ در ساعت‌های مختلف

## سازگاری و بازخورد

دستگاه مرجع Google WiFi (Gale) با OpenWrt و رابط LuCI است. پشتیبانی از رنگ و تنظیم روشنایی به سخت‌افزار و درایور چراغ بستگی دارد. سازگاری با مدل‌های دیگر هنوز تأیید نشده است.

برای گزارش مشکل، مدل روتر، نسخهٔ OpenWrt، حالت کنترل، مراحل تکرار و رفتار مورد انتظار و مشاهده‌شده را بنویسید. پیش از ارسال تصویر یا گزارش، اطلاعات خصوصی شبکه را حذف کنید.

---

## English

**Rangin Kaman** turns the status LED on Google WiFi (Gale) into a network indicator controlled through OpenWrt’s LuCI interface.

| Mode | Example |
| --- | --- |
| Manual | Set a dim evening light or design a timed color sequence. |
| Smart | Switch to amber when latency exceeds a threshold you choose. |
| Hybrid | Interrupt a breathing effect with a red outage alert, then resume the effect when connectivity returns. |

The dashboard shows the active rule and provides quick controls, timers and weekly schedules. Rules can combine connectivity, packet loss, CPU usage and temperature. Preview a sequence on the router before saving it.

**Project status**

Stability testing is underway on Gale. Support for other devices is unverified. Color and brightness controls depend on the LED hardware and driver. The next release number and date are still open.

**Reporting a problem**

Include your router model, OpenWrt version, control mode, steps to reproduce, and expected and actual behavior. Remove private network details from screenshots and logs.

[GNU General Public License v2.0 only](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)
