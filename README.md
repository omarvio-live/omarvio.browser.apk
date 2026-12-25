# OMARVIO BROWSER — Official Android APK Release (`v2.0.54`)

> **Binary-Only Release Repository:** This repository publishes verified Android release binaries (`.apk` / `.aab`) and release manifests only (zero source code).  
> **Full Open-Source Code, Documentation & Complete Terms:** **[https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source](https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source)**

---

## Official Android Downloads (`v2.0.54` · `versionCode 54`)

| Package | Details | Download / Verification |
| :--- | :--- | :--- |
| **Android Universal APK** | Android 15 / 16 / 17 supported (`targetSdk 35`, `com.omarvio.browser`) | [Download `omarvio-browser.apk`](https://github.com/omarvio-live/omarvio.browser.apk/releases/latest/download/omarvio-browser.apk) · [Latest Release](https://github.com/omarvio-live/omarvio.browser.apk/releases/latest) |
| **File `SHA-256` Digest** | Verified in [`public/apk-release.json`](./public/apk-release.json) | `2994efd29aa395befbc6d5a921df4804e883f58bb4dca4dcaaba458ab3489ddd` |
| **Signing Cert `SHA-256`** | Locked **OMARVIO GLOBAL LTD.** key | `42:DD:22:7A:2A:34:D5:ED:FB:17:04:89:A4:4D:47:B4:E5:CA:89:4F:AD:3F:A2:59:4B:AA:0F:EE:10:03:AB:41` |
| **Filter Lists Manifest** | Local on-device filter metadata | [`public/filter-lists.json`](./public/filter-lists.json) |
| **Digital Asset Links** | Package & certificate binding | [`public/.well-known/assetlinks.json`](./public/.well-known/assetlinks.json) |

---

## What This Release Provides (Privacy & Engine Scope)
- **100% Direct On-Device Loading:** Websites load directly on your phone with zero OMARVIO proxy servers and zero central user databases.
- **38-Layer Engine-Level Privacy Shields:** Runs network ad/tracker interception (`shouldInterceptRequest`), 8 filter lists, heuristic domain behavior memory, per-site third-party script blocking, bounce-tracking eviction, fingerprinting protection, mixed-content blocking (relaxed only in Compatibility Mode or HTTPS-Only OFF), double-extension download guard, Android TLS cert-change warning (L35), lossless JPEG/PNG EXIF stripping, `allowBackup="false"`, and local Hardware Keystore AES-256-GCM Vault.
- **Web/PWA Sandbox Disclosure:** Due to host browser sandbox limitations, network/script/fingerprint/redirect/storage/live-tracking shields run natively on **Android, Windows, and Linux versions only**—not inside the Web/PWA version. See [`LIMITATIONS.md`](./LIMITATIONS.md).

---

## Documentation, Terms & Source Code
- **Open-Source Organization Repo (Full Source Code, Build Guide & Legal Docs):** [https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source](https://github.com/OMARVIO-Global-Ltd/omarvio-browser-open-source)
- **Platform Scope & Limitations:** [`LIMITATIONS.md`](./LIMITATIONS.md)
- **Data Protection & Privacy Policy:** [`PRIVACY.md`](./PRIVACY.md)
- **Terms & Anti-Tampering Policy:** [`TERMS.md`](./TERMS.md) — Official binaries may not be decompiled, patched, or re-signed; always verify the `SHA-256` fingerprint above.
- **Official Desktop Releases (Windows & Linux):** [https://github.com/omarvio-live/omarvio.browser.desktop](https://github.com/omarvio-live/omarvio.browser.desktop)
- **Official Helpline:** `omarvio@cc.cc` · Web Portal: [https://omarvio-browser.pages.dev](https://omarvio-browser.pages.dev)
