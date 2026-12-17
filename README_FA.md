<div dir="rtl">

# مجموعه مهارت‌های وردپرس برای ایجنت‌های هوش مصنوعی (WP Agent Skills)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![WordPress: 6.0+](https://img.shields.io/badge/WordPress-6.0%2B-21759B.svg)](https://wordpress.org/)
[![Elementor: 4.x / 3.x](https://img.shields.io/badge/Elementor-4.x%20%7C%203.x-92003B.svg)](https://elementor.com/)
[![WooCommerce: HPOS](https://img.shields.io/badge/WooCommerce-HPOS%20Ready-96588A.svg)](https://woocommerce.com/)
[![RTL & LTR Support](https://img.shields.io/badge/Layout-RTL%20%26%20LTR-success.svg)](#)

[English](README.md) | فارسی

مجموعه‌ای استاندارد، ماژولار و آزموده‌شده در پروژه‌های واقعی از **مهارت‌های هوش مصنوعی (AI Agent Skills)** و **قوانین اجباری مهندسی** برای **وردپرس**، **المنتور (V4 Atomic و 3.x)**، **ووکامرس (HPOS)**، **نوامیرَا (Novamira)** و رابط‌های کاربری **فارسی / RTL**.

---

## قانون خط قرمز: ساختار چایلدتم‌محور (`RULES.md`)

تمامی پروژه‌هایی که از این مجموعه استفاده می‌کنند موظف به رعایت [`RULES.md`](RULES.md) و اسکیل [`wp-child-theme-architecture`](skills/wp-child-theme-architecture) هستند:
- **همه کدهای سفارشی (CSS، JS، HTML و PHP) باید بدون استثنا و به‌صورت ساختارمند داخل چایلدتم فعال** (`inc/*.php`، `assets/css/`، `assets/js/`، `template-parts/`) نوشته شوند.
- **اکیداً ممنوع:** قرار دادن CSS سفارشی روی صفحات یا ویجت‌های المنتوری یا داخل ویجت `html`.
- **اکیداً ممنوع:** باقی گذاشتن کدهای دائمی، فیچرها یا پرفورمنس داخل `wp-content/novamira-sandbox/` (سندباکس فقط برای دیباگ موقت است).
- **ممیزی و Dry-Run پیش از اعمال تغییر:** بکاپ `ZipArchive` در `wp-content/backups/`، بررسی سینتکس `php -l`، چک کردن تداخل نام توابع، `--dry-run` در تغییرات دیتابیس و تست سلامت `curl` پس از دیپلوی.
- **Fallback در خطای Fatal یا قطع MCP:** در صورت بروز خطای `500`/`503` یا قطع دسترسی MCP/REST، ایجنت بلافاصله سایت را دستی با `curl` (`/`، `/?nowprocket`، `/wp-json/`) و لاگ‌ها بررسی کرده و خطای دقیق + مسیر بازگشت (Rollback) را گزارش می‌دهد.

---

## جدول مهارت‌ها

| نام مهارت | تمرکز اصلی | محیط / دامنه | پشتیبانی فارسی/RTL |
| :--- | :--- | :--- | :---: |
| [`wp-child-theme-architecture`](skills/wp-child-theme-architecture) | **قانون اجباری** چایلدتم‌محور، ساختار ماژولار `inc/`، `filemtime()` و مهاجرت ایمن اسنیپت‌ها | همه پروژه‌های وردپرس | بومی |
| [`elementor-v4-atomic`](skills/elementor-v4-atomic) | المنتور V4 Atomic، انتشار `e-component`، کوئری ایمن `$wpdb` در `e-collection-loop` و بازتولید CSS لوکال | Elementor V4+ | بومی |
| [`novamira-wp-ops`](skills/novamira-wp-ops) | عملیات ایمن با نوامیرا (بکاپ `ZipArchive`، تست `php -l`، انتقال `base64`/ZIP به چایلدتم، منع کد دائمی در sandbox) | Novamira CLI / MCP | بومی |
| [`wp-woocommerce-rtl-perf`](skills/wp-woocommerce-rtl-perf) | ووکامرس HPOS، بررسی `IRT`/`IRR`، CSS منطقی RTL، `MutationObserver` ایزودمپوتنت و تشخیص وب‌سرور واقعی | ووکامرس / RTL / کش | بومی |
| [`elementor-template-architect`](skills/elementor-template-architect) | تولید قالب‌های JSON استاندارد و قابل درون‌ریزی برای المنتور ۴+ | آفلاین / خروجی JSON | بومی |
| [`elementor-mcp`](skills/elementor-mcp) | طراحی و ویرایش زنده صفحات وردپرس با EMCP Tools v3+ | اتصال زنده MCP | بومی |
| [`elementor-premium-addons`](skills/elementor-premium-addons) | درج سکشن‌های آماده و ویجت‌های پیشرفته Premium Addons | اتصال زنده MCP | بومی |
| [`elementor-ops`](skills/elementor-ops) | نگهداری، جستجو و جایگزینی `_elementor_data` با WP-CLI، فلاش کش و QA | WP-CLI + مرورگر | بومی |

---

## نصب و استفاده در پروژه‌ها

### در Google Antigravity
```bash
mkdir -p .gemini/skills .gemini/rules
cp -r skills/* .gemini/skills/
cp RULES.md .gemini/rules/wp-child-theme-rules.md
```

### در Claude Code / Cursor / Windsurf
```bash
mkdir -p .claude/skills
cp -r skills/* .claude/skills/
cp RULES.md AGENTS.md
```

---

## مجوز

این پروژه تحت مجوز [MIT](LICENSE) منتشر شده است.

</div>
