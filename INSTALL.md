<div dir="rtl" lang="fa">

# راهنمای نصب رنگین‌کمان

[English guide](#english)

**بستهٔ این انتشار هنوز در دسترس نیست.** پس از انتشار، فایل APK را از [انتشارهای رسمی پروژه](https://github.com/SARF404/Rangin-Kaman/releases) بگیرید. فایل ZIP سورس جای بستهٔ نصب را نمی‌گیرد.

## پیش از شروع

این راهنما برای Google WiFi (Gale) با OpenWrt، مدیریت بستهٔ <code>apk</code> و LuCI است. نصب روی Gale بررسی شده است. بررسی مرورگر و VPN هنوز کامل نیست. برچسب <code>noarch</code> سازگاری سخت‌افزار LED سایر دستگاه‌ها را تضمین نمی‌کند. روی سیستم دارای <code>opkg</code> ادامه ندهید.

با دسترسی مدیر از طریق SSH وارد روتر شوید. در همهٔ نمونه‌ها <code>ROUTER</code> را با نشانی روتر و <code>PACKAGE.apk</code> را با نام دقیق فایل جایگزین کنید. فضای خالی حافظهٔ موقت و دائمی را بررسی کنید. کنترل هم‌زمان همان LED را در برنامه‌های دیگر غیرفعال کنید.

<pre dir="ltr"><code>ssh root@ROUTER
ubus call system board
command -v apk
df -h /tmp /overlay
apk info -e luci-app-router-led-control
</code></pre>

در نصب اول ممکن است دستور آخر چیزی نشان ندهد. پیش از ارتقا، بستهٔ سالم قبلی و یک پشتیبان از تنظیمات را روی رایانه نگه دارید. اگر فایل تنظیمات وجود دارد، دستور زیر را **روی رایانه** در پوشه‌ای تازه اجرا کنید. در صورت وجود، از پوشهٔ <code>/etc/router-led</code> نیز جداگانه پشتیبان بگیرید. این پوشه ممکن است حاوی نسخهٔ اصلی اسکریپت دکمهٔ Reset باشد.

<pre dir="ltr"><code>scp -O root@ROUTER:/etc/config/router_led ./router_led.before
</code></pre>

## دریافت و نصب یا ارتقا

روی رایانه، مقدار SHA-256 را با مقدار همان فایل در اطلاعات انتشار معتبر مقایسه کنید. در صورت اختلاف یا نامشخص بودن منبع، نصب را متوقف کنید. در PowerShell از دستور اول و در لینوکس از دستور دوم استفاده کنید.

<pre dir="ltr"><code>Get-FileHash .\PACKAGE.apk -Algorithm SHA256
sha256sum PACKAGE.apk
</code></pre>

فایل را از رایانه منتقل کنید. گزینهٔ <code>-O</code> برای سرورهای بدون SFTP است. اگر نرم‌افزار شما این گزینه را نمی‌شناسد، آن را حذف کنید.

<pre dir="ltr"><code>scp -O PACKAGE.apk root@ROUTER:/tmp/
</code></pre>

روی روتر دوباره مقدار را بررسی کنید. فقط پس از تطابق، دستور دوم را برای نصب یا ارتقا اجرا کنید. گزینهٔ <code>--allow-untrusted</code> بررسی اعتماد به امضای بسته را کنار می‌گذارد. آن را فقط برای فایل محلی تأییدشده‌ای به کار ببرید که کلیدش مورد اعتماد روتر نیست.

<pre dir="ltr"><code>sha256sum /tmp/PACKAGE.apk
apk add --no-network --allow-untrusted /tmp/PACKAGE.apk
</code></pre>

نصب آفلاین به همهٔ وابستگی‌های [فهرست پایین](#dependencies) نیاز دارد. اگر بسته‌ای کم است، آن را ابتدا از مخازن معتبر متناسب با فریم‌ور نصب کنید و دوباره تلاش کنید. برای دور زدن خطا، وابستگی‌ها را نادیده نگیرید.

موتور و رابط در یک بسته‌اند. نصب فقط در نبود <code>/etc/config/router_led</code> از <code>/usr/share/router-led/router_led.default</code> تنظیمات اولیه می‌سازد. برای ارتقا نیازی به حذف قبلی نیست. ارتقا سرویس را دوباره راه‌اندازی می‌کند. پس از انتقال از نصب دستی به APK، مدیریت فایل‌ها با APK است.

## بررسی و بازیابی

<pre dir="ltr"><code>apk info -e luci-app-router-led-control
/etc/init.d/router_led status
ubus call router-led status
logread | grep -i router-led
</code></pre>

نسخهٔ فعال را از <code>version</code> بخوانید. در بخش <code>hardware</code>، مقادیر <code>safe_mode</code> و <code>write_failed</code> باید غیرفعال باشند. اگر خطایی هست، <code>errors</code> و گزارش سرویس را بررسی کنید. در LuCI به <b dir="ltr">Services → Rangin Kaman</b> بروید. اگر منو دیده نمی‌شود، خارج شوید و دوباره وارد شوید.

اگر پس از ارتقا تنظیمات مشکل دارند، ابتدا نسخهٔ فعلی را جداگانه ذخیره کنید. فقط پشتیبان سازگار همین روتر را از رایانه منتقل کنید.

<pre dir="ltr"><code>scp -O ./router_led.before root@ROUTER:/tmp/router_led
</code></pre>

روی روتر پس از انتقال موفق، تنظیمات را برگردانید و بررسی‌های بالا را تکرار کنید.

<pre dir="ltr"><code>test -s /tmp/router_led &amp;&amp;
uci -c /tmp show router_led &gt;/dev/null &amp;&amp;
cp /tmp/router_led /etc/config/router_led &amp;&amp;
/etc/init.d/router_led restart
</code></pre>

اگر خود بسته مشکل دارد، پس از تهیهٔ پشتیبان آن را حذف کنید و مراحل نصب را با بستهٔ سالم و سازگار قبلی تکرار کنید. تنظیمات قدیمی را در صورت نیاز برگردانید. فایل‌های موقت با راه‌اندازی مجدد از بین می‌روند.

## حذف

<pre dir="ltr"><code>apk del luci-app-router-led-control
</code></pre>

حذف سرویس را متوقف می‌کند تا LED آزاد شود و در صورت فعال بودن میان‌بر، برای بازگرداندن اسکریپت اصلی Reset تلاش می‌کند. فایل تنظیمات و پوشهٔ <code>/etc/router-led</code> برای نصب بعدی باقی می‌مانند. پیش از پاک‌سازی دستی، بازگشت اسکریپت اصلی را بررسی کنید. فقط برای نصب مستقیمِ بدون مالکیت APK، از پوشهٔ همان سورس <code>sh uninstall.sh</code> را اجرا کنید.

</div>

<a id="english"></a>

# Installing Rangin Kaman

**The package for this release is not available yet.** Once published, download the APK from [project releases](https://github.com/SARF404/Rangin-Kaman/releases). The source ZIP alone does not contain the installer.

## Check the router and back up settings

Installation has been checked on Google WiFi (Gale) running OpenWrt with APK and LuCI. Browser and VPN checks remain incomplete. The `noarch` label does not guarantee support for another router’s LED hardware. Stop if your firmware uses `opkg`.

Replace `ROUTER` with the router address and `PACKAGE.apk` with the exact filename throughout. Connect from your computer, check free space and identify any existing installation. Disable competing controls for the same LED.

```sh
ssh root@ROUTER
ubus call system board
command -v apk
df -h /tmp /overlay
apk info -e luci-app-router-led-control
```

The last command may return nothing on first install. Before upgrading, keep the previous working APK on your computer. If the configuration exists, run this in a fresh directory **on your computer**. Back up `/etc/router-led` separately if present. It may contain the original Reset button script.

```sh
scp -O root@ROUTER:/etc/config/router_led ./router_led.before
```

<a id="dependencies"></a>

## Dependencies · وابستگی‌ها

- `curl`, `libc`, `luci-base`, `rpcd`, `ucode`
- `ucode-mod-fs`, `ucode-mod-log`, `ucode-mod-math`, `ucode-mod-ubus`, `ucode-mod-uci`, `ucode-mod-uloop`

Offline installation requires all of these packages. Install missing dependencies from trusted repositories matching your firmware before retrying.

## Verify, install or upgrade

On your computer, use PowerShell or Linux to compare the SHA-256 digest with the trusted release checksum for the exact filename. Stop if the source is uncertain or the digest differs.

```powershell
Get-FileHash .\PACKAGE.apk -Algorithm SHA256
```

```sh
sha256sum PACKAGE.apk
```

Transfer the verified APK from your computer. The `-O` flag supports routers without SFTP. Omit it if your client does not recognize it.

```sh
scp -O PACKAGE.apk root@ROUTER:/tmp/
```

On the router, compare the digest again. Run the second command only after a match. Use `--allow-untrusted` only for a verified local file whose signing key the router does not trust. It bypasses the signature trust check.

```sh
sha256sum /tmp/PACKAGE.apk
apk add --no-network --allow-untrusted /tmp/PACKAGE.apk
```

One package installs both the service and LuCI. It creates `/etc/config/router_led` from `/usr/share/router-led/router_led.default` only if missing. Upgrade in place without uninstalling. The upgrade restarts the service. After migrating from a manual installation, use APK to manage the shared files.

## Verify operation and recover

```sh
apk info -e luci-app-router-led-control
/etc/init.d/router_led status
ubus call router-led status
logread | grep -i router-led
```

Check the running `version`. Under `hardware`, expect `safe_mode` and `write_failed` to be false. Inspect `errors` and the service log if either is true. Open **Services → Rangin Kaman** in LuCI. Sign out and back in if the menu is missing.

For configuration issues, save the current settings separately first. From your computer, upload a compatible backup from this router.

```sh
scp -O ./router_led.before root@ROUTER:/tmp/router_led
```

After a successful transfer, restore on the router and repeat the checks above.

```sh
test -s /tmp/router_led &&
uci -c /tmp show router_led >/dev/null &&
cp /tmp/router_led /etc/config/router_led &&
/etc/init.d/router_led restart
```

If the package itself fails, back up settings, remove it as below and repeat installation with the previous verified, compatible APK. Restore its matching configuration if needed. Files in `/tmp` disappear on reboot.

## Remove

```sh
apk del luci-app-router-led-control
```

Removal stops the service to release the LED and attempts to restore the original Reset script if the shortcut wrapper is active. It retains `/etc/config/router_led` and `/etc/router-led` for reinstallation. Verify the original Reset script is back before manually clearing retained files. Only for a direct installation unmanaged by APK, run `sh uninstall.sh` from its source directory.
