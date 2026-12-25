# Platform Privacy Scope & Limitations — OMARVIO BROWSER (`v2.0.49`)

This release repository hosts **compiled binary installers and release manifests only**. Full open-source code, build scripts, and complete legal documentation are hosted separately in our official Open-Source Organization Repository:  
-> **[https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source](https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source)**

---

## 1. Where Full Privacy Shields Work (Native Apps)

All **38-Layer on-device Privacy & Security Shields (Core L1–L28 + Advanced L29–L38)** execute at the browser engine level **only inside native builds**:
- **Android APK (`com.omarvio.browser`):** Chromium `WebView` + `shouldInterceptRequest` + `WebViewCompat.addDocumentStartJavaScript` + `AdBlockEngine` + `AdvancedPrivacyShields` (`android:allowBackup="false"`, TLS cert-change warning L35, local on-device ML Kit QR/OCR)
- **Windows & Linux Desktop:** Electron `WebContentsView` + `session.webRequest` + all-frame `preload` + native DNS/WebRTC flags + ETag eviction L31 + persona storage partitioning L29

In these native versions, pages connect directly from your device with zero proxy servers, enforcing:
- Network-level ad, tracker, cryptominer & malware blocking (8 filter lists + heuristic memory)
- Per-site third-party script blocking & anti-adblock `##+js` neutralization
- Canvas / `OffscreenCanvas` / WebGL / Audio / Font / Sensor fingerprint randomization
- Redirect unwrapping, bounce-tracking cookie eviction & extended tracking parameter stripping (`utm_*`, `fbclid`, `gclid`, `mc_eid`, `msclkid`, `_hsenc`)
- Third-party storage isolation, HTTPS-Only & mixed-content blocking (relaxed only when HTTPS-Only is OFF or Per-Site Compatibility Mode is enabled), encrypted DoH / CNAME checks & live tracking detection
- Lossless binary JPEG/PNG upload EXIF/GPS stripping, double-extension download guard, clipboard read-guard, anti-AI replay/TDM opt-out & encrypted local Vault (Web/Desktop JS: ML-KEM-768 + AES-GCM-256; Android: Hardware Keystore AES-256-GCM + Hybrid Envelope)

### Android System WebView Boundary
On Android devices, **OMARVIO BROWSER** delegates HTML/JS rendering to the device's system Android System WebView. Keeping Android System WebView updated via Google Play ensures the latest upstream Chromium rendering & sandbox patches while OMARVIO's Kotlin engine enforces request interception, document-start shields, and cookie/storage controls around it.

---

## 2. Explicit Disclosure — Web / PWA Version Limitations

> “Due to browser sandbox limitations, the Web/PWA version cannot perform network-level privacy protections such as ad/tracker blocking, fingerprinting protection, or redirect tracking prevention. These shields are fully functional only on Android, Windows, and Linux versions.”

Because the **Web/PWA version** ([https://omarvio-browser.pages.dev](https://omarvio-browser.pages.dev)) runs inside your host browser (Chrome, Edge, Safari, Firefox), host-browser security rules prevent a PWA from intercepting or modifying outgoing network requests or third-party tabs. Therefore, the Web/PWA version **cannot** perform:
- Network-level ad/tracker blocking
- Fingerprinting protection
- Redirect/bounce tracking blocking
- Script-level blocking
- Third-party storage isolation
- Mixed-content blocking (enforced only by your host browser)
- Live tracking detection

Web/PWA functions solely as a zero-server interface preview, local URL/EXIF utility hub, and official release download portal.

---

## 3. Related Documentation & Source Code
- **Full Open-Source Repository (Source Code & Full Terms):** [https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source](https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source)
- **Privacy Policy:** [`PRIVACY.md`](./PRIVACY.md)
- **Terms & Conditions:** [`TERMS.md`](./TERMS.md)
- **Official Helpline:** `omarvio@cc.cc`
