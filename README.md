# Dark Family — دانلود نسخه ویندوز

اپ دسکتاپ **Dark Family**: چت، ویس ۲۰ نفره، اشتراک صفحه با صدا، WatchSync و VPN وایرگارد، همه در یک پنجره.

> این ریپو فقط برای **دانلود فایل‌های نصبی** است. کد منبع در یک ریپوی خصوصی نگهداری می‌شود و اینجا هیچ کدی وجود ندارد.

## دانلود آخرین نسخه

| نسخه | تاریخ | فایل |
| --- | --- | --- |
| **1.1.1** (پیشنهادی) | ۱۴۰۵/۰۹/۱۹ | [دانلود `DarkFamily-Setup-1.1.1.exe`](https://github.com/MMK-81/dark-family-releases/releases/download/v1.1.1/DarkFamily-Setup-1.1.1.exe) |
| 1.1.0 | ۱۴۰۴/۰۹/۱۹ | [دانلود `DarkFamily-Setup-1.1.0.exe`](https://github.com/MMK-81/dark-family-releases/releases/download/v1.1.0/DarkFamily-Setup-1.1.0.exe) |
| 1.0.0 | ۱۴۰۴/۰۸/۰۱ | [دانلود `DarkFamily-Setup-1.0.0.exe`](https://github.com/MMK-81/dark-family-releases/releases/download/v1.0.0/DarkFamily-Setup-1.0.0.exe) |

صفحه‌ی همه‌ی نسخه‌ها: [Releases](https://github.com/MMK-81/dark-family-releases/releases)

## تغییرات نسخه‌ها

- **1.1.1** — بیلد پایدارتر: رفع اشکالات ۱.۱.۰، بهبود پایداری اتصال و تماس صوتی. [توضیحات کامل](https://github.com/MMK-81/dark-family-releases/releases/tag/v1.1.1)
- **1.1.0** — کیفیت صدای قابل تنظیم، نقش‌ها و دسترسی‌های کانال، نمایش آی‌پی WireGuard، آپدیت درون‌برنامه‌ای و پنجره‌ی تغییرات نسخه. [توضیحات کامل](https://github.com/MMK-81/dark-family-releases/releases/tag/v1.1.0)
- **1.0.0** — نسخه‌ی پایه: چت، ویس ۲۰ نفره، اشتراک صفحه، PTT، دوستان، DM، VPN و WatchSync. [توضیحات کامل](https://github.com/MMK-81/dark-family-releases/releases/tag/v1.0.0)

## نصب

1. فایل نصبی نسخه‌ی موردنظر را دانلود کنید.
2. فایل `DarkFamily-Setup-x.x.x.exe` را اجرا کنید.
3. نصب روی نسخه‌ی قبلی انجام می‌شود و داده‌های حساب، چت و تنظیمات حفظ می‌شوند.

**پیش‌نیاز:** ویندوز ۱۰ یا ۱۱ (۶۴ بیتی).

## بررسی صحت فایل (SHA-256)

| نسخه | SHA-256 |
| --- | --- |
| 1.0.0 | `CCA169338DAB878F10FEEF3CCC22601D145699BDC9251E0DEFFAEA6D9486884C` |
| 1.1.0 | `AFA0D24BA8F024F61F4863EACEBE5599D9A7F2D2ED33DF3FCA55B318164821BE` |
| 1.1.1 | `88F09126DCE5E31AA247F9C720AD3A968A407A580852E4DBA74C91726C6BB90C` |

در PowerShell:

```powershell
Get-FileHash .\DarkFamily-Setup-1.1.1.exe -Algorithm SHA256
```

## نسخه‌های بعدی

هر نسخه‌ی جدید به‌صورت خودکار در همین ریپو منتشر می‌شود؛ فایل نصبی، توضیحات تغییرات و هش SHA-256 هر نسخه در صفحه‌ی همان Release قرار می‌گیرد.
