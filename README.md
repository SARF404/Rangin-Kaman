<div align="center">

# 🌈 رنگین‌کمان · Rangin Kaman

**کنترل نور RGB و دکمهٔ فیزیکی گوگل وای‌فای**

**RGB lighting and physical button control for Google WiFi**

Google WiFi (Gale) · OpenWrt · LuCI

[فارسی](#fa)　|　[English](#english)

[راهنمای کاربری · User guide](USER-GUIDE.md)　·　[نصب و ارتقا · Install & upgrade](INSTALL.md)　·　[تغییرات · Changelog](CHANGELOG.md)

<a href="1.jpg"><img src="1.jpg" width="100%" alt="خانهٔ رنگین‌کمان با پیش‌نمایش نور روتر، کنترل سریع و منابع سیستم · Rangin Kaman Home with live LED preview, quick controls and system resources"></a>

**نمای کلی خانه در حالت تیره** · **Home dashboard in dark mode**

</div>

<a id="fa"></a>
<div dir="rtl" lang="fa">

## یک چراغ، یک دکمه، پنج بخش

با رنگین‌کمان می‌توانید تعیین کنید چراغ روتر **چه نوری بدهد، چه زمانی تغییر کند و به چه چیزی واکنش نشان دهد**. برای دکمهٔ فیزیکی هم می‌توانید مشخص کنید هر نوع فشار چه کاری انجام دهد. همهٔ این تنظیمات در رابط فارسی و انگلیسی LuCI در دسترس‌اند.

مثلاً شب‌ها یک نور آبی ملایم و تنفسی داشته باشید. اگر اینترنت قطع شد، چراغ قرمز چشمک بزند. با دو کلیک کیفیت پینگ را ببینید و با یک الگوی دیگر پروفایل نور را عوض کنید. برای دیدن این وضعیت‌ها لازم نیست هر بار وارد صفحهٔ مدیریت روتر شوید.

**راهنمای صفحه**　[خانه](#home-fa) · [دستی](#manual-fa) · [هوشمند](#smart-fa) · [ترکیبی](#hybrid-fa) · [میانبرها](#keys-fa)

<a id="home-fa"></a>

## ۱ · خانه — مدیریت رنگین‌کمان

وقتی رنگ چراغ عوض می‌شود، از خانه شروع کنید. اینجا می‌بینید کدام حالت، قانون یا برنامهٔ زمانی در حال حاضر چراغ را کنترل می‌کند.

- **وضعیت زنده و کنترل سریع** — نمایش نور روی مدل روتر، بررسی وضعیت سرویس، تغییر حالت و کنترل پخش نور.
- **تایمر و برنامهٔ هفتگی** — یک تغییر موقت تنظیم کنید یا برای ساعت‌های مشخص در روزهای هفته سقف روشنایی بگذارید. مثلاً شب‌ها شدت نور را کم کنید.
- **تنظیمات عمومی** — رفتار نور هنگام راه‌اندازی، تنظیمات سرویس و تنظیمات مشترک حالت‌ها را مدیریت کنید.
- **نگهداری** — از تنظیمات پشتیبان بگیرید، آن‌ها را بازیابی کنید و مشخصات سخت‌افزار، خطاهای چراغ و وضعیت حالت امن را بررسی کنید.

<a id="manual-fa"></a>

## ۲ · دستی — طراحی رنگ و حرکت نور

در حالت دستی شما ظاهر چراغ را می‌سازید. می‌توانید از یک رنگ ساده شروع کنید یا چندین مرحلهٔ نور را با زمان‌بندی دلخواه کنار هم بچینید.

### رنگ ثابت

رنگ را از پالت انتخاب کنید یا مقدار دقیق RGB، HSV یا HEX را وارد کنید. روشنایی را تنظیم کنید، طیف سفید گرم تا سرد را امتحان کنید و رنگ‌های پرکاربرد را با نام دلخواه در «رنگ‌های من» نگه دارید.

### افکت‌های آماده

رنگین‌کمان، چرخهٔ رنگ، تنفسی، محو نرم، پالس، چشمک و رنگ تصادفی را امتحان کنید. بسته به افکت، سرعت، رنگ و دامنهٔ روشنایی را تغییر دهید. مثلاً حداقل روشنایی تنفس را بالاتر از صفر بگذارید تا چراغ در تاریک‌ترین لحظه هم دیده شود.

### گیمینگ

برای سبک‌های بازی و جلوه‌های طبیعت مثل باران، رعدوبرق و طوفان، پالت رنگ، سرعت و شدت را تنظیم کنید. با واکنش به پینگ یا ترافیک، تغییر کیفیت اتصال یا میزان فعالیت شبکه در حرکت نور دیده می‌شود.

### توالی نوری

یک نمایش اختصاصی با **۲ تا ۳۲ مرحله** بسازید. هر مرحله رنگ، مدت، روشنایی و نوع گذار خودش را دارد. بین رنگ‌ها مستقیم جابه‌جا شوید، آرام محو شوید یا چراغ را بین دو مرحله خاموش و روشن کنید. مرحله‌ها را کپی یا جابه‌جا کنید و توالی را یک‌بار یا به‌صورت حلقه‌ای پخش کنید.

**از طراحی تا اجرا** — نتیجه را اول در مرورگر ببینید، سپس ۱۵ ثانیه روی چراغ واقعی امتحان کنید. بعد از پیش‌نمایش، نور قبلی برمی‌گردد. طرح دلخواه را در پروفایل ذخیره کنید یا کتابخانهٔ خود را با فایل JSON جابه‌جا کنید.

<a id="smart-fa"></a>

## ۳ · هوشمند — تبدیل وضعیت روتر و شبکه به نور

در این بخش مشخص می‌کنید **چه چیزی پایش شود، چه شرطی مهم است و چراغ چه پاسخی بدهد**. می‌توانید یک پروفایل آماده انتخاب کنید یا برای شرایط شبکهٔ خودتان قانون بسازید.

### چه چیزهایی را می‌توان پایش کرد؟

- **دسترسی به اینترنت** — وضعیت اینترنت، اتصال WAN و LAN، دسترسی به دروازهٔ شبکه، پاسخ DNS و آزمون HTTP. این بررسی‌ها کمک می‌کنند قطع ارتباط محلی را از مشکل نام دامنه یا دسترسی به یک مقصد مشخص تشخیص دهید.
- **کیفیت و فعالیت شبکه** — زمان پاسخ پینگ، درصد بسته‌های ازدست‌رفته، سرعت دریافت و ارسال و وضعیت Wi-Fi در صورت فعال بودن پایش آن.
- **VPN و پروکسی** — وضعیت سرویس‌های پشتیبانی‌شده و آزمون اتصال برای پایشگرهای پیکربندی‌شده. روشن بودن سرویس و موفق بودن آزمون عبور ترافیک دو نشانهٔ جدا هستند.
- **سلامت روتر** — مصرف پردازنده و حافظه، بار سیستم، دمای گزارش‌شده توسط سخت‌افزار، مدت روشن بودن و مرحلهٔ راه‌اندازی.
- **زمان** — ساعت روز و بازه‌های زمانی برای تغییر رفتار یک قانون در طول شبانه‌روز.

### از شرط تا افکت

۱. **شرط بسازید.** مقادیر عددی را با آستانه مقایسه کنید یا وضعیت‌هایی مثل وصل و قطع را بسنجید. چند شرط را با «و»، «یا» و «نقیض» ترکیب کنید.

۲. **پاسخ نوری انتخاب کنید.** رنگ، روشنایی و افکت را به معنای مشخصی اختصاص دهید. مثلاً نور ثابت برای وضعیت عادی، پالس برای افت کیفیت و چشمک برای قطعی.

۳. **تداخل را مدیریت کنید.** برای قوانین اولویت تعیین کنید. حداقل زمان نمایش و آستانه‌های جداگانهٔ ورود و خروج کمک می‌کنند نوسان جزئی پینگ باعث پرش پی‌درپی رنگ نشود. برای زمانی که هیچ قانونی برقرار نیست هم نور پیش‌فرض بگذارید.

۴. **نتیجه را بررسی کنید.** هم‌پوشانی قوانین و فاصلهٔ میان بازه‌ها را بررسی کنید و واکنش نوری را پیش از استفاده آزمایش کنید.

**نمونهٔ یک پروفایل** — اگر اینترنت قطع است، قرمز چشمک‌زن اولویت دارد. اگر اینترنت وصل است ولی آزمون VPN شکست می‌خورد، نور بنفش نشان دهید. اگر هر دو سالم‌اند و پینگ بالا رفته، پالس نارنجی را اجرا کنید. در شرایط عادی چراغ سبز بماند. این رنگ‌ها انتخاب شما هستند.

<a id="hybrid-fa"></a>

## ۴ · ترکیبی — نور دستی با سه روش نمایش هوشمند

در حالت ترکیبی، **نور دستی پایه است**. رنگ ثابت، افکت گیمینگ یا توالی خودتان را انتخاب می‌کنید و تعیین می‌کنید اطلاعات هوشمند چه زمانی روی آن دیده شوند.

### ۱. هنگام رویداد

وقتی شرطی مثل قطع اینترنت یا افت کیفیت شبکه برقرار می‌شود، واکنش تعریف‌شده روی نور پایه اجرا می‌شود. می‌توانید هشدارهای ضروری را در اولویت بگذارید تا حتی هنگام نمایش موقت وضعیت هم دیده شوند.

### ۲. زمان‌بندی‌شده

فاصلهٔ بین نمایش‌ها و مدت هر نمایش را جداگانه تعیین کنید. مثلاً هر چند دقیقه برای ۵ ثانیه وضعیت اتصال را ببینید و سپس به افکت دستی برگردید.

### ۳. با دکمهٔ روتر

برای «نمایش وضعیت هوشمند» یک میانبر بسازید. هر زمان خواستید با دکمه وضعیت را ببینید. بازگشت به نور دستی می‌تواند پس از زمان مشخص یا با فشار دوبارهٔ دکمه انجام شود.

در نمایش زمان‌بندی‌شده و دکمه‌ای، می‌توانید بین **وضعیت اینترنت، VPN و پینگ** و **نور عادی پروفایل هوشمند** انتخاب کنید.

<a id="keys-fa"></a>

## ۵ · میانبرها — برنامه‌ریزی دکمهٔ فیزیکی روتر

با فعال کردن میانبرها، فشار کوتاه دکمه به‌جای راه‌اندازی دوبارهٔ معمول، به الگوهای تعریف‌شده اختصاص پیدا می‌کند. الگوی فشار و کاری که اجرا می‌شود جداگانه قابل تنظیم‌اند.

- **کلیک** — یک تا شش کلیک پیاپی، با فاصلهٔ قابل تنظیم بین کلیک‌ها.
- **نگه داشتن** — تا پنج بازهٔ زمانی روی خط زمان. برای نمونه نگه‌داشتن کوتاه، متوسط و بلند را به سه کار متفاوت اختصاص دهید.
- **ترکیبی** — تا شش جزء از کلیک و نگه‌داشتن را به ترتیب بچینید. «دو کلیک و سپس نگه‌داشتن» با «نگه‌داشتن و سپس دو کلیک» فرق دارد.
- **اعمال** — الگوها و فرمان‌ها را مرور کنید، زمان‌بندی را با ریتم دست خود تنظیم کنید و مجموعه را به‌عنوان پروفایل میانبر به کار بگیرید.

### دکمه چه کارهایی انجام می‌دهد؟

- **نور و پروفایل‌ها** — تغییر رنگ و روشنایی، اجرای سبک گیمینگ، انتخاب پروفایل بعدی یا قبلی و جابه‌جایی میان دستی، هوشمند و ترکیبی.
- **نمایش وضعیت** — اجرای آزمون شبکه و نمایش نتیجه با رنگ، بررسی WAN یا درخواست نمایش هوشمند در حالت ترکیبی.
- **VPN** — بررسی وضعیت، شروع، توقف یا راه‌اندازی مجدد سرویس‌های پشتیبانی‌شده‌ای که روی روتر نصب هستند.
- **شبکه و سیستم** — روشن و خاموش کردن یا راه‌اندازی مجدد Wi-Fi، اتصال دوبارهٔ WAN، راه‌اندازی مجدد DHCP و راه‌اندازی دوبارهٔ روتر با تأیید دومرحله‌ای.

**بازخورد روی چراغ** — چشمک سفید یعنی فرمان دریافت شد، آبی تنفسی یعنی در حال اجرا، سبز یعنی موفقیت، قرمز چشمک‌زن یعنی خطا و بنفش تنفسی یعنی انتظار برای تأیید. هنگام تنظیم نگه‌داشتن طولانی، بازهٔ رزروشده برای بازنشانی کارخانه را در نظر بگیرید.

## وضعیت پروژه

پایش پایداری روی Google WiFi (Gale) ادامه دارد. ارزیابی پایشگر VPN و آزمون مرورگر واقعی هنوز کامل نشده‌اند. امکانات وابسته به سخت‌افزار و سرویس‌ها ممکن است روی دستگاه‌های دیگر متفاوت باشند. فعلاً مستندات پروژه در دسترس‌اند. سورس برنامه و فایل نصب هنوز منتشر نشده‌اند.

[پیش‌نویس انتشار](RELEASE-NOTES.md) · [راهنمای مشارکت](CONTRIBUTING.md) · [گزارش محرمانهٔ مشکل امنیتی](SECURITY.md)

**بررسی خودکار** — با تغییر فایل‌ها، پیوندهای داخلی مستندات و ساختار فرم‌ها بررسی می‌شوند. پس از اضافه شدن کد، آزمون آفلاین نیز اجرا خواهد شد. آزمون روی روتر جداگانه انجام می‌شود.

برای گزارش مشکل، مدل روتر، نسخهٔ OpenWrt، نام بخش، مراحل تکرار و نتیجهٔ مورد انتظار و واقعی را بنویسید. اطلاعات خصوصی شبکه را از تصاویر و گزارش‌ها حذف کنید.

</div>

---

## English

**Rangin Kaman gives you control over both the RGB light and the physical button on Google WiFi (Gale).** Its bilingual OpenWrt LuCI interface lets you design lighting, decide which network events should change it, and assign router actions to button gestures.

Imagine a soft blue breathing light at night. An outage interrupts it with a red flash. Two taps show latency, and another gesture switches lighting profiles. Once configured, these actions work without opening LuCI.

[Home](#home) · [Manual](#manual) · [Smart](#smart) · [Hybrid](#hybrid) · [Shortcuts](#shortcuts)

## Home

When the light changes, check Home to see which mode, rule or schedule is in control.

- **Live dashboard** — Preview the light on a router model, check service health, switch modes and control playback.
- **Timers and weekly schedules** — Set a temporary action or cap brightness during selected hours on specific days, such as overnight.
- **General settings** — Configure startup lighting, service behavior and settings shared across modes.
- **Maintenance** — Back up and restore settings, inspect LED hardware and check hardware errors and safe mode.

## Manual

Design the everyday appearance of the LED in four workspaces.

| Workspace | What you can do |
| --- | --- |
| **Static colour** | Pick a color or enter RGB, HSV or HEX values. Adjust brightness, try warmer or cooler whites and name favorite colors in My Colors. |
| **Preset effects** | Try rainbow, color cycling, breathing, fading, pulses, blinking or random colors. Set effect-specific speed, color and brightness limits. A nonzero breathing minimum keeps the light visible at its dimmest point. |
| **Gaming** | Customize palettes, speed and intensity for gaming styles and nature effects such as rain, lightning and storms. Use ping or traffic to influence the animation. |
| **Light sequence** | Arrange 2–32 steps with individual colors, durations, brightness and transitions. Cut directly, fade or switch off between steps. Duplicate and reorder steps, then play once or loop. |

Preview in the browser, then try the design on the physical LED for **15 seconds**. The previous lighting returns after the preview. Save designs as profiles and move your library between setups using JSON import and export.

## Smart

Smart mode connects **a measurement, a condition and a lighting response**. Start with a ready-made profile or build rules for your own network.

### What can trigger a rule?

| Source | Available signals |
| --- | --- |
| Connectivity | Internet, WAN and LAN state, gateway reachability, DNS responses and HTTP checks. These help distinguish a local connection problem from a failed lookup or an unreachable destination. |
| Network quality | Ping latency, packet loss, upload and download rates, and optional Wi-Fi monitoring. |
| VPN and proxies | Supported service status and connectivity tests for configured monitors. A running process and a successful traffic test are separate signals. |
| Router health | CPU and memory usage, system load, available temperature readings, uptime and boot stage. |
| Time | Time of day and time windows for rules that behave differently at night. |

### How the light responds

1. **Define conditions.** Compare a reading against a threshold or check a state such as connected or disconnected. Combine conditions using AND, OR and NOT.
2. **Choose the light.** Assign a color, brightness and effect to each outcome. Use a steady light for normal operation, a pulse for degraded performance or a flash for an outage.
3. **Resolve conflicts.** Rank rules by priority and choose a fallback. Minimum display times and separate entry and exit thresholds keep the LED from flickering as latency moves around a boundary.
4. **Check the result.** Review overlapping rules and gaps between ranges, then test the lighting response.

**Example profile** — Flash red when the internet is down. Show purple if the internet works but the VPN test fails. Pulse amber if both checks pass but latency is high. Otherwise stay green. You choose the colors and the order of precedence.

## Hybrid

**Manual lighting is the baseline.** Choose a color, gaming effect or custom sequence, then decide when Smart mode can show information over it.

| Trigger | How it works |
| --- | --- |
| **1 · On an event** | A matching rule, such as an outage or degraded connectivity, triggers a lighting response. Critical alerts can take precedence even during a temporary status display. |
| **2 · Scheduled** | Set the interval and display duration independently. For example, show connectivity for five seconds every few minutes, then return to the manual effect. |
| **3 · Router button** | Assign a gesture to Smart view. Return to manual lighting automatically after a timeout or press again to switch back. |

Scheduled and button views can show **internet, VPN and ping status** or the **normal lighting of your selected Smart profile**.

## Shortcuts

Once shortcuts are enabled, the physical button’s usual short-press reboot gives way to programmable gestures. Choose the gesture independently from the action it runs.

- **Click** — Assign one to six consecutive taps and adjust the gap between them.
- **Hold** — Define up to five duration bands on a timeline. Short, medium and long holds can each perform a different action.
- **Combo** — Arrange up to six taps and holds in order. Two taps followed by a hold are distinct from a hold followed by two taps.
- **Apply** — Review assignments, calibrate timing to your tapping rhythm and activate a shortcut profile.

### What can the button control?

| Category | Examples |
| --- | --- |
| Lighting and profiles | Change color or brightness, start a gaming style, step through profiles or switch between Manual, Smart and Hybrid. |
| Status and diagnostics | Run a network test, display WAN status or request a Smart view in Hybrid mode. |
| VPN | Check, start, stop or restart a supported service installed on the router. |
| Network and system | Toggle or restart Wi-Fi, reconnect WAN, restart DHCP or reboot the router with two-step confirmation. |

**LED feedback** — A white flash acknowledges the command. Breathing blue means it is running, green signals success, flashing red signals an error and breathing purple requests confirmation. When configuring longer holds, account for the reserved factory-reset interval if enabled.

## Project status

Stability monitoring is underway on Google WiFi (Gale). VPN monitoring and real-browser validation are still pending. Hardware and service availability affect which features work on other routers. Documentation is available now. Application source and installation packages are pending.

[Release draft](RELEASE-NOTES.md#english) · [Contributing](CONTRIBUTING.md#english) · [Private security reports](SECURITY.md#english)

**Automated checks** validate local documentation links and issue form structure on changes. Offline application checks run once the source is included. Router testing is separate.

When reporting a problem, include the router model, OpenWrt version, affected section, steps to reproduce, expected behavior and actual result. Remove private network details from screenshots and logs.

[GNU General Public License v2.0 only](LICENSE)
