<p align="center">
  <img src="public/assets/omarvio-company-banner.jpg" alt="OMARVIO GLOBAL LTD. — My Phone, My Data – Why Surrender It To Others!" width="100%" />
</p>

<p align="center">
  <img src="public/assets/omarvio-search-logo.png" alt="OMARVIO BROWSER Emblem" width="88" />
</p>

<h1 align="center">OMARVIO BROWSER — Global Edition (v2.0.40)</h1>

<p align="center">
  <strong>"My Phone, My Data – Why Surrender It To Others!"</strong><br />
  Zero User Profiling · Zero Central Browsing Database · 18 On-Device Privacy &amp; Tracker Shields · Android, Windows, Linux &amp; Web Preview Hub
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

> **Important Transparency Notice (Web Preview vs. Native Apps):**  
> The **Web version (`omarvio-browser.pages.dev`)** acts as our live client-side preview, privacy tools suite, documentation hub, and official download portal. Because standard web browsers (Chrome, Safari, Edge) sandbox web tabs and restrict cross-origin network/DNS/WebRTC control, **full 100% on-device network blocking, DoH, CNAME protection, and direct zero-proxy browsing run inside the official Android APK and Windows/Linux Desktop apps**.

---

## Official Downloads & Unified Version (`v2.0.40` · `versionCode 40`)

All platforms are synchronized from a single binding manifest (`omarvio.binding.json`):

| Platform | Role & Engine | Official Verified Link |
| :--- | :--- | :--- |
| **Android APK (Primary Mobile)** | Kotlin + Pooled Chromium `WebView` + Native `AdBlockEngine` | [Direct Download `omarvio-browser.apk`](https://github.com/omarvio-live/omarvio.browser.apk/releases/latest/download/omarvio-browser.apk) · [Release Page](https://github.com/omarvio-live/omarvio.browser.apk/releases/latest) |
| **Windows PC (`x64`)** | Native Electron `WebContentsView` + `webRequest` Shields | [Direct Download Windows `.exe`](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.40-win-x64.exe) |
| **Linux Universal (`x86_64`)** | Portable `AppImage` (`WebContentsView` + Native Shields) | [Direct Download Linux `.AppImage`](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.40-linux-x86_64.AppImage) |
| **Linux Debian / Ubuntu** | `.deb` Package (`OMARVIO-BROWSER-2.0.40-linux-amd64.deb`) | [Direct Download Linux `.deb`](https://github.com/omarvio-live/omarvio.browser.desktop/releases/download/desktop-latest/OMARVIO-BROWSER-2.0.40-linux-amd64.deb) |
| **Web PWA (Preview & Tools)** | React + Vite + Service Worker + IndexedDB Offline Tools | [https://omarvio-browser.pages.dev](https://omarvio-browser.pages.dev) |
| **Public Open-Source Audit** | Open Client, Shields, Android & Desktop Source + Roadmap | [https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source](https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source) |

---

## 4-Part Structured Architecture & Roadmap Division

To ensure total clarity, zero exaggeration, and verifiable open-source progress, OMARVIO BROWSER divides its engineering and documentation into **4 clear parts** (full roadmap details in [`ROADMAP.md`](./ROADMAP.md)):

| Division | Purpose & Scope |
| :--- | :--- |
| **Part 1 — Live Documentation & Honest Client Presentation** | Keeps every policy, feature guide, and platform capability statement strictly aligned with what is verified in code today—never claiming unbuilt features as live. |
| **Part 2 — Transparent, Bug-Free Open-Source Codebase** | Keeps client UI, privacy rules, Android Kotlin shell, Desktop Electron shell, and roadmap auditable line by line; `v2.0.41` removes remaining search stubs and strict release build locks for external auditors. |
| **Part 3 — Dedicated Security, Privacy & Anti-Tracking Stack** | Uses permissive open-source filter lists and client-side defenses across Web, Desktop, and Android today, and advances to 28+ Brave-surpassing shields in `v2.0.41`. |
| **Part 4 — Unified Web Preview & Zero-Server Native Ecosystem** | Preserves the Web interface as a fast live preview, utility toolkit, and download center while running full direct browsing inside Android/Desktop—and phasing out all optional Cloudflare edge helpers in `v2.0.41`. |

---

## System Architecture Diagram (Current `v2.0.40` Verified State)

```mermaid
flowchart TB
    subgraph Native["Android APK & Windows/Linux Desktop (100% Direct On-Device Browsing)"]
        direction TB
        Shell["Desktop WebContentsView / Android Pooled WebView"]
        Shields["18 Active Native Privacy Shields\n(shouldInterceptRequest / webRequest, Cosmetic CSS, DoH/CNAME, WebRTC, Chameleon)"]
        Vault["Local Storage: AES-GCM-256 Vault / Android Keystore / Biometrics + Offline Files"]
        Shell --> Shields --> Vault
    end

    subgraph WebHub["Web PWA Preview (omarvio-browser.pages.dev)"]
        direction TB
        WebUI["React Shell, Offline Tools, Link Clinic, IndexedDB Store & Live UI Preview"]
        Edge["Current v2.0.40 Stateless Edge Helpers (/api/search, /api/rates, /api/proxy, /api/ai/chat, /api/admin KV totals)\nScheduled for Full Zero-Server Removal in v2.0.41 (See ROADMAP.md)"]
        WebUI --> Edge
    end
```

* **Zero User Browsing Database:** OMARVIO never stores user accounts, browsing history, search logs, IP logs, or behavioral ad profiles.
* **Honest `v2.0.40` Edge Disclosure:** While **Android** and **Desktop** connect directly to websites with zero proxy, the **Web PWA** in `v2.0.40` still includes Cloudflare Pages edge helpers (`/api/search`, `/api/rates`, `/api/ai/chat`, optional `/api/proxy`, and `/api/admin` storing anonymous daily aggregate visit/download counters + voluntary feedback in `OMARVIO_KV`). Removal of all edge/KV endpoints is locked for **`v2.0.41`** in [`ROADMAP.md`](./ROADMAP.md).

---

## Verified 18 Privacy & Security Shields Audit (`v2.0.40` Honest Platform Matrix)

Every shield below has been verified directly against the current codebase—showing **exactly** where it runs natively today and where browser-tab sandbox limits apply:

| # | Shield Name | Android APK | Windows / Linux Desktop | Web PWA (Browser Sandbox) |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **EasyList Ad Blocker** | Active (`shouldInterceptRequest` + cosmetic CSS) | Active (`session.webRequest` + cosmetic CSS) | Link Clinic / cached rules + optional Edge Proxy |
| **2** | **EasyPrivacy Tracker Shield** | Active (native request blocking) | Active (`webRequest` host/pattern blocking) | Same-origin filter + optional Edge Proxy |
| **3** | **Privacy Badger Heuristics** | Active (3P tracker host & param check) | Active (3P tracker blocking) | Link & domain audit + optional Edge Proxy |
| **4** | **Peter Lowe Host Guard** | Active (0ms host lookup + community sync) | Active (host set + community sync) | Cached host checks in client engine |
| **5** | **Malware & Crypto-Miner Defense** | Active (miner/malware host blocking) | Active (`onBeforeRequest` blocking) | Link Clinic pre-visit URL blocking |
| **6** | **Semantic Anti-Phishing Shield** | Active (`auditUrlSecurity` + brand check) | Active (`auditUrlSecurity` + brand check) | Active (`auditUrlSecurity` + brand mismatch check) |
| **7** | **Smart Cookie Auto-Rejector** | Active (3P cookie policy + CSS/JS dismiss) | Active (`webRequest` 3P cookie + CSS/JS) | Cookie/storage isolation in same-origin tools |
| **8** | **Encrypted Private DNS (DoH)** | Active (CNAME resolution via selected DoH) | Active (`app.configureHostResolver` / DoH) | Query param preference forwarded on Edge mode |
| **9** | **CNAME Cloaking Defense** | Active (async DoH CNAME cache inspection) | Active (Node `dns.resolveCname` inspection) | Edge/Link inspection only (browser lacks DNS API) |
| **10** | **WebRTC IP Leak Shield** | Active (WebView `RTCPeerConnection` wrapper) | Active (`disable_non_proxied_udp` flag + relay wrapper) | Limited inside third-party cross-origin iframes |
| **11** | **SSO-Safe Referrer & Link Cleaner** | Active (`fbclid`/`gclid`/`utm_*` strip + `document.referrer` trim) | Active (URL cleaner + header/JS referrer trim) | Active for all Omnibox/Share/Link Clinic URLs |
| **12** | **DNT & Global Privacy Control** | Active (`DNT: 1` & `navigator.globalPrivacyControl`) | Active (`DNT: 1`, `Sec-GPC: 1` & JS flags) | Sent in optional Edge Proxy requests |
| **13** | **Chameleon Anti-Fingerprinting** | Active (Canvas/Audio wrapper; bypasses select auth/stream sites for compatibility) | Active (Canvas/Audio wrapper; auth-safe bypass) | Client preview & internal frames only |
| **14** | **Local Network Port-Scan Shield** | Active (blocks `localhost`/`192.168.x.x` subresources + `fetch`/XHR) | Active (`onBeforeRequest` + `fetch`/XHR guard) | Blocks local IP URLs in Omnibox / Link Clinic |
| **15** | **Sensor & Battery API Spoofing** | Active (`getBattery` + motion/orientation wrappers) | Active (`getBattery` + motion/orientation wrappers) | Internal/proxied frames only (sandboxed on external tabs) |
| **16** | **Ultrasonic Blocker (`>=17.5 kHz`)** | Active (`OscillatorNode` / `AudioNode` low-pass clamp) | Active (`OscillatorNode` / `AudioNode` low-pass clamp) | Internal/proxied frames only |
| **17** | **EXIF & Metadata Upload Stripper** | Active (on-device tool stripper + WebView upload hooks) | Active (on-device tool stripper + upload hooks) | Active in built-in Upload/Image tools (`exifStripper.ts`) |
| **18** | **Active Deception & Jitter** | Active (benign `200` tracker responses + `DOMRect` micro-jitter) | Active (honey-token stubs + `DOMRect` micro-jitter) | Active in Edge Proxy / internal tools |

> *Honest Technical Note (`v2.0.40` → `v2.0.41`):* Today's native runtime injects JS-world protections at page navigation (`onPageStarted`/`did-finish-load`) using host-set + pattern rules. In **`v2.0.41`**, we upgrade to early `document-start` subframe injection, full uBO/EasyList network + cosmetic scriptlets, universal `FormData` upload EXIF stripping, and a built-in Live Privacy Self-Test (see [`ROADMAP.md`](./ROADMAP.md)).

---

## Verified App Features Directory (`v2.0.40`)

| Feature Area | Plain-Language Description (Verified Working) | Platforms |
| :--- | :--- | :--- |
| **OMARVIO Smart Search** | Multi-source search + live FX currency & math helpers | Web · Desktop · Android |
| **Browser & Tab Engine** | Multi-tab switcher, **Incognito Tabs**, Desktop Viewport, **Split-View**, **PiP**, Tab Sleeper, and **1-Tap Panic Wipe** | Web · Desktop · Android |
| **Per-Site Controls & Link Clinic** | Per-domain toggles for JS, Popups, Trackers, 3P Cookies & Fingerprint Resist, plus **Link Clinic** URL audit | Web · Desktop · Android |
| **Native Find in Page** | Page text search with `active / total` match counter (`findInPage` on Desktop, `findAllAsync` on Android, DOM highlight on Web) | Web · Desktop · Android |
| **Slow-Net Lite Data Saver** | Skips heavy third-party images/videos (`onBeforeRequest`, `shouldInterceptRequest`, Edge Lite mode) | Web · Desktop · Android |
| **GPU Control & Night Shield** | Hardware acceleration toggle, **OLED Dark Mode**, and warm **Night Shield** filter | Web · Desktop · Android |
| **Reader Mode & Voice Listen** | Clutter-free reading + **Read Aloud** speech playback and **Auto-Scroll** | Web · Desktop · Android |
| **Live Page Translator** | Full-page translation across **20+ global languages** | Web · Desktop · Android |
| **World AI Hub & Local AI** | On-Device Chrome Built-in AI (`window.ai`), Local **Ollama (`127.0.0.1`)**, Edge/fallback AI, plus 12 AI links | Web · Desktop · Android |
| **Persistent Offline Downloads** | Media stream prober + Web **IndexedDB (`omarvio_downloads_db`)**, Desktop Download Hub, Android `.mht` saver | Web · Desktop · Android |
| **Document Viewer & PDF Signer** | Built-in `idb://` & local file reader/editor with persistent notes and PDF signature embedding | Web · Desktop · Android |
| **Camera Lens (OCR & Visual)** | Offline OCR (`eng` + `ben`), QR/barcode scanner, and local dominant color/brightness frame analyzer | Web · Desktop · Android |
| **PowerTools & Floating Media** | Floating playback, 250% GainNode boost, `Pure Audio`, Ghost Relay Profile autofill, Scratchpad, Page Diff | Web · Desktop · Android |
| **Live Diagnostics & Telemetry** | Live blocked-tracker badge, genuine RAM/CPU/battery diagnostics, and transparent aggregate totals | Web · Desktop · Android |
| **20 Global Languages (RTL Ready)** | Instant UI switching across English, Bengali, Hindi, Arabic (RTL), Spanish, French, German, Japanese, Korean, Chinese, Urdu, Persian, and more | Web · Desktop · Android |

---

## Direct Open-Source Code Audit Map (`Apache-2.0`)

| Audited Component | Direct Source Path |
| :--- | :--- |
| **Master 4-Part Roadmap (`v2.0.41+`)** | [`ROADMAP.md`](./ROADMAP.md) |
| **A-to-Z Features & Architecture** | [`README.md`](./README.md) · [`GUIDE.md`](./GUIDE.md) · [`CHANGELOG.md`](./CHANGELOG.md) |
| **18 Privacy Shields & Filter Lists** | [`src/engine/adblocker.ts`](./src/engine/adblocker.ts) · [`src/engine/trackerRadar.ts`](./src/engine/trackerRadar.ts) · [`src/engine/security.ts`](./src/engine/security.ts) |
| **Per-Site Controls & Translation** | [`src/engine/siteControls.ts`](./src/engine/siteControls.ts) · [`src/engine/translator.ts`](./src/engine/translator.ts) · [`src/engine/metrics.ts`](./src/engine/metrics.ts) |
| **Encrypted Vault & Offline Store** | [`src/engine/vault.ts`](./src/engine/vault.ts) · [`src/engine/offlineBlobDb.ts`](./src/engine/offlineBlobDb.ts) |
| **Android Native Kotlin Shell** | [`android/app/src/main/java/com/omarvio/browser`](./android/app/src/main/java/com/omarvio/browser) |
| **Windows & Linux Desktop Shell** | [`desktop/main.cjs`](./desktop/main.cjs) · [`desktop/preload.cjs`](./desktop/preload.cjs) · [`desktop/shell.html`](./desktop/shell.html) |
| **Privacy, Terms & Release Checksums** | [`PRIVACY.md`](./PRIVACY.md) · [`TERMS.md`](./TERMS.md) · [`SECURITY.md`](./SECURITY.md) · [`SECURITY_ATTESTATION.md`](./SECURITY_ATTESTATION.md) |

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

- **Single Binding Manifest:** [`omarvio.binding.json`](./omarvio.binding.json) (`version: 2.0.40`, `versionCode: 40`, `packageName: com.omarvio.browser`)
- **Company & Brand Single Source of Truth:** [`src/config/companyProfile.ts`](./src/config/companyProfile.ts)
- **Android APK Manifest & Checksum:** [`public/apk-release.json`](./public/apk-release.json)
- **Desktop Manifest & Checksums:** [`public/desktop-release.json`](./public/desktop-release.json)
- **Locked Android Signing Certificate (`SHA-256`):**  
  `42:DD:22:7A:2A:34:D5:ED:FB:17:04:89:A4:4D:47:B4:E5:CA:89:4F:AD:3F:A2:59:4B:AA:0F:EE:10:03:AB:41`

---

## Documentation, Policies & Official Helpline

- **[Master 4-Part Roadmap (`v2.0.41+`)](./ROADMAP.md)**
- **[Release Changelog (`v2.0.40`)](./CHANGELOG.md)**
- **[Simple User Guide](https://omarvio-browser.pages.dev/guide.html)** · [`GUIDE.md`](./GUIDE.md)
- **[Data Protection & Privacy Policy](https://omarvio-browser.pages.dev/privacy.html)** · [`PRIVACY.md`](./PRIVACY.md)
- **[Terms & Conditions](https://omarvio-browser.pages.dev/terms.html)** · [`TERMS.md`](./TERMS.md)
- **[Security & Certificate Verification](./SECURITY.md)**

### Official Helpline & Social Channels
- **Email Helpline:** `omarvio.official@gmail.com`
- **Telegram Official:** [https://t.me/omarvio_app](https://t.me/omarvio_app)
- **Facebook / Instagram / Threads:** `@omarvio.official`
- **YouTube:** [https://youtube.com/@omarvio](https://youtube.com/@omarvio) · **X:** [@omarvio_app](https://x.com/omarvio_app) · **LinkedIn:** [in/omarvio](https://www.linkedin.com/in/omarvio)
