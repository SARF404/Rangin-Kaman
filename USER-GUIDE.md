# 🌈 رنگین‌کمان · Rangin Kaman

[معرفی پروژه · Project overview](README.md)

<div dir="rtl" lang="fa">

## راهنمای کار با رنگین‌کمان

در پنل LuCI روتر، از منوی **Services** وارد **Rangin Kaman** شوید. باز کردن زبانه‌ها حالت چراغ را تغییر نمی‌دهد. برای اولین آزمایش، از بخش **دستی** شروع کنید. اگر تنظیمات فعلی مهم‌اند، ابتدا در **خانه** از آن‌ها پشتیبان بگیرید.

### ۱ · خانه

در وضعیت زنده، حالت فعال و عامل کنترل چراغ را بخوانید. اگر نور با انتظار شما فرق دارد، ببینید پیش‌نمایش موقت، قانون هوشمند یا محدودیت روشنایی فعال است یا خیر. در کنترل سریع می‌توانید حالت را عوض کنید یا پخش را کنترل کنید.

**کم‌نور کردن شبانه**

1. ساعت روتر را بررسی کنید. برنامهٔ هفتگی با همین ساعت کار می‌کند.
2. روزها را انتخاب کنید و یک بازهٔ فعال از ۲۳:۰۰ تا ۰۷:۰۰ با سقف روشنایی ۲۰٪ بسازید. **ذخیره و اعمال** را بزنید.
3. در این بازه نور ۶۰٪ به ۲۰٪ محدود می‌شود و نور ۱۰٪ همان ۱۰٪ می‌ماند. اگر چند بازه هم‌پوشانی دارند، کمترین سقف اعمال می‌شود. سقف صفر چراغ را خاموش می‌کند و زمان شروع و پایان یکسان یک روز کامل را پوشش می‌دهد.

برای یک بار خاموشی، **خاموشی پس از** را انتخاب کنید، مدت را به دقیقه وارد کنید و **تنظیم تایمر** را بزنید. پیش از موعد با **لغو تایمر** آن را متوقف کنید. برای برداشتن سقف موقت از **حذف سقف موقت** استفاده کنید. برنامهٔ هفتگی را جداگانه ویرایش کنید.

### ۲ · دستی

1. رنگ آبی، افکت **تنفسی** و روشنایی ۳۰٪ را انتخاب کنید. برای تنفس آرام‌تر، زمان چرخه را افزایش دهید.
2. **امتحان روی LED (۱۵ ثانیه)** را بزنید. نور روی خود روتر تغییر می‌کند و تنظیم ذخیره نمی‌شود. برای پایان زودتر، **توقف پیش‌نمایش** را بزنید.
3. با **ذخیره به‌عنوان پروفایل** نامی مثل «شب» به این ترکیب بدهید. **اجرا** تنظیمات فعلی را ذخیره می‌کند و کنترل چراغ را به حالت دستی می‌سپارد.

برای ساخت توالی، دو گام آبی و بنفش بسازید. رنگ، روشنایی و مدت هر گام را تعیین کنید و برای گذار نرم، محو شدن را انتخاب کنید. ترتیب گام‌ها را بررسی کنید و پخش یک‌باره یا تکرار را انتخاب کنید. توالی می‌تواند ۲ تا ۳۲ گام داشته باشد.

### ۳ · هوشمند

**نمونهٔ هشدار اینترنت و پینگ**

1. با **پروفایل جدید** یک مجموعهٔ مستقل بسازید. برای وضعیت عادی، نور پیش‌فرض را سبز ثابت بگذارید.
2. **قانون جدید** را بزنید. شرط قطع اینترنت و نور قرمز چشمک‌زن را انتخاب کنید. قانون را فعال و ذخیره کنید.
3. قانون دوم را با اولویت پایین‌تر بسازید. با «و» (AND) دو شرط وصل بودن اینترنت و پینگ بالاتر از ۱۵۰ میلی‌ثانیه را ترکیب کنید. نور نارنجی تنفسی را انتخاب کنید. این عدد نمونه است و می‌توانید آن را با تأخیر معمول اتصال خود تنظیم کنید.
4. با **آزمایش** نتیجهٔ شرط را بخوانید. اگر هشدار هم‌پوشانی دیدید، اولویت‌ها و مرزها را بازبینی کنید. پروفایل را فعال کنید و در خانه بررسی کنید که حالت **هوشمند** فعال است.

اگر هیچ قانونی برقرار نباشد، نور پیش‌فرض نمایش داده می‌شود. پینگ بی‌پاسخ مقدار نامشخص دارد و صفر محسوب نمی‌شود. برای جلوگیری از تغییر مکرر نور نزدیک مرز، آستانهٔ خروج را پایین‌تر از آستانهٔ ورود بگذارید یا حداقل زمان نمایش را افزایش دهید.

### ۴ · ترکیبی

1. در گام دستی، نور پایه را تنظیم کنید. مثلاً همان آبی تنفسی را برگزینید.
2. در گام هوشمند، پروفایل هشدار را انتخاب کنید. برای نمایش هنگام رخداد، قانون قطع اینترنت را انتخاب کنید. برای نمایش دوره‌ای، فاصله را پنج دقیقه و مدت نمایش را پنج ثانیه بگذارید. برای نمایش با دکمه، در میانبرها یک الگو به نمایش هوشمند اختصاص دهید.
3. برای نمایش دوره‌ای یا دکمه‌ای، وضعیت اینترنت، VPN و پینگ یا نور عادی پروفایل هوشمند را انتخاب کنید. اگر نمایش خودکار نمی‌خواهید، زمان‌بندی دوره‌ای را خاموش نگه دارید.
4. در **شبیه‌ساز و آزمایش** ورودی‌ها را تغییر دهید و **شبیه‌سازی** را بزنید. برای دیدن نتیجه روی دستگاه، **آزمایش موقت روی LED** را انتخاب کنید. در گام آخر با **ذخیره** پروفایل را نگه دارید یا با **اجرا و ترکیب** آن را به کار بیندازید.

پس از پایان نمایش کوتاه باید نور پایه برگردد، مگر اینکه هشدار دیگری فعال باشد. اگر نمایش دوره‌ای را نمی‌بینید، برنامه‌ها و ساعات سکوت را بررسی کنید.

### ۵ · میانبرها

**با فعال شدن میانبرها، رفتار معمول راه‌اندازی مجدد با فشار کوتاه جای خود را به الگوهای شما می‌دهد.** اگر بازنشانی کارخانه فعال است، نگه‌داشتن طولانی دکمه می‌تواند تنظیمات روتر را پاک کند. پیش از تعریف فشار طولانی، بازهٔ رزروشده را بررسی کنید. هنگام کالیبراسیون هر فشار را کمتر از سه ثانیه نگه دارید.

1. **پروفایل جدید** بسازید و **ساخت میانبر جدید** را بزنید. برای اولین تمرین، دو کلیک و عملیات نمایش وضعیت WAN را انتخاب کنید.
2. میانبر را ذخیره کنید، پروفایل را فعال کنید و مطمئن شوید میانبرها روشن‌اند. دو بار کوتاه فشار دهید و تا پایان مهلت تشخیص کلیک صبر کنید.
3. اگر دو کلیک جدا تشخیص داده شدند، فاصلهٔ مجاز کلیک‌ها را بیشتر کنید یا کالیبراسیون را اجرا کنید. در **سلامت دکمه** ابتدا بررسی را اجرا کنید. **ترمیم** تنظیمات ذخیره‌شدهٔ دکمه را دوباره اعمال می‌کند.

برای کلیک می‌توانید یک تا شش ضربه، برای نگه‌داشتن تا پنج بازهٔ زمانی و برای الگوی ترکیبی تا شش فشار کوتاه یا بلند تعریف کنید. ترتیب فشارها مهم است. برای آزمایش از عملیاتی مثل خاموش کردن وای‌فای یا راه‌اندازی مجدد روتر استفاده نکنید، چون ممکن است دسترسی به پنل قطع شود.

بازخورد فرمان را از نور وضعیت شبکه جدا بخوانید. چشمک سفید یعنی دریافت فرمان، آبی تنفسی یعنی در حال اجرا، سبز یعنی موفقیت، قرمز چشمک‌زن یعنی خطا و بنفش تنفسی یعنی درخواست تأیید.

</div>

## English user guide

In LuCI, open **Services → Rangin Kaman**. Switching tabs leaves the current lighting mode in place. For a first test, start with **Manual**. To keep a copy of your current settings, back them up in **Home** first.

### 1 · Home

Check the live display for the active mode and what currently controls the LED. If the light looks unexpected, check for a temporary preview, a matching rule or a brightness cap. Use **Quick controls** to change modes or control playback.

**Dim the light overnight**

1. Check the router clock. Weekly schedules use the router’s local time.
2. Choose the days, enable a window from 23:00 to 07:00 and set a 20% brightness cap. Select **Save and apply**.
3. During that window, a 60% light drops to 20% and a 10% light stays at 10%. The lowest overlapping cap wins. A 0% cap turns the LED off. Equal start and end times cover a full day.

For a one-time shutoff, select **Turn off after**, enter the delay in minutes and choose **Set timer**. Use **Cancel timer** before it expires. **Remove cap** clears a temporary cap. Edit weekly limits separately in the schedule.

### 2 · Manual

1. Choose blue, **Breathing** and 30% brightness. Increase the cycle duration for slower breathing.
2. Select **Try on LED (15 s)**. This changes the physical light temporarily without saving. Choose **Stop preview** to end the test early.
3. Use **Save as profile** to name the combination “Night”. **Start** saves the current settings and switches the LED to Manual mode.

To make a sequence, add a blue step and a purple step. Set each step’s color, brightness and duration. Choose a fade for a smooth transition. Check the order and choose one pass or a loop. A sequence supports 2–32 steps.

### 3 · Smart

**Build an internet and latency alert**

1. Select **New profile** to keep the rules together. Set the default light to steady green for normal conditions.
2. Choose **New rule**. Set the condition to internet disconnected and the light to flashing red. Enable and save the rule.
3. Add a lower-priority rule. Use AND to require both an internet connection and ping above 150 ms. Select amber breathing. Adjust this example threshold to suit your usual latency.
4. Select **Test** and read whether the condition matches. If you see an overlap warning, check priorities and range boundaries. Activate the profile and confirm in Home that **Smart** mode is running.

The default light appears when no rule matches. A ping timeout counts as unknown and never as zero. If the light keeps switching near the threshold, set a lower exit threshold or increase the minimum display time.

### 4 · Hybrid

1. In the Manual step, set the baseline light, such as the blue breathing effect.
2. In the Smart step, select your alert profile. For an event alert, choose the internet outage rule. For a periodic display, try a five-minute interval and a five-second duration. For an on-demand display, assign a gesture to Smart view in Shortcuts.
3. For scheduled or button views, choose internet, VPN and ping status or the normal light from the Smart profile. Leave periodic display disabled if you only want to request a view yourself.
4. Open **Simulator and preview**, change the inputs and choose **Simulate**. Select **Temporary LED preview** to see the result on the device. In the final step, choose **Save** to keep the profile or **Run and combine** to start it.

After a timed view, the baseline should return unless another alert is active. If a scheduled view fails to appear, check schedules and quiet hours.

### 5 · Shortcuts

**Enabling shortcuts replaces the usual short-press reboot with your assigned gestures.** If factory reset is enabled, holding the button too long can erase the router settings. Check the reserved reset interval before configuring holds. During calibration, keep each hold under three seconds.

1. Create a **New profile** and select **New shortcut**. For a first test, assign two clicks to showing WAN status.
2. Save the shortcut, activate its profile and make sure shortcuts are enabled. Tap twice and wait for the click recognition window to close.
3. If the taps register separately, increase the allowed gap or run calibration. Under **Button health**, run the check first. **Repair** reapplies the saved button settings.

Use one to six taps for a click gesture, up to five duration bands for holds, or up to six ordered taps and holds for a combo. Avoid testing with Wi-Fi shutdown or reboot actions because they can disconnect you from LuCI.

Read command feedback separately from the network status display. A white flash acknowledges a command, breathing blue means it is running, green means success, flashing red signals an error and breathing purple asks for confirmation.
