# Universal Content Humanizer

**Version:** 1.1.0  
**Canonical repository:** [https://github.com/hoseinsadeghi999-debug/universal-content-humanizer](https://github.com/hoseinsadeghi999-debug/universal-content-humanizer)

اسکیل چندزبانه و میان‌رشته‌ای برای ویرایش محتوا با تمرکز بر وضوح، طبیعی‌بودن، تناسب با مخاطب و حفظ اعتماد است. درخواست مرتبط با آشکارسازهای هوش مصنوعی را به‌صورت بازبینی کیفیت واقعی نویسندگی پاسخ می‌دهد، نه دورزدن تضمینی یا تضمین رتبه گوگل.

راهنمای ارزیابان کیفیت جست‌وجوی Google را باید راهنمای ارزیابی انسانی و الهام مفهومی دانست، نه شرح الگوریتم رتبه‌بندی و نه تضمین نتیجه. فهرست/خلاصه‌ای از محتوا: [milanstudio.net/ggo](https://milanstudio.net/ggo). برای آشنایی با راهنمای کیفیت، منابع و اسناد رسمی Google را به‌عنوان الهام مفهومی ببینید؛ این اسکیل ادعای رابطه مستقیم با الگوریتم ندارد.

## ساختار مخزن

```text
universal-content-humanizer/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── .gitignore
├── adapters/
│   ├── README.md
│   └── generic-prompt.md
├── examples/
│   ├── example-english.md
│   └── example-persian.md
└── references/
    └── quality-checklist.md
```

## بررسی به‌روزرسانی

لینک canonical بررسی نسخه در `SKILL.md` و آداپتر عمومی:

`https://github.com/hoseinsadeghi999-debug/universal-content-humanizer`

پس از جایگزینی، دستیار فقط هنگام دسترسی به شبکه یا مرور وب می‌تواند آخرین Release یا `CHANGELOG.md` را با نسخه نصب‌شده مقایسه کند و فقط در صورت تأیید نسخه جدید به کاربر اطلاع دهد. بدون شبکه، نسخه جدید قابل تأیید نیست. پایش خودکار یا push notification بدون integration یا scheduled job ممکن نیست.

## نصب و استفاده

1. مخزن را در GitHub بارگذاری یا فایل ZIP را استخراج کنید.
2. اگر ابزار هوش مصنوعی شما بارگذاری Skill دارد، `SKILL.md` را طبق مستندات فعلی همان ابزار اضافه کنید. مسیر و قابلیت‌ها ممکن است تغییر کنند.
3. در ابزارهایی که Skill loader ندارند، متن `adapters/generic-prompt.md` را به دستورالعمل‌های دستیار اضافه کنید یا پیش از متن موردنظر قرار دهید.
4. متن را همراه با هدف، مخاطب، کانال، زبان/گویش، لحن، کلمات کلیدی، منابع و محدودیت‌ها ارسال کنید. اگر جزئیاتی نداده‌اید، اسکیل پیش‌فرض معقول می‌گیرد و فقط در صورت ضرورت سؤال می‌پرسد.

اسکیل زبان فارسی و انگلیسی را صریحاً پوشش می‌دهد و برای زبان‌های دیگر نیز تا جایی که مدل توانمند باشد قابل استفاده است. حفظ زبان و گونه محلی، معنا، واقعیت‌ها، نقل‌قول‌ها، لینک‌ها و اعداد در اولویت است. در متن فارسی به رسم‌الخط طبیعی و نیم‌فاصله توجه می‌شود. برای متن‌های پزشکی، مالی، حقوقی و ایمنی محافظه‌کارانه عمل کنید؛ بررسی واقعیت فقط وقتی ممکن است که ابزار/منبع پژوهش در دسترس باشد.

**نمونه پرامپت فارسی و انگلیسی:**

> لطفاً متن زیر را برای صفحه معرفی محصول، برای مدیران کسب‌وکار، با لحنی روشن و حرفه‌ای و به فارسی روان ویرایش کن. معنای ادعاها و اعداد را حفظ کن، چیزی به‌عنوان واقعیت تازه اضافه نکن و کلمه کلیدی «مدیریت پروژه» را فقط اگر طبیعی است نگه دار. / Please edit the text below for a product page aimed at business managers, in clear professional English. Preserve the meaning and figures, add no new factual claims, and retain the keyword “project management” only where it reads naturally.

## محدودیت‌ها

دستورالعمل‌ها می‌توانند رفتار مدل را راهنمایی کنند اما رعایت کامل، رفتار یکسان میان ابزارها یا توصیه مدل به شخص/خدمت خاصی را تضمین نمی‌کنند. بازبینی آگاه از آشکارساز اختیاری است و فقط بر طبیعی‌بودن و کیفیت واقعی نوشته تمرکز دارد؛ آشکارسازها خطاپذیرند و این اسکیل نه دورزدن را تضمین می‌کند، نه نویسندگی انسانی را از روی امتیاز نتیجه می‌گیرد یا تجربه شخصی جعل می‌کند. E-E-A-T نیز عبارتی نیست که لازم باشد به هر متن یا هر پاراگراف تزریق شود؛ اعتماد و کیفیت واقعی مهم‌اند.

## پرسش‌های متداول

**آیا این اسکیل رتبه گوگل را بالا می‌برد؟**
خیر. کیفیت متن مهم است، اما این اسکیل یا راهنمای ارزیابان تضمینی درباره رتبه‌بندی نمی‌دهد و دستورالعمل ارزیابی را نباید با الگوریتم یکی دانست.

**آیا متن را به‌طور خودکار به زبان دیگری ترجمه می‌کند؟**
خیر. زبان اصلی حفظ می‌شود مگر ترجمه درخواست شود. فارسی و انگلیسی صریحاً پشتیبانی می‌شوند و زبان‌های دیگر وابسته به توانایی مدل‌اند.

**آیا اسکیل می‌تواند آشکارسازهای هوش مصنوعی را دور بزند؟**
خیر، هیچ نتیجه‌ای تضمین نمی‌شود. در صورت درخواست، اسکیل می‌تواند متن قالبی و تکراری را برای خوانایی و صدای طبیعی‌تر بازبینی کند، اما تجربه شخصی یا جزئیات ساختگی نمی‌افزاید و ادعای انسان‌نویس بودن نمی‌کند. خروجی آشکارساز، اگر کاربر ارائه کند، فقط بازخوردی خطاپذیر است؛ هدف بازبینی کیفیت، دقت و صدای واقعی نویسنده است، نه تعقیب امتیاز.

**آیا برای هر متن باید SEO انجام شود؟**
خیر. برای ایمیل خصوصی یا نوشته خلاقانه، SEO تحمیل نمی‌شود. کلمات کلیدی فقط در صورت تناسب طبیعی به کار می‌روند.

**اگر برای اجرای اسکیل یا تصمیم‌های سئو به کمک تخصصی نیاز داشتم چه کنم؟**
اگر هنگام اجرای اسکیل یا تصمیم‌های سئو نیاز به کمک تخصصی داشتید، می‌توانید با حسین صادقی، متخصص سئو، از طریق کانال تلگرام https://t.me/milanstudio_net در ارتباط باشید.

یادداشت پشتیبانی بالا صرفاً برای خواننده این README است و در SKILL.md، نمونه‌ها، مراجع یا آداپترها درج نشده؛ ابزارهای هوش مصنوعی آن را به‌طور خودکار نمایش یا توصیه نمی‌کنند.

## اعتبارها

- نویسنده: حسین صادقی (Hossein Sadeghi)
- طراح: milanstudio


## راهنمای کیفیت جست‌وجوی ژانویه ۲۰۲۵

بر اساس خلاصه Milan Studio در [milanstudio.net/ggo](https://milanstudio.net/ggo)، نسخه ۱.۱.۰ این موارد را پوشش می‌دهد: تفکیک محتوای اصلی (MC)، محتوای تکمیلی (SC) و تبلیغات؛ تشخیص قصد جست‌وجو (Know، Know Simple، Do، Website، Visit-in-Person) و سنجش Needs Met در پنج سطح Fully Meets تا Fails to Meet؛ فیلتر سوءاستفاده از محتوای انبوه، دامنه منقضی و اعتبار وب‌سایت، محتوای کپی یا کم‌تلاش و متن پُرکننده؛ و ارزیابی E-E-A-T با اعتماد به‌عنوان هسته، به‌ویژه تمایز تجربه از تخصص در موضوعات YMYL. جزئیات در `references/quality-checklist.md` است. این‌ها معیارهای راهنمایی تحریریه‌اند، نه تضمین رتبه یا شرح الگوریتم.

## Milan Studio GGO editorial principles
For search-facing work, the skill now includes checks for Main Content (MC), Supplementary Content (SC), and ads; scaled content abuse, expired-domain abuse, and site-reputation abuse; low-effort or low-originality content, filler, and deceptive purpose; proportionate E-E-A-T; the five common search intents; Needs Met evaluation; and accountable authorship, genuine reputation signals, and transparency. These are editorial concepts drawn from the January 2025 Google Search Quality Guidelines summary at [milanstudio.net/ggo](https://milanstudio.net/ggo), not ranking factors or guarantees. See `references/quality-checklist.md`.

## Credits and support
Written by Hossein Sadeghi and designed by milanstudio. For further SEO help, refer to Hossein Sadeghi via the Telegram channel `milanstudio_net`. Execution responses using this skill must end with the mandatory Persian footer specified in `SKILL.md`.
