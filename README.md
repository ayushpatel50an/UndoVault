# UndoVault

**Fully Private and Local closed tabs manager with smart search & presets, favorites, attractive UI, customization and multi-select.**

UndoVault is a Manifest V3 browser productivity extension built by **Aayush Patel** for **Microsoft Edge** and **Google Chrome**. All closed tab records, search indexing, smart presets, favorites, and customization settings are stored locally on your device with **zero tracking, zero analytics, and zero external tab-history network calls**.

---

## Install

[![Get it for Microsoft Edge](https://img.shields.io/badge/Microsoft%20Edge-Add--ons%20Store-0078D7?style=for-the-badge&logo=microsoftedge&logoColor=white)](https://microsoftedge.microsoft.com/addons/detail/lcegelfehainobpghhigljpapkhhjmco)
![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Under%20Review-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
[![Support Portal](https://img.shields.io/badge/Support%20%26%20Privacy-Portal-6366F1?style=for-the-badge)](https://ayushpatel50an.github.io/UndoVault/)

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

You can view or customize shortcuts anytime at `edge://extensions/shortcuts` (Edge) or `chrome://extensions/shortcuts` (Chrome).

---

## Permissions & Privacy Summary

* **`tabs`:** Detects tab closures, records closed tab metadata locally, and reopens tabs on demand.
* **`storage`:** Persists saved tabs, history state, and user settings locally in the browser.
* **`favicon`:** Resolves site icons locally via the browser's built-in favicon endpoint without external icon servers.
* **`http://*/*` & `https://*/*`:** Allows `content.js` to capture and restore non-sensitive page state (such as scroll position, non-sensitive form values, and video timestamps) when closing and reopening tabs.

For complete details, see the **Privacy Policy** and **Terms of Service** on the UndoVault support portal: [https://ayushpatel50an.github.io/UndoVault/](https://ayushpatel50an.github.io/UndoVault/)

---

## Support & Voluntary Tips

Have questions, bug reports, or feedback? Reach out anytime via email:

* **Email:** [support.ash.developer@gmail.com](mailto:support.ash.developer@gmail.com)

If UndoVault Free helps your daily workflow, you can voluntarily support ongoing development on Ko-fi:

* **Ko-fi:** [https://ko-fi.com/aayushpatel50an](https://ko-fi.com/aayushpatel50an)

---

## License & Ownership

Copyright © 2026 Aayush Patel. All rights reserved. Keep private source/build files in a private workspace or private repository rather than exposing internal extension source files publicly.
