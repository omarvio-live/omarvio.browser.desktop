<p align="center">
  <img src="public/assets/omarvio-company-banner.jpg" alt="OMARVIO GLOBAL LTD. — My Phone, My Data – Why Surrender It To Others!" width="100%" />
</p>

<p align="center">
  <img src="public/assets/omarvio-search-logo.png" alt="OMARVIO BROWSER Emblem" width="88" />
</p>

<h1 align="center">OMARVIO BROWSER — Global Edition (v2.0.38)</h1>

<p align="center">
  <strong>"My Phone, My Data – Why Surrender It To Others!"</strong><br />
  Zero Telemetry · Zero Central User Database · Built-In Ad &amp; Tracker Shield · Multi-Source Parallel Search · 20 Global Languages · Android, Windows, Linux &amp; Web PWA
</p>

<p align="center">
  <a href="https://omarvio-browser.pages.dev"><strong>Launch Web Browser</strong></a> ·
  <a href="https://github.com/omarvio-live/omarvio.browser.apk/releases/latest/download/omarvio-browser.apk"><strong>Download Android APK</strong></a> ·
  <a href="https://github.com/omarvio-live/omarvio.browser.desktop/releases/latest"><strong>Download Windows &amp; Linux</strong></a> ·
  <a href="https://omarvio-app.pages.dev"><strong>OMARVIO App Store</strong></a> ·
  <a href="https://omarvio.cc.cc"><strong>Web Portal</strong></a>
</p>

<p align="center">
  <img src="public/assets/omarvio-og-preview.jpg" alt="OMARVIO BROWSER — Worldwide Privacy Edition Poster" width="760" />
</p>

---

## Official Downloads & Unified Version (`v2.0.39` · `versionCode 39`)

All platforms are synchronized from a single binding manifest (`omarvio.binding.json`) to ensure identical security, privacy rules, and feature parity:

| Platform | Package / Architecture | Official Verified Link |
| :--- | :--- | :--- |
| **Web PWA (All Devices)** | React + Vite + Service Worker | [https://omarvio-browser.pages.dev](https://omarvio-browser.pages.dev) |
| **Android APK (Universal)** | `com.omarvio.browser` (`v2.0.39` · Code `39`) | [Direct Download `omarvio-browser.apk`](https://github.com/omarvio-live/omarvio.browser.apk/releases/latest/download/omarvio-browser.apk) · [Release Page](https://github.com/omarvio-live/omarvio.browser.apk/releases/latest) |
| **Windows PC (`x64`)** | NSIS Installer (`OMARVIO-BROWSER-2.0.39-win-x64.exe`) | [Direct Download Windows `.exe`](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.39-win-x64.exe) |
| **Linux Universal (`x86_64`)** | Portable `AppImage` (`OMARVIO-BROWSER-2.0.39-linux-x86_64.AppImage`) | [Direct Download Linux `.AppImage`](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.39-linux-x86_64.AppImage) |
| **Linux Debian / Ubuntu** | `.deb` Package (`OMARVIO-BROWSER-2.0.39-linux-amd64.deb`) | [Direct Download Linux `.deb`](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.39-linux-amd64.deb) |
| **Public Open-Source Audit** | Verified Open Client & Native Shell Source | [https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source](https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source) |

---

## A-to-Z Complete Privacy Architecture (Zero Telemetry · On-Device First)

OMARVIO BROWSER is engineered from the ground up so your browsing data never leaves your control:

1. **Zero Personal Data Collection & Zero Ad Profiling:** No behavioral tracking SDKs, no Google/Firebase Analytics, no Meta Pixel, no session recording, and zero central database storing your browsing history, bookmarks, search queries, notes, or IP address.
2. **18 Built-In On-Device Privacy & Security Shields:**
   - **1–4. EasyList, EasyPrivacy, Privacy Badger & Peter Lowe:** Blocks display banners, popups, analytics beacons, and tracking domains before pages finish loading using real client-side community filter lists with exact live rule counts.
   - **5–6. Malware, Cryptominer & Semantic Anti-Phishing Shield:** Stops malicious scripts and spoofed login clones while preserving genuine Google, Microsoft, YouTube, PayPal, GitHub, and banking portals.
   - **7. Smart Cookie Auto-Rejector:** Automatically declines tracking cookie-consent popups without breaking login forms or OAuth popups.
   - **8–9. Encrypted Private DNS (DoH/DoT) & CNAME Cloaking Defense:** Protects DNS queries (Cloudflare, Quad9, AdGuard, or custom DoH) and uncovers trackers hidden behind first-party subdomains.
   - **10. WebRTC IP Leak Shield:** Prevents LAN and VPN IP addresses from leaking via WebRTC peer connections.
   - **11–12. SSO-Safe Referrer Trimmer, Link Cleaner (`utm_*`, `fbclid`, `gclid`) + DNT/GPC:** Strips tracking tags cleanly without breaking Google or Microsoft SSO logins, and sends `DNT: 1` & `Sec-GPC: 1`.
   - **13. Chameleon Anti-Fingerprinting:** Protects Canvas and Audio extraction signatures while keeping compliant WebGL geometry intact.
   - **14–16. Local Port-Scan Guard, Sensor/Battery Spoofing & Ultrasonic Blocker:** Stops public sites from probing `localhost`/`192.168.x.x` LAN ports, masks motion/battery profiling, and silences 17.5–22 kHz ultrasonic beacons.
   - **17. EXIF & GPS Metadata Upload Stripper:** Removes camera info and GPS coordinates from photos on-device before uploading.
   - **18. Active Deception, Keystroke Jitter & Pixel Sanitizer:** Responds to blocked analytics requests with benign `200 OK` honey-tokens, adds micro-timing jitter, and strips `1×1` tracking pixels.
3. **True Per-Site Controls Isolation (`Allow JavaScript`, `Block Popups`, `Block Trackers`, `3rd-Party Cookies`, `Fingerprint Resist`):** Settings toggled for one domain apply strictly to that domain across Web PWA (`BrowserFrame` & Edge Proxy), Desktop (`WebContentsView` + CSP/session rules), and Android (`WebSettings` + `OmarVioWebViewClient`).
4. **Encrypted On-Device Vault & Biometric Lock:** Passwords, private bookmarks, and Quick Scratchpad notes are encrypted locally using Web Crypto `AES-GCM-256` on Web/Desktop and hardware-backed Android Keystore + Biometric PIN on Android.
5. **Selective HTTPS-Only Site Permissions:** Location, Camera, and Microphone remain off by default on insecure origins and prompt explicitly per origin only over HTTPS—just like Chrome.
6. **Zero-Residue Tracker Reset & 1-Tap Panic Wipe:** Every per-tab and global blocked-tracker counter resets immediately to `0` on tab close, Home return, Clear Browsing Data, Reset Stats, or 1-Tap Panic Wipe.
7. **Transparent Anonymous Aggregate Telemetry Notice:** To maintain service health at zero user cost, OMARVIO tracks only non-personal daily aggregate counts (anonymous daily visit count, home opens, APK download clicks, in-app banner view/click totals) and explicit feedback messages you voluntarily submit in Settings. **Zero search terms, URLs, IPs, or personal identifiers are ever stored.**

---

## A-to-Z Complete App Features Directory (All Platforms)

Everything included out of the box across **Web PWA**, **Windows/Linux Desktop**, and **Android APK**:

| Feature Area | Plain-Language Description | Platforms |
| :--- | :--- | :--- |
| **OMARVIO Smart Search** | Keyless multi-source consensus search (Wikipedia, DuckDuckGo HTML/Lite, Qwant, Mojeek, GitHub, Stack Overflow, Bing, SearXNG fallback) + live FX currency & math helpers | Web · Desktop · Android |
| **Browser & Tab Engine** | Multi-tab switcher, **Incognito Private Tabs**, Desktop Viewport toggle, **Split-View** dual browsing, **Picture-in-Picture (PiP)**, Tab Sleeper, and **1-Tap Panic Wipe** | Web · Desktop · Android |
| **Per-Site Controls & Link Clinic** | Per-domain toggles for JavaScript, Popups, Trackers, 3rd-Party Cookies & Fingerprint Resist, plus **Link Clinic** pre-visit safety audit | Web · Desktop · Android |
| **Native Find in Page** | Instant page text search with live `active / total` match counter (`wc.findInPage` on Desktop, `findAllAsync` on Android, DOM highlight on Web) | Web · Desktop · Android |
| **Slow-Net Lite Data Saver** | Real network-level data saving that skips heavy third-party images, GIFs, and video streams (with click-to-load placeholders on Web) | Web · Desktop · Android |
| **GPU Acceleration & Night Shield** | Hardware compositing control (`disableHardwareAcceleration` / Android `LAYER_TYPE_HARDWARE`), adaptive **OLED Dark Mode**, and warm **Night Shield** eye-care tint | Web · Desktop · Android |
| **Reader Mode & Voice Listen** | Distraction-free reading (direct live DOM extraction even on logged-in Desktop tabs) + hands-free **Read Aloud** voice playback and cross-platform **Auto-Scroll** | Web · Desktop · Android |
| **Live Page Translator** | Instant full-page translation across **20+ global languages** without breaking Content-Security-Policy (CSP) sites | Web · Desktop · Android |
| **World AI Hub & Local AI** | On-Device Chrome Built-in AI (`window.ai`), Local **Ollama (`127.0.0.1`)**, Workers AI / direct free engine fallback with active tier indicator, plus 12 AI portals | Web · Desktop · Android |
| **Persistent Offline Downloads** | Genuine stream prober + Web PWA **IndexedDB (`omarvio_downloads_db`)** binary download store (survives reloads/offline), plus Desktop Download Hub & Android `.mht` offline saver | Web · Desktop · Android |
| **Document Viewer & PDF Signer** | Built-in `idb://` & file reader/editor with persistent notes and digital signature image embedded directly inside exported PDFs | Web · Desktop · Android |
| **Camera Lens (OCR & Visual)** | Offline camera/image OCR (`eng` + `ben`), QR/barcode reader, and on-device visual dominant color & keyword analyzer | Web · Desktop · Android |
| **PowerTools & Media Floating** | Floating playback, 250% GainNode boost & `Pure Audio` mode, Ghost Relay Profile with **1-Tap Auto-Fill Page**, Quick Scratchpad notes, and auto-capture **Page Diff** | Web · Desktop · Android |
| **User-Visible Tracking & Telemetry** | Live always-visible blocked tracker badge, genuine Electron/Android/Web RAM & battery diagnostics, plus transparent anonymous daily usage totals in Home & Settings | Web · Desktop · Android |
| **20 Global Languages (RTL Ready)** | Instant UI switching across English, Bengali, Hindi, Arabic (RTL), Spanish, French, German, Japanese, Korean, Chinese, Urdu, Persian, and more | Web · Desktop · Android |

---

## Direct Open-Source Code Audit Map (`Apache-2.0`)

Every public client module, privacy shield, Desktop shell, and Android Kotlin source file can be audited line-by-line (also linked directly inside **Settings → Privacy → Open-Source Code Audit**):

| Audited Component | Direct Source Path |
| :--- | :--- |
| **A-to-Z Features & Architecture** | [`README.md`](./README.md) · [`ROADMAP.md`](./ROADMAP.md) · [`CHANGELOG.md`](./CHANGELOG.md) |
| **18 Privacy Shields & Filter Lists** | [`src/engine/adblocker.ts`](./src/engine/adblocker.ts) · [`src/engine/trackerRadar.ts`](./src/engine/trackerRadar.ts) · [`src/engine/security.ts`](./src/engine/security.ts) |
| **Per-Site Controls & Translation** | [`src/engine/siteControls.ts`](./src/engine/siteControls.ts) · [`src/engine/translator.ts`](./src/engine/translator.ts) · [`src/engine/metrics.ts`](./src/engine/metrics.ts) |
| **Encrypted Vault & Offline Store** | [`src/engine/vault.ts`](./src/engine/vault.ts) · [`src/engine/offlineBlobDb.ts`](./src/engine/offlineBlobDb.ts) |
| **Android Native Kotlin Shell** | [`android/app/src/main/java/com/omarvio/browser`](./android/app/src/main/java/com/omarvio/browser) |
| **Windows & Linux Desktop Shell** | [`desktop/main.cjs`](./desktop/main.cjs) · [`desktop/preload.cjs`](./desktop/preload.cjs) |
| **Privacy, Terms & Release Checksums** | [`PRIVACY.md`](./PRIVACY.md) · [`TERMS.md`](./TERMS.md) · [`SECURITY_ATTESTATION.md`](./SECURITY_ATTESTATION.md) |

---

## Official Company Verification & Stores

| Identity Field | Verified Value |
| :--- | :--- |
| **Company** | **OMARVIO GLOBAL LTD.** |
| **Official Slogan** | **My Phone, My Data – Why Surrender It To Others!** |
| **Official Browser Hub** | [https://omarvio-browser.pages.dev](https://omarvio-browser.pages.dev) |
| **App Store Brand** | **OMARVIO App Store** ([https://omarvio-app.pages.dev](https://omarvio-app.pages.dev)) |
| **Hybrid Store** | [https://com-omarvio-hybridstore.pages.dev/](https://com-omarvio-hybridstore.pages.dev/) |
| **Web Portal** | [https://omarvio.cc.cc](https://omarvio.cc.cc) |
| **Organization Portal** | [https://omarvio-global-ltd.pages.dev/](https://omarvio-global-ltd.pages.dev/) |
| **Developer** | **0MR OMAR** (`omarvio.official`) |
| **Registry IDs** | `OID: 01` · `ODR: 025-80` · `OMA: 01` |
| **ORCID** | [https://orcid.org/0009-0000-4326-3343](https://orcid.org/0009-0000-4326-3343) |

---

## Cryptographic Integrity & Certificate Verification

- **Single Binding Manifest:** [`omarvio.binding.json`](./omarvio.binding.json) (`version: 2.0.39`, `versionCode: 39`, `packageName: com.omarvio.browser`)
- **Company & Brand Single Source of Truth:** [`src/config/companyProfile.ts`](./src/config/companyProfile.ts)
- **Android APK Manifest & Checksum:** [`public/apk-release.json`](./public/apk-release.json)
- **Desktop Manifest & Checksums:** [`public/desktop-release.json`](./public/desktop-release.json)
- **Locked Android Signing Certificate (`SHA-256`):**
  `42:DD:22:7A:2A:34:D5:ED:FB:17:04:89:A4:4D:47:B4:E5:CA:89:4F:AD:3F:A2:59:4B:AA:0F:EE:10:03:AB:41`

---

## Legal Terms, Trademark Protection & Strict Anti-Reverse-Engineering Policy

1. **Open-Audit Transparency vs. Binary & Backend Protection:**  
   The client UI, ad-shield filters, and native wrapper code in the open-source mirror are licensed under [Apache License 2.0](./LICENSE) strictly for public security auditing. However, **reverse engineering, decompiling, disassembling, patching, repackaging, or re-signing compiled official binaries** (**Android `.apk` / `.aab`**, **Windows `.exe`**, **Linux `.AppImage` / `.deb`**) or proprietary server/edge infrastructure is **strictly prohibited** (see [`LICENSE`](./LICENSE) NOTICE & [`TERMS.md`](./TERMS.md)).
2. **Trademark & Identity Lock:**  
   `"OMARVIO"`, `"OMARVIO BROWSER"`, `"OMARVIO App Store"`, official brand banners/logos, and package ID `com.omarvio.browser` belong exclusively to **OMARVIO GLOBAL LTD.** Any derivative fork must remove all OMARVIO branding and use a distinct name, icon, and package identifier.

---

## Documentation, Policies & Official Helpline

- **[Development Roadmap (20-Point Zero-Cost Plan)](./ROADMAP.md)**
- **[Release Changelog (`v2.0.38`)](./CHANGELOG.md)**
- **[Simple User Guide](https://omarvio-browser.pages.dev/guide.html)** · [`GUIDE.md`](./GUIDE.md)
- **[Data Protection & Privacy Policy](https://omarvio-browser.pages.dev/privacy.html)** · [`PRIVACY.md`](./PRIVACY.md)
- **[Terms & Conditions (Anti-Reverse-Engineering Policy)](https://omarvio-browser.pages.dev/terms.html)** · [`TERMS.md`](./TERMS.md)
- **[Security & Certificate Verification](./SECURITY.md)**

### Official Helpline & Social Channels
- **Email Helpline:** `omarvio.official@gmail.com`
- **GitHub Official:** [https://github.com/OMARVIO-Global-Ltd](https://github.com/OMARVIO-Global-Ltd) · [https://github.com/omarvio-official](https://github.com/omarvio-official)
- **Telegram:** [https://t.me/omarvio_app](https://t.me/omarvio_app) (`@omarvio_app`)
- **Facebook:** [https://www.facebook.com/omarvio.official](https://www.facebook.com/omarvio.official) (`@omarvio.official`)
- **Instagram:** [https://www.instagram.com/omarvio.official](https://www.instagram.com/omarvio.official) (`@omarvio.official`)
- **Threads:** [https://www.threads.com/@omarvio.official](https://www.threads.com/@omarvio.official) (`@omarvio.official`)
- **YouTube:** [https://youtube.com/@omarvio](https://youtube.com/@omarvio) (`@omarvio`)
- **X (Twitter):** [https://x.com/omarvio_app](https://x.com/omarvio_app) (`@omarvio_app`)
- **LinkedIn:** [https://www.linkedin.com/in/omarvio](https://www.linkedin.com/in/omarvio) (`in/omarvio`)

> Public releases are distributed free of charge worldwide by **OMARVIO GLOBAL LTD.** — *My Phone, My Data – Why Surrender It To Others!*
