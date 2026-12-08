# UndoVault

**Fully Private and Local closed tabs manager with smart search & presets, favorites, attractive UI, customization and multi-select.**

UndoVault is a Manifest V3 browser productivity extension built by **Aayush Patel** for **Google Chrome** and **Microsoft Edge**. All closed tab records, search indexing, smart presets, favorites, and customization settings are stored locally on your device with **zero tracking, zero analytics, and zero external tab-history network calls**.

---

## Editions & Capacity

| Feature / Aspect | UndoVault Free | UndoVault Pro (Coming Soon!) |
| :--- | :--- | :--- |
| **Saved Tabs Capacity** | Up to **100 saved tabs** locally | Up to **150,000 saved tabs** locally |
| **Storage Architecture** | Local-only IndexedDB & browser storage | Local-only IndexedDB & browser storage |
| **Tracking & Telemetry** | Zero tracking, zero analytics | Zero tracking, zero analytics |
| **Core Workflow** | Smart search & presets, favorites, multi-select, UI customization | High-volume history, multi-window/tab recovery & power-user controls |

---

## Key Capabilities

* **Local-Only Vault:** Closed tab titles, URLs, timestamps, favorites, presets, and UI preferences stay inside your browser profile.
* **Smart Search & Presets:** Quickly locate recently closed tabs and clear or filter history using convenient presets.
* **Favorites & Multi-Select:** Pin important entries and perform batch actions across multiple selected tabs.
* **Attractive UI & Customization:** Customize appearance and layout preferences directly inside the extension popup.
* **Sensitive Field Safeguards:** During non-sensitive page-state capture for tab restoration, sensitive fields (such as passwords, hidden inputs, files, emails, phone numbers, OTPs, tokens, and card/banking fields) are excluded.

---

## Keyboard Shortcuts

* **Open UndoVault Popup:** `Alt+Shift+T`
* **Restore Last Closed Tab:** `Alt+Shift+Z`

You can view or customize shortcuts anytime at `chrome://extensions/shortcuts` (Chrome) or `edge://extensions/shortcuts` (Edge).

---

## Permissions & Privacy Summary

* **`tabs`:** Detects tab closures, records closed tab metadata locally, and reopens tabs on demand.
* **`storage`:** Persists saved tabs, history state, and user settings locally in the browser.
* **`favicon`:** Resolves site icons locally via the browser's built-in favicon endpoint without external icon servers.
* **`http://*/*` & `https://*/*`:** Allows `content.js` to capture and restore non-sensitive page state (such as scroll position, non-sensitive form values, and video timestamps) when closing and reopening tabs.

For complete details, see the **Privacy Policy** and **Terms of Service** on the UndoVault support portal here: https://ayushpatel50an.github.io/UndoVault/

---

## Support & Voluntary Tips
Shoot me an email for any queries on concern(s) here: 
support.ash.developer@gmail.com

If UndoVault Free helps your daily workflow, you can support ongoing development voluntarily on Ko-fi:

* **Ko-fi:** [https://ko-fi.com/aayushpatel50an](https://ko-fi.com/aayushpatel50an)

---

## License & Ownership

Copyright (c) 2026 Aayush Patel. All rights reserved. Keep private source/build files in a private workspace or private repository rather than exposing internal extension source files publicly.
