# نصب و ارتقا · Install & upgrade

[فارسی](#fa) · [English](#english) · [دریافت بسته‌ها / Releases](https://github.com/SARF404/Rangin-Kaman/releases)

<a id="fa"></a>
<div dir="rtl" lang="fa">

**وضعیت انتشار** — هنوز بسته‌ای برای دانلود عمومی منتشر نشده است. نصب APK روی Google WiFi (Gale) بررسی شده است. IPK آزمایشی است و نصب واقعی آن روی OpenWrt 24.10 هنوز تأیید نشده است.

## نصب آفلاین در یک خط

۱. پس از انتشار، از قسمت Assets فقط بستهٔ مناسب روترتان را بگیرید. فایل ZIP سورس را انتخاب نکنید. برای ارتقا، ابتدا از تنظیمات پشتیبان بگیرید. نیازی به حذف نسخهٔ قبلی نیست.

۲. پس از بررسی SHA-256، فایل را بدون تغییر نام با WinSCP یا SCP به <code>/tmp</code> روتر منتقل کنید. فقط یک فایل مطابق الگوی دستور در این پوشه باشد.

۳. با SSH وارد روتر شوید و **فقط یکی از دو دستور زیر** را اجرا کنید. روش نصب و ارتقا یکسان است.

**OpenWrt 25.12 و جدیدتر با apk — فایل APK**

<pre dir="ltr"><code>apk add --no-network --allow-untrusted /tmp/luci-app-router-led-control-*.apk</code></pre>

**OpenWrt 24.10 و نسخه‌های قدیمی‌تر سازگار با opkg — فایل IPK**

<pre dir="ltr"><code>opkg install /tmp/luci-app-router-led-control_*.ipk</code></pre>

سپس در LuCI به <b dir="ltr">Services → Rangin Kaman</b> بروید. اگر منو ظاهر نشد، یک بار از LuCI خارج شوید و دوباره وارد شوید.

## نصب آنلاین در یک خط

بعد از انتشار، فایل متنی <code>INSTALL-ONLINE.txt</code> همان انتشار را باز کنید. فقط خط مربوط به <code>apk</code> یا <code>opkg</code> را در SSH روتر اجرا کنید. دستور، بستهٔ مشخص همان انتشار را از GitHub می‌گیرد، هش آن را بررسی می‌کند و فقط در صورت تطابق، نصب را شروع می‌کند. انتقال دستی لازم نیست.

برای این روش، روتر باید به GitHub دسترسی داشته باشد و <code>curl</code>، گواهی‌های HTTPS و <code>sha256sum</code> در دسترس باشند. برای دریافت وابستگی‌های ناقص، مخازن سازگار و فهرست بسته‌های به‌روز هم لازم‌اند. اگر دانلود یا بررسی هش شکست خورد، از روش آفلاین استفاده کنید.

<details>
<summary><strong>تشخیص نوع بسته، وابستگی‌ها و دلیل خطاهای نصب</strong></summary>

در نسخه‌های سفارشی و Snapshot، مدیر بستهٔ واقعی را ملاک قرار دهید. اگر هر دو ابزار نصب‌اند، از مدیر اصلی فریم‌ور استفاده کنید.

<pre dir="ltr"><code>command -v apk || command -v opkg
df -h /tmp /overlay</code></pre>

برای نصب بدون اینترنت همهٔ [وابستگی‌ها](#dependencies) باید از قبل نصب باشند. ممکن است نسخه‌های قدیمی‌تر OpenWrt، ماژول‌های لازم یا پشتیبانی مناسب LuCI را نداشته باشند. از اجبار نصب یا نادیده گرفتن وابستگی‌ها خودداری کنید. اگر هیچ فایلی پیدا نشد، نام و پسوند بسته را بررسی کنید. پس از راه‌اندازی مجدد، فایل‌های <code>/tmp</code> پاک می‌شوند.

</details>

<details>
<summary><strong>پشتیبان‌گیری، انتقال از رایانه و کنترل سلامت فایل</strong></summary>

نسخهٔ سالم قبلی و یک کپی از <code>/etc/config/router_led</code> و در صورت وجود <code>/etc/router-led</code> را خارج از روتر نگه دارید. پوشهٔ دوم ممکن است اسکریپت اصلی Reset را داشته باشد. در نمونه‌های زیر، ROUTER نشانی روتر و FILE نام واقعی فایل APK یا IPK است. دستورها را روی رایانه اجرا کنید.

<pre dir="ltr"><code>scp -O root@ROUTER:/etc/config/router_led ./router_led.before
scp -O FILE root@ROUTER:/tmp/</code></pre>

برای بررسی فایل در PowerShell از <code>Get-FileHash FILE -Algorithm SHA256</code> و در لینوکس از <code>sha256sum FILE</code> استفاده کنید. مقدار را با SHA256SUMS بستهٔ کامل همان انتشار مقایسه کنید. در صورت اختلاف نصب نکنید. گزینهٔ <code>--allow-untrusted</code> برای APK خارج از مخزن امضاشدهٔ OpenWrt است. فقط از انتشار مورد اعتماد استفاده کنید.

</details>

<details>
<summary><strong>بررسی سرویس، حذف و بازگشت به نسخهٔ قبلی</strong></summary>

هر بسته شامل موتور و رابط است. تنظیمات پیش‌فرض فقط در نبود فایل تنظیمات ساخته می‌شوند. پس از ارتقا، اجرای سرویس، پروفایل‌ها و رفتار دکمه را بررسی کنید.

<pre dir="ltr"><code>/etc/init.d/router_led status
ubus call router-led status
logread | grep -i router-led</code></pre>

اگر چراغ کار نمی‌کند، در بخش hardware وضعیت safe_mode و write_failed را بررسی کنید. برای حذف، فقط فرمان مربوط به مدیر بستهٔ خودتان را اجرا کنید.

<pre dir="ltr"><code>apk del luci-app-router-led-control</code></pre>
<pre dir="ltr"><code>opkg remove luci-app-router-led-control</code></pre>

قبل از حذف پشتیبان بگیرید. تنظیمات برای نصب دوباره نگه داشته می‌شوند. برای بازگشت، بستهٔ سالم و سازگار قبلی را نصب کنید و اگر لازم شد تنظیمات همان نسخه را طبق [روش بازیابی](#restore) برگردانید. بعد از تعویض فریم‌ور، بستهٔ مناسب مدیر جدید را نصب کنید. پسوند فایل را عوض نکنید.

</details>
</div>

<a id="english"></a>

## English

**Availability** — No public installer has been released yet. APK installation has been checked on Google WiFi (Gale). The experimental IPK still needs a real installation test on OpenWrt 24.10.

### Offline installation or upgrade

1. After publication, download the matching package from **Releases → Assets**. Back up settings before upgrading. Leave the existing installation in place.
2. Verify the checksum, then copy the original file to `/tmp` on the router using SCP or WinSCP. Keep exactly one file matching the command there.
3. Connect over SSH and run **one** line on the router.

**OpenWrt 25.12 and newer using apk · APK**

```sh
apk add --no-network --allow-untrusted /tmp/luci-app-router-led-control-*.apk
```

**OpenWrt 24.10 and compatible older builds using opkg · IPK**

```sh
opkg install /tmp/luci-app-router-led-control_*.ipk
```

Open **Services → Rangin Kaman** in LuCI. Sign out and back in if the menu is missing.

### Online installation or upgrade

After publication, open **INSTALL-ONLINE.txt** from the trusted release. Copy just the line for your package manager into the router’s SSH session. It downloads that exact package over HTTPS, verifies its SHA-256 digest and installs only on a match. No manual transfer is needed.

The router needs GitHub access, curl, trusted CA certificates and sha256sum. Missing dependencies require matching repositories and updated package lists. Use the offline instructions if downloads fail.

<details>
<summary>Package selection, backup and troubleshooting</summary>

On custom firmware or snapshots, check `command -v apk || command -v opkg`. If both exist, follow the firmware’s native manager. Older builds may lack required LuCI or ucode support. Check free space with `df -h /tmp /overlay`. Temporary files disappear after a reboot. Never force missing dependencies or rename an APK to IPK.

Keep a working package, `/etc/config/router_led` and any `/etc/router-led` directory off the router. The latter may hold the original Reset script. Replace ROUTER and FILE with the router address and package filename. Run on the computer.

```sh
scp -O root@ROUTER:/etc/config/router_led ./router_led.before
scp -O FILE root@ROUTER:/tmp/
```

Compare `Get-FileHash FILE -Algorithm SHA256` in PowerShell or `sha256sum FILE` on Linux with SHA256SUMS from the trusted bundle. Stop on mismatch. The APK is outside OpenWrt’s signed feed, hence `--allow-untrusted`.

Both packages contain the service and LuCI. Defaults are created only if configuration is missing. Check profiles, button behavior and service health after upgrading. Inspect `hardware.safe_mode` and `hardware.write_failed` if lighting fails.

```sh
/etc/init.d/router_led status
ubus call router-led status
logread | grep -i router-led
```

To remove the app, back up first and run only the command for your platform. Settings are retained for reinstallation.

```sh
apk del luci-app-router-led-control
```

```sh
opkg remove luci-app-router-led-control
```

To roll back, remove the app, install the previous compatible package and restore its matching settings if needed. After a firmware change, select the package for the new manager.

</details>

<a id="dependencies"></a>

### Dependencies · وابستگی‌های نصب آفلاین

`curl`, `libc`, `luci-base`, `rpcd`, `ucode`, `ucode-mod-fs`, `ucode-mod-log`, `ucode-mod-math`, `ucode-mod-ubus`, `ucode-mod-uci`, `ucode-mod-uloop`

<a id="restore"></a>

<details>
<summary>بازیابی تنظیمات · Restore settings</summary>

ابتدا تنظیمات فعلی را جداگانه ذخیره کنید. پشتیبان سازگار همین روتر را از رایانه بفرستید. پس از موفقیت انتقال، دستورهای دوم را روی روتر اجرا کنید.

Save current settings separately. Upload a compatible backup from this device using your computer. Only after a successful transfer, run the second block on the router.

```sh
scp -O ./router_led.before root@ROUTER:/tmp/router_led
```

```sh
test -s /tmp/router_led &&
uci -c /tmp show router_led >/dev/null &&
cp /tmp/router_led /etc/config/router_led &&
/etc/init.d/router_led restart
```

</details>
