# ZCode RTL Fixer (فارسی/انگلیسی)

اصلاح به‌هم‌ریختگی متن‌های مخلوط **فارسی/انگلیسی** در چت‌باکس **ZCode Desktop**:

- راست‌چین خودکار پاراگراف‌ها (first-strong، پاراگراف به پاراگراف — انگلیسی چپ‌چین می‌ماند)
- فونت فارسی خوش‌خوان (پیش‌فرض: Vazirmatn) فقط روی متن‌های دارای حروف فارسی
- جداول و بولت/شمارهٔ لیست‌های فارسی راست‌چین
- بلاک‌های کد، ترمینال و ادیتور **دست‌نخورده** می‌مانند
- Streaming-safe: با MutationObserver، بدون کندی حین تولید متن

Fixes mixed Persian/English (bidi) rendering in the ZCode Desktop chat box with automatic RTL paragraphs, a Persian font, RTL tables and list markers. Code blocks stay untouched.

---

## نصب (از طریق مارکت‌پلیس ZCode)

۱. در ZCode: **Plugin Marketplace → Add → Add Plugin Marketplace** و آدرس این ریپو را بچسبانید:
   `https://github.com/sajjadyousefnia/zcode-rtl-fixer`
۲. از **Personal → zcode-rtl-fixer** پلاگین را **Install** کنید.
۳. در یک تسک جدید دستور `/rtl:install` را اجرا کنید — پلاگین AppImage زکد را استخراج و پچ می‌کند.
۴. زکد را ببندید و از لانچر **ZCode RTL** (منوی اپلیکیشن‌ها یا `~/.local/bin/zcode-rtl`) اجرا کنید.

> فقط بار اول استخراج طول می‌کشد (~۳۰–۶۰ ثانیه)؛ پچ‌های بعدی چندثانیه‌ای هستند.

## دستورها

| دستور | کار |
|---|---|
| `/rtl:install` | نصب/اعمال مجدد پچ (بعد از هر آپدیت زکد دوباره اجرا کنید) |
| `/rtl:status` | وضعیت نصب و تنظیمات |
| `/rtl:font` | نصب فونت فارسی (پیش‌فرض Vazirmatn از GitHub) و تنظیم آن |
| `/rtl:settings` | تغییر تنظیمات (`enabled`, `fontFamily`, `fontSizeScale`, `fixTables`, `fixLists`, …) |
| `/rtl:uninstall` | حذف پچ و بازگردانی زکد اصلی |

## چطور کار می‌کند؟

- AppImage زکد **دست‌نخورده** می‌ماند؛ یک نسخهٔ استخراج‌شده در `~/.local/share/zcode-rtl-fixer/app` ساخته و `app.asar` آن پچ می‌شود (تزریق یک بوت‌استرپ سبک به `out/renderer/index.html`).
- نسخهٔ اصلی همیشه به‌عنوان `app.asar.orig` نگه داشته می‌شود؛ پچ idempotent است و `--uninstall` همه‌چیز را برمی‌گرداند.
- با تنظیم `mainLauncher: true` لانچر اصلی «ZCode» هم به نسخهٔ پچ‌شده pointer می‌شود (نسخهٔ اصلی فایل دسکتاپ در `zcode.desktop.bak-rtl` ذخیره و با `--uninstall` برگردانده می‌شود).
- انجین با CSS (`unicode-bidi: plaintext`) جهت هر پاراگراف را بر اساس اولین حرفِ قوی تعیین می‌کند — بدون دست‌کاری محتوای چت.
- تنظیمات در `~/.zcode/rtl-fixer/settings.json` است و هنگام پچ داخل بوت‌استرپ bake می‌شود (هر تغییر تنظیمات = یک re-patch چندثانیه‌ای).

## توسعه

```bash
node plugins/zcode-rtl-fixer/tests/run-tests.mjs   # ۲۳ تست unit (بدون وابستگی)
node plugins/zcode-rtl-fixer/scripts/patch-zcode.mjs --status
```

- پچر/انجین/کتابخانهٔ asar همه با Node خالص و بدون هیچ وابستگی خارجی نوشته شده‌اند.
- پلاگین در مارکت‌پلیس محلی dev هم قابل استفاده است: `plugins/` را به‌عنوان Market ریشه اضافه کنید.

## License

MIT — see [LICENSE](LICENSE).
