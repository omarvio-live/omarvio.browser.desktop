# OMARVIO BROWSER — Official Desktop Releases (Windows & Linux · `v2.0.50`)

> **Binary-Only Release Repository:** This repository publishes verified Windows (`.exe`) and Linux (`.AppImage` / `.deb`) installers and checksums only (zero source code).  
> **Full Open-Source Code, Documentation & Complete Terms:** **[https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source](https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source)**

---

## Official Desktop Downloads (`v2.0.50`)

| Platform | Package Format | Official Download |
| :--- | :--- | :--- |
| **Windows x64** | NSIS Setup Installer (`.exe`) | [Download Windows Setup](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.50-win-x64.exe) |
| **Linux Universal (`x86_64`)** | Portable `.AppImage` | [Download Linux AppImage](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.50-linux-x86_64.AppImage) |
| **Linux Debian / Ubuntu** | `amd64` `.deb` Package | [Download Linux `.deb`](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.50-linux-amd64.deb) |
| **Release Manifest & Checksums** | Verified `SHA-256` hashes & `SHA256SUMS.txt` | [`public/desktop-release.json`](./public/desktop-release.json) · [Latest Release](https://github.com/omarvio-live/omarvio.browser.desktop/releases/latest) |

---

## What This Release Provides (Privacy & Engine Scope)
- **100% Direct On-Device Loading:** Powered by isolated Chromium `WebContentsView` with zero OMARVIO proxy servers and zero telemetry databases.
- **38-Layer Engine-Level Privacy Shields:** Runs native `session.webRequest` 8-list ad/tracker interception, all-frame `document-start` preload shields, DNS-over-HTTPS + CNAME inspection, WebRTC local-IP protection, bounce-tracking eviction, ETag header eviction (L31), persona storage partitioning (L29), double-extension download guard (L32), clipboard read-guard (L33), permission firewall (L34), anti-AI replay/TDM (L36), strict blind mode (L37), lossless EXIF stripping, and local **ML-KEM-768 + AES-GCM-256** Vault.
- **Web/PWA Sandbox Disclosure:** Due to host browser sandbox limitations, network/script/fingerprint/redirect/storage/live-tracking shields run natively on **Windows, Linux, and Android versions only**—not inside the Web/PWA version. See [`LIMITATIONS.md`](./LIMITATIONS.md).

---

## Documentation, Terms & Source Code
- **Open-Source Organization Repo (Full Source Code, Build Guide & Legal Docs):** [https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source](https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source)
- **Platform Scope & Limitations:** [`LIMITATIONS.md`](./LIMITATIONS.md)
- **Data Protection & Privacy Policy:** [`PRIVACY.md`](./PRIVACY.md)
- **Terms & Anti-Tampering Policy:** [`TERMS.md`](./TERMS.md) — Official installers may not be decompiled, patched, or redistributed with OMARVIO trademarks; always verify `SHA256SUMS.txt`.
- **Official Android APK Releases:** [https://github.com/omarvio-live/omarvio.browser.apk](https://github.com/omarvio-live/omarvio.browser.apk)
- **Official Helpline:** `omarvio@cc.cc` · Web Portal: [https://omarvio-browser.pages.dev](https://omarvio-browser.pages.dev)
