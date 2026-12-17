<p align="center">
  <img src="public/assets/omarvio-company-banner.jpg" alt="OMARVIO GLOBAL LTD. — My Phone, My Data – Why Surrender It To Others!" width="100%" />
</p>

<p align="center">
  <img src="public/assets/omarvio-search-logo.png" alt="OMARVIO BROWSER Emblem" width="88" />
</p>

<h1 align="center">OMARVIO BROWSER — Global Edition (v2.0.42)</h1>

<p align="center">
  <strong>"My Phone, My Data – Why Surrender It To Others!"</strong><br />
  100% Zero-Server Architecture · Zero Central Browsing Database · 28 On-Device Privacy &amp; Tracker Shields · Built-In 1-Click Live Privacy Self-Test
</p>

<p align="center">
  <a href="https://omarvio-browser.pages.dev"><strong>Open Web Preview &amp; Tools Hub</strong></a> ·
  <a href="https://github.com/omarvio-live/omarvio.browser.apk/releases/latest/download/omarvio-browser.apk"><strong>Download Android APK</strong></a> ·
  <a href="https://github.com/omarvio-live/omarvio.browser.desktop/releases/latest"><strong>Download Windows &amp; Linux</strong></a> ·
  <a href="https://omarvio-app.pages.dev"><strong>OMARVIO App Store</strong></a> ·
  <a href="https://omarvio.cc.cc"><strong>Web Portal</strong></a>
</p>

<p align="center">
  <img src="public/assets/omarvio-og-preview.jpg" alt="OMARVIO BROWSER — Worldwide Privacy Edition Poster" width="760" />
</p>

---

> **Important Transparency Notice (Zero-Server Web Preview vs. Native Apps):**  
> The **Web version (`omarvio-browser.pages.dev`)** is a **100% static Zero-Server client-side preview, privacy toolkit, and official release download portal** (zero Cloudflare proxies, zero KV/D1 databases, zero telemetry servers). Because standard web browsers (Chrome, Safari, Edge) sandbox cross-origin tabs, **all 28 on-device network blocking, `document-start` subframe, DoH, CNAME, bounce-tracking eviction, and direct zero-proxy shields run natively inside the official Android APK and Windows/Linux Desktop apps**.

---

## Official Downloads & Unified Version (`v2.0.42` · `versionCode 42`)

All platforms are synchronized from a single binding manifest (`omarvio.binding.json`):

| Platform | Role & Engine | Official Verified Link |
| :--- | :--- | :--- |
| **Android APK (Primary Mobile)** | Kotlin + Pooled Chromium `WebView` + `WebViewCompat.addDocumentStartJavaScript` + `AdBlockEngine` | [Direct Download `omarvio-browser.apk`](https://github.com/omarvio-live/omarvio.browser.apk/releases/latest/download/omarvio-browser.apk) · [Release Page](https://github.com/omarvio-live/omarvio.browser.apk/releases/latest) |
| **Windows PC (`x64`)** | Native Electron `WebContentsView` + `webRequest` + Early Preload Shields | [Direct Download Windows `.exe`](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.42-win-x64.exe) |
| **Linux Universal (`x86_64`)** | Portable `AppImage` (`WebContentsView` + 28 Native Shields) | [Direct Download Linux `.AppImage`](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.42-linux-x86_64.AppImage) |
| **Linux Debian / Ubuntu** | `.deb` Package (`OMARVIO-BROWSER-2.0.42-linux-amd64.deb`) | [Direct Download Linux `.deb`](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.42-linux-amd64.deb) |
| **Web PWA (Zero-Server Hub)** | Static React + Vite + Service Worker + IndexedDB Offline Tools | [https://omarvio-browser.pages.dev](https://omarvio-browser.pages.dev) |
| **Public Open-Source Audit** | Zero-Stub Open Client, Search Core, 28 Shields, EXIF Stripper, Android & Desktop Source | [https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source](https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source) |

---

## 4-Part Master Architecture Status (`v2.0.42` — Parts 1–4 Complete)

Full engineering breakdown is documented in [`ROADMAP.md`](./ROADMAP.md):

| Division | Verified Status (`v2.0.42`) |
| :--- | :--- |
| **Part 1 — Live Documentation & Honest Client Presentation** | **Completed & Synced:** Every policy, UI drawer, HTML legal page, and capability table aligns 100% with verified runtime code. |
| **Part 2 — Transparent, Bug-Free Open-Source Codebase** | **Completed:** Zero-stub source (`smartSearchCore.ts` + 28 shields), permissive [`NOTICE`](./NOTICE), unblocked auditor compilation (`./gradlew assembleDebug`/`assembleRelease` & Desktop builds), SLSA provenance, and `npm run verify:audit`. |
| **Part 3 — 28-Layer Privacy & Anti-Tracking Stack** | **Completed (`v2.0.42`):** Runs 8 filter lists (including AdGuard & Regional) with uBO syntax matching, `document-start` subframe injection, anti-adblock `##+js` defuser, bounce-tracking eviction, lossless binary JPEG/PNG EXIF stripping, `OffscreenCanvas`/`DOMRect`/hardware normalization, and built-in **1-Click Live Privacy Self-Test**. |
| **Part 4 — 100% Zero-Server Web Hub & Native Ecosystem** | **Completed (`v2.0.42`):** Purged `functions/`, `d1/`, `OMARVIO_KV`, server Gemini AI SDK, and all server/proxy/admin endpoints. Web, Android, and Desktop operate 100% directly on-device. |

---

## System Architecture Diagram (`v2.0.42` Zero-Server State)

```mermaid
flowchart TB
    subgraph Native["Android APK & Windows/Linux Desktop (100% Direct On-Device Browsing)"]
        direction TB
        Shell["Desktop WebContentsView + Preload / Android Pooled WebView + addDocumentStartJavaScript"]
        Shields["28 Active Native Privacy Shields\n(8 Filter Lists + uBO Parser, DoH/CNAME, Bounce Cookie Eviction, Anti-Adblock Defuser, Lossless EXIF Stripper, Chameleon)"]
        Vault["Local Storage: AES-GCM-256 Vault / Android Keystore / Biometrics + Offline Files"]
        Shell --> Shields --> Vault
    end

    subgraph WebHub["Web PWA Static Hub (omarvio-browser.pages.dev — 100% Zero-Server)"]
        direction TB
        WebUI["Static Client UI, Link Clinic, Lossless EXIF Stripper, Live 1-Click Self-Test, IndexedDB Store & Official Downloads"]
        Direct["Direct Browser / GitHub Releases / Client-Side Search & Direct AI (Zero OMARVIO Server, Zero Proxy, Zero KV)"]
        WebUI --> Direct
    end
```

---

## Verified 28 Privacy & Security Shields Audit (`v2.0.42` Platform Matrix)

| # | Shield Layer | Android APK | Windows / Linux Desktop | Web PWA (Browser Sandbox) |
| :---: | :--- | :--- | :--- | :--- |
| **1–2** | **EasyList + uBO & EasyPrivacy** | Active (`shouldInterceptRequest` + uBO rules + CSS) | Active (`webRequest` + uBO rules + CSS) | Link Clinic + cached 8-list uBO rule tester |
| **3–4** | **AdGuard, Regional (BD/SA/EU/AR), Peter Lowe & Privacy Badger** | Active (8 lists synced from static/raw JSON) | Active (`webRequest` 8-list matching) | Client-side domain/path audit & tester |
| **5–7** | **Cosmetic Zapper, Annoyances Suppressor & Anti-Adblock (`##+js`)** | Active (`document-start` + `fuckAdBlock` defuser) | Active (`preload` + `##+js` defuser) | Built-in preview tools + generator inspectable |
| **8–9** | **Malware/Crypto-Miner & Homograph (`xn--`) Anti-Phishing** | Active (PayPal/Google/Microsoft/BD banks safe) | Active (PayPal/Google/Microsoft/BD banks safe) | Active (`auditUrlSecurity` + Link Clinic) |
| **10–12** | **CNAME Cloaking, Encrypted DoH DNS & HTTPS-Only** | Active (direct DoH CNAME inspection + HTTPS) | Active (`configureHostResolver` + `dns.resolveCname`) | Link Clinic HTTPS upgrade + DNS hints |
| **13** | **Document-Start Subframe Injection** | Active (`WebViewCompat.addDocumentStartJavaScript`) | Active (all-frames isolated `preload`) | Active inside internal sandboxed frames |
| **14–16** | **Canvas/`OffscreenCanvas`, WebGL & AudioContext/`AnalyserNode`** | Active (per-site farbling; OAuth/Maps safe) | Active (per-site farbling; OAuth/Maps safe) | Verified in Live 1-Click Privacy Self-Test |
| **17–18** | **Ultrasonic Blocker (`>=17.5 kHz`) & Font/`DOMRect` Jitter** | Active (`OscillatorNode`/Audio clamp + rect jitter) | Active (`OscillatorNode`/Audio clamp + rect jitter) | Active in internal frames & self-test probe |
| **19–22** | **Behavior/`sendBeacon` Limiter, Sensor/HW Norm & WebRTC Kill** | Active (`hardwareConcurrency`/screen norm + ICE filter) | Active (`disable_non_proxied_udp` + HW norm) | Runtime norm preview & self-test check |
| **23** | **Lossless Binary EXIF/GPS/PNG Upload Stripper** | Active (JPEG/PNG byte stripper on `<input>`, `FileReader`) | Active (`exifStripper` on `<input>`, `FileReader`, `FormData`) | Active lossless stripper in Upload & Image tools |
| **24–25** | **URL/Clipboard Token Cleaner & LAN Port-Scan Shield** | Active (`fbclid`/`gclid`/`utm_*` + `127.0.0.1` block) | Active (`onBeforeRequest` + URL cleaner) | Active on all Omnibox, Share & Link Clinic URLs |
| **26–27** | **3P Cookie & Bounce-Tracking Eviction + Referrer/`DNT`/`Sec-GPC`** | Active (`evictBounceTrackerCookiesIfNeeded` + headers) | Active (`webRequest` eviction + headers) | Link/tracker audit & same-origin tools |
| **28** | **Hardware Keystore/AES-256 Vault + 1-Click Live Self-Test** | Active (Android Keystore + In-App Self-Test UI) | Active (AES-GCM-256 + Settings Self-Test) | Active (AES-GCM-256 + 1-Click Live Self-Test) |

---

## Direct Open-Source Code Audit Map (`Apache-2.0` · Zero Stubs)

| Audited Component | Direct Source Path |
| :--- | :--- |
| **Master 4-Part Roadmap (`v2.0.42` → `v2.0.43+`)** | [`ROADMAP.md`](./ROADMAP.md) |
| **A-to-Z Features & Architecture** | [`README.md`](./README.md) · [`GUIDE.md`](./GUIDE.md) · [`CHANGELOG.md`](./CHANGELOG.md) |
| **28 Privacy Shields, Filter Lists & Self-Test** | [`src/engine/adblocker.ts`](./src/engine/adblocker.ts) · [`src/engine/contentScripts.ts`](./src/engine/contentScripts.ts) · [`src/engine/privacySelfTest.ts`](./src/engine/privacySelfTest.ts) |
| **Lossless Binary EXIF/PNG Stripper** | [`src/engine/exifStripper.ts`](./src/engine/exifStripper.ts) |
| **Genuine Multi-Source Search Core** | [`src/engine/search/smartSearchCore.ts`](./src/engine/search/smartSearchCore.ts) |
| **Per-Site Controls, Security & Translation** | [`src/engine/siteControls.ts`](./src/engine/siteControls.ts) · [`src/engine/security.ts`](./src/engine/security.ts) · [`src/engine/translator.ts`](./src/engine/translator.ts) |
| **Encrypted Vault & Offline Store** | [`src/engine/vault.ts`](./src/engine/vault.ts) · [`src/engine/offlineBlobDb.ts`](./src/engine/offlineBlobDb.ts) |
| **Android Native Kotlin Shell** | [`android/app/src/main/java/com/omarvio/browser`](./android/app/src/main/java/com/omarvio/browser) |
| **Windows & Linux Desktop Shell** | [`desktop/main.cjs`](./desktop/main.cjs) · [`desktop/preload.cjs`](./desktop/preload.cjs) · [`desktop/shell.html`](./desktop/shell.html) |
| **Permissive Licenses & Attribution** | [`LICENSE`](./LICENSE) · [`NOTICE`](./NOTICE) |
| **Privacy, Terms & Security Verification** | [`PRIVACY.md`](./PRIVACY.md) · [`TERMS.md`](./TERMS.md) · [`SECURITY.md`](./SECURITY.md) |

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

- **Single Binding Manifest:** [`omarvio.binding.json`](./omarvio.binding.json) (`version: 2.0.42`, `versionCode: 42`, `packageName: com.omarvio.browser`)
- **Company & Brand Single Source of Truth:** [`src/config/companyProfile.ts`](./src/config/companyProfile.ts)
- **Permissive Dependency Attributions:** [`NOTICE`](./NOTICE) (100% Apache-2.0 / MIT / ISC / BSD-2-Clause; zero GPL/AGPL)
- **Android APK Manifest & Checksum:** [`public/apk-release.json`](./public/apk-release.json)
- **Desktop Manifest & Checksums:** [`public/desktop-release.json`](./public/desktop-release.json)
- **Locked Android Signing Certificate (`SHA-256`):**  
  `42:DD:22:7A:2A:34:D5:ED:FB:17:04:89:A4:4D:47:B4:E5:CA:89:4F:AD:3F:A2:59:4B:AA:0F:EE:10:03:AB:41`

---

## Documentation, Policies & Official Helpline

- **[Master 4-Part Roadmap (`v2.0.42` → `v2.0.43+`)](./ROADMAP.md)**
- **[Release Changelog (`v2.0.42`)](./CHANGELOG.md)**
- **[Third-Party Permissive Licenses (`NOTICE`)](./NOTICE)**
- **[Simple User Guide](https://omarvio-browser.pages.dev/guide.html)** · [`GUIDE.md`](./GUIDE.md)
- **[Data Protection & Privacy Policy](https://omarvio-browser.pages.dev/privacy.html)** · [`PRIVACY.md`](./PRIVACY.md)
- **[Terms & Conditions](https://omarvio-browser.pages.dev/terms.html)** · [`TERMS.md`](./TERMS.md)
- **[Security & Certificate Verification](./SECURITY.md)**

### Official Helpline & Social Channels
- **Email Helpline:** `omarvio.official@gmail.com`
- **Telegram Official:** [https://t.me/omarvio_app](https://t.me/omarvio_app)
- **Facebook / Instagram / Threads:** `@omarvio.official`
- **YouTube:** [https://youtube.com/@omarvio](https://youtube.com/@omarvio) · **X:** [@omarvio_app](https://x.com/omarvio_app) · **LinkedIn:** [in/omarvio](https://www.linkedin.com/in/omarvio)
