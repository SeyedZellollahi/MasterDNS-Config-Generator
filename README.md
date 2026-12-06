
<div align="center">

<img src="assets/banner.svg" alt="MasterDNS Config Generator Banner" width="100%" />

# MasterDNS Config Generator

**Professional client configuration generator for [MasterDnsVPN](https://github.com/masterking32/MasterDnsVPN)**

[![Made with HTML](https://img.shields.io/badge/Made%20with-HTML%20%2F%20CSS%20%2F%20JS-38bdf8?style=flat-square)](https://github.com/SeyedZellollahi)
[![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](LICENSE)
[![Languages](https://img.shields.io/badge/Languages-FA%20%7C%20EN%20%7C%20RU-818cf8?style=flat-square)](#-languages)
[![GitHub](https://img.shields.io/badge/GitHub-SeyedZellollahi-c084fc?style=flat-square&logo=github)](https://github.com/SeyedZellollahi)

[فارسی](README.fa.md) · [Русский](README.ru.md) · **English**

</div>

---

## ✨ Features

- **3 languages** — Persian (RTL), English (LTR), Russian (LTR) with instant switching
- **Dark / Light / Auto theme** — follows the browser's `prefers-color-scheme` or manual override
- **Vazirmatn font** — loaded from CDN, perfect for Persian UI
- **Full client config generation** — `client_config.toml`, `client_resolvers.txt`, and a share link
- **Supported clients showcase** — Hiddify, MahsaNG, v2rayNG, Streisand, Android community clients, native CLI
- **Live validation** — domain syntax, encryption key requirement, port range
- **Copy & download** — one-click export for every output
- **Zero dependencies** — single HTML file, no build step, runs offline after first load

## 🚀 Quick Start

### Option 1 — Open directly

```bash
git clone https://github.com/SeyedZellollahi/masterdns-config-generator.git
cd masterdns-config-generator
# open index.html in your browser
```

### Option 2 — GitHub Pages

1. Fork this repository.
2. Go to **Settings → Pages**.
3. Set source to **Deploy from a branch** → `main` → `/ (root)`.
4. Your generator will be live at `https://<your-username>.github.io/masterdns-config-generator/`.

## 📋 How to Use

1. Enter one or more **tunnel domains** (one per line) — they must match your server exactly.
2. Choose the **protocol** (`SOCKS5` recommended, or `TCP`).
3. Select the **encryption method** and paste the **encryption key** from your server's `encrypt_key.txt`.
4. Optionally adjust the **local proxy** address and **resolvers** list.
5. Click **Generate Config**.
6. Copy or download `client_config.toml` and `client_resolvers.txt`, then place them next to your MasterDNS client binary.

> **Important:** The encryption method and key **must match the server**. A mismatch will cause the tunnel to silently fail.

## 🧩 Supported Clients

| Client | Platform | Notes |
|---|---|---|
| **Hiddify** | Multi-platform (Sing-box) | Import the share link |
| **MahsaNG** | Android | V2Ray-based, native MasterDNS support in v16+ |
| **v2rayNG** | Android | Xray/V2Ray core |
| **Streisand** | iOS / macOS | Import via subscription link |
| **MDV HN / GG Edition** | Android | Community Android clients built around MasterDNS |
| **Native CLI** | Linux / Windows / macOS | Uses `client_config.toml` directly |

## 🌐 Languages

The UI ships with **Persian**, **English**, and **Russian**. Language is persisted in `localStorage` under the key `mdg-lang`.

## 🎨 Theme

Theme mode is persisted in `localStorage` under `mdg-theme`. The `auto` mode listens to `prefers-color-scheme` changes in real time.

## 📁 Repository Structure

```
.
├── index.html          # The complete app (single file)
├── README.md           # English readme (this file)
├── README.fa.md        # Persian readme
├── README.ru.md        # Russian readme
├── LICENSE             # MIT License
└── assets/
    ├── banner.svg      # Animated banner for README
    └── logo.svg        # App logo
```

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

## 👤 Author

**SeyedZellollahi**

- GitHub: [github.com/SeyedZellollahi](https://github.com/SeyedZellollahi)
- Project Link: [github.com/SeyedZellollahi/masterdns-config-generator](https://github.com/SeyedZellollahi/masterdns-config-generator)

---

<div align="center">
  <sub>Built with ❤️ for the MasterDNS community</sub>
</div>
