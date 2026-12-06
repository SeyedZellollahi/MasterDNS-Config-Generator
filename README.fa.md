
<div align="center">

<img src="assets/banner.svg" alt="MasterDNS Config Generator" width="100%" />

# MasterDNS Config Generator

**تولیدکننده حرفه‌ای کانفیگ کلاینت برای [MasterDnsVPN](https://github.com/masterking32/MasterDnsVPN)**

[![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](LICENSE)
[![Languages](https://img.shields.io/badge/Languages-FA%20%7C%20EN%20%7C%20RU-818cf8?style=flat-square)](#-زبان‌ها)
[![GitHub](https://img.shields.io/badge/GitHub-SeyedZellollahi-c084fc?style=flat-square&logo=github)](https://github.com/SeyedZellollahi)

[English](README.md) · [Русский](README.ru.md) · **فارسی**

</div>

---

## ✨ امکانات

- **سه زبانه** — فارسی (راست‌چین)، انگلیسی، روسی با تغییر لحظه‌ای
- **دارک‌مود / لایت‌مود / خودکار** — همگام با تنظیمات مرورگر یا انتخاب دستی
- **فونت وزیرمتن** — بارگذاری از CDN
- **تولید کامل کانفیگ** — `client_config.toml`، `client_resolvers.txt` و لینک اشتراک
- **نمایش کلاینت‌های پشتیبانی‌شده** — Hiddify، MahsaNG، v2rayNG، Streisand و کلاینت‌های اندروید
- **اعتبارسنجی زنده** — دامنه، کلید رمزنگاری، محدوده پورت
- **کپی و دانلود** — خروجی یک‌کلیکی برای هر بخش
- **بدون وابستگی** — یک فایل HTML، بدون build، پس از بارگذاری اول آفلاین اجرا می‌شود

## 🚀 شروع سریع

### روش اول — باز کردن مستقیم

```bash
git clone https://github.com/SeyedZellollahi/masterdns-config-generator.git
cd masterdns-config-generator
# index.html را در مرورگر باز کنید
```

### روش دوم — GitHub Pages

1. مخزن را Fork کنید.
2. به **Settings → Pages** بروید.
3. منبع را روی **Deploy from a branch** → `main` → `/ (root)` تنظیم کنید.
4. برنامه در `https://<username>.github.io/masterdns-config-generator/` در دسترس خواهد بود.

## 📋 نحوه استفاده

1. یک یا چند **دامنه تونل** وارد کنید (هر خط یک دامنه) — باید دقیقاً با سرور یکسان باشد.
2. **پروتکل** را انتخاب کنید (`SOCKS5` پیشنهادی، یا `TCP`).
3. **روش رمزنگاری** را انتخاب و **کلید رمزنگاری** را از فایل `encrypt_key.txt` سرور وارد کنید.
4. در صورت نیاز **آدرس پراکسی محلی** و **لیست ریزالورها** را تنظیم کنید.
5. روی **«تولید کانفیگ»** کلیک کنید.
6. فایل‌های `client_config.toml` و `client_resolvers.txt` را کپی یا دانلود کنید و کنار باینری کلاینت MasterDNS قرار دهید.

> **مهم:** روش رمزنگاری و کلید **باید با سرور یکسان باشند**. در غیر این صورت تونل بی‌صدا از کار می‌افتد.

## 🧩 کلاینت‌های پشتیبانی‌شده

| کلاینت | پلتفرم | توضیح |
|---|---|---|
| **Hiddify** | چندسکویی (Sing-box) | وارد کردن لینک اشتراک |
| **MahsaNG** | اندروید | مبتنی بر V2Ray، پشتیبانی بومی MasterDNS از v16 |
| **v2rayNG** | اندروید | هسته Xray/V2Ray |
| **Streisand** | iOS / macOS | وارد کردن لینک اشتراک |
| **MDV HN / GG Edition** | اندروید | کلاینت‌های اجتماعی اندروید |
| **CLI بومی** | لینوکس / ویندوز / مک | استفاده مستقیم از `client_config.toml` |

## 🌐 زبان‌ها

رابط کاربری شامل **فارسی**، **انگلیسی** و **روسی** است. زبان در `localStorage` با کلید `mdg-lang` ذخیره می‌شود.

## 🎨 تم

حالت تم در `localStorage` با کلید `mdg-theme` ذخیره می‌شود. حالت `auto` تغییرات `prefers-color-scheme` را به‌صورت زنده دنبال می‌کند.

## 📁 ساختار مخزن

```
.
├── index.html          # برنامه کامل (تک‌فایل)
├── README.md           # راهنمای انگلیسی
├── README.fa.md        # راهنمای فارسی (این فایل)
├── README.ru.md        # راهنمای روسی
├── LICENSE             # مجوز MIT
└── assets/
    ├── banner.svg      # بنر متحرک README
    └── logo.svg        # لوگوی برنامه
```

## 🤝 مشارکت

Pull Requestها پذیرفته می‌شوند. برای تغییرات بزرگ ابتدا Issue باز کنید.

## 📄 مجوز

تحت **مجوز MIT** منتشر شده است. فایل [`LICENSE`](LICENSE) را ببینید.

## 👤 توسعه‌دهنده

**SeyedZellollahi**

- GitHub: [github.com/SeyedZellollahi](https://github.com/SeyedZellollahi)
- لینک پروژه: [github.com/SeyedZellollahi/masterdns-config-generator](https://github.com/SeyedZellollahi/masterdns-config-generator)

---

<div align="center">
  <sub>ساخته شده با ❤️ برای جامعه MasterDNS</sub>
</div>
