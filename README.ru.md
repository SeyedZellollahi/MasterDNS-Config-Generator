
<div align="center">

<img src="assets/banner.svg" alt="MasterDNS Config Generator" width="100%" />

# MasterDNS Config Generator

**Профессиональный генератор конфигурации клиента для [MasterDnsVPN](https://github.com/masterking32/MasterDnsVPN)**

[![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](LICENSE)
[![Languages](https://img.shields.io/badge/Languages-FA%20%7C%20EN%20%7C%20RU-818cf8?style=flat-square)](#-языки)
[![GitHub](https://img.shields.io/badge/GitHub-SeyedZellollahi-c084fc?style=flat-square&logo=github)](https://github.com/SeyedZellollahi)

[English](README.md) · [فارسی](README.fa.md) · **Русский**

</div>

---

## ✨ Возможности

- **3 языка** — персидский (RTL), английский, русский с мгновенным переключением
- **Тёмная / Светлая / Авто тема** — следует за `prefers-color-scheme` браузера или ручным выбором
- **Шрифт Vazirmatn** — загружается с CDN
- **Полная генерация конфигурации** — `client_config.toml`, `client_resolvers.txt` и ссылка для分享
- **Поддерживаемые клиенты** — Hiddify, MahsaNG, v2rayNG, Streisand, Android-клиенты, нативный CLI
- **Живая валидация** — домен, ключ шифрования, диапазон портов
- **Копирование и скачивание** — экспорт в один клик
- **Без зависимостей** — один HTML-файл, без сборки, работает офлайн после первой загрузки

## 🚀 Быстрый старт

### Вариант 1 — Открыть напрямую

```bash
git clone https://github.com/SeyedZellollahi/masterdns-config-generator.git
cd masterdns-config-generator
# откройте index.html в браузере
```

### Вариант 2 — GitHub Pages

1. Сделайте форк репозитория.
2. Перейдите в **Settings → Pages**.
3. Установите источник: **Deploy from a branch** → `main` → `/ (root)`.
4. Генератор будет доступен по адресу `https://<username>.github.io/masterdns-config-generator/`.

## 📋 Использование

1. Введите один или несколько **доменов туннеля** (по одному в строке) — они должны точно совпадать с сервером.
2. Выберите **протокол** (`SOCKS5` рекомендуется, или `TCP`).
3. Выберите **метод шифрования** и вставьте **ключ шифрования** из `encrypt_key.txt` сервера.
4. При необходимости настройте **локальный прокси** и **список резолверов**.
5. Нажмите **«Создать конфиг»**.
6. Скопируйте или скачайте `client_config.toml` и `client_resolvers.txt`, затем поместите их рядом с бинарником клиента MasterDNS.

> **Важно:** Метод шифрования и ключ **должны совпадать с сервером**. Иначе туннель молча перестанет работать.

## 🧩 Поддерживаемые клиенты

| Клиент | Платформа | Примечание |
|---|---|---|
| **Hiddify** | Мультиплатформа (Sing-box) | Импорт ссылки |
| **MahsaNG** | Android | На базе V2Ray, нативная поддержка MasterDNS с v16 |
| **v2rayNG** | Android | Ядро Xray/V2Ray |
| **Streisand** | iOS / macOS | Импорт по ссылке |
| **MDV HN / GG Edition** | Android |社区 Android-клиенты |
| **Нативный CLI** | Linux / Windows / macOS | Прямое использование `client_config.toml` |

## 🌐 Языки

Интерфейс доступен на **персидском**, **английском** и **русском**. Язык сохраняется в `localStorage` под ключом `mdg-lang`.

## 🎨 Тема

Режим темы сохраняется в `localStorage` под ключом `mdg-theme`. Режим `auto` отслеживает изменения `prefers-color-scheme` в реальном времени.

## 📁 Структура репозитория

```
.
├── index.html          # Полное приложение (один файл)
├── README.md           # Английский README
├── README.fa.md        # Персидский README
├── README.ru.md        # Русский README (этот файл)
├── LICENSE             # Лицензия MIT
└── assets/
    ├── banner.svg      # Анимированный баннер для README
    └── logo.svg        # Логотип приложения
```

## 🤝 Участие

Pull Request'ы приветствуются. Для крупных изменений сначала откройте Issue.

## 📄 Лицензия

Распространяется под **лицензией MIT**. См. [`LICENSE`](LICENSE).

## 👤 Автор

**SeyedZellollahi**

- GitHub: [github.com/SeyedZellollahi](https://github.com/SeyedZellollahi)
- Ссылка на проект: [github.com/SeyedZellollahi/masterdns-config-generator](https://github.com/SeyedZellollahi/masterdns-config-generator)

---

<div align="center">
  <sub>Сделано с ❤️ для сообщества MasterDNS</sub>
</div>
