# Privacy Policy — Irish Rental Assistant

**Last updated:** December 17, 2026

**Irish Rental Assistant** is a browser extension that helps users analyze and organize rental listings on Daft.ie. Your privacy is important to us, and this extension is designed to operate locally in your browser without any backend servers or user accounts.

## 1. Data Stored Locally & Browser Sync

All data used by Irish Rental Assistant is stored in your browser's built-in extension storage (`chrome.storage.local` and `chrome.storage.sync`) and is never transmitted to the developer:

- **Extension settings**: Language preference, commute destination address, travel mode, and custom monthly bill/gym estimation rates (`chrome.storage.sync`).
- **Working list & listing cache**: A lightweight listing index (IDs, URLs, titles, listed prices) is stored in `chrome.storage.sync` so your shortlist stays in sync across devices signed into the same Chrome or Edge profile; full parsed public listing metadata (price, bills summary, BER rating, gym availability, lease restrictions, coordinates) is cached locally in `chrome.storage.local` for up to 24 hours to reduce redundant requests.
- **Commute cache**: Cached geocoded coordinates and calculated distances/durations to avoid repeated lookups (`chrome.storage.local`).
- **Personal listing notes**: Optional notes you write for individual listings are stored in `chrome.storage.sync` so your browser can sync them across devices signed into the same Chrome or Edge profile (if browser extension sync is enabled).

You can clear all cached data at any time by clicking the **Clear Cache (🗑️)** button in the extension Side Panel, or by uninstalling the extension.

## 2. External Network Requests

Irish Rental Assistant only makes network requests necessary for its core features:

- **Daft.ie (`https://www.daft.ie/*`, `https://daft.ie/*`)**: Fetches listing pages that you explicitly scan or favourite so the extension can extract bills, BER, gym, and lease details locally in your browser.
- **OpenStreetMap Nominatim (`https://nominatim.openstreetmap.org/*`)** & **OSRM (`https://router.project-osrm.org/*`)**: Used **only** when you enter a commute destination in Settings, to geocode the destination address and calculate road distances between listings and your destination. No personal identifiers are attached to these requests.

## 3. Data Collection, Tracking & Third Parties

- We **do not** collect, sell, rent, or share personal data.
- We **do not** use analytics, telemetry, advertising SDKs, or third-party tracking scripts.
- We **do not** operate any remote server that receives your browsing history or saved listings.

## 4. Permissions Justification

- `sidePanel`: Displays the extension interface in the browser's Side Panel.
- `activeTab`, `scripting`, `tabs`: Reads public listing links on the active Daft.ie tab when you click Scan, syncs with Daft's native heart button, and optionally unsaves rented/expired listings on your Saved Ads page when re-scanning.
- `storage`: Persists your settings, lightweight saved listing list, and personal notes in `chrome.storage.sync` (for browser-managed cross-device sync), and caches parsed listing details and commute data locally in `chrome.storage.local`.

## 5. Contact

If you have questions or concerns about this Privacy Policy, please open an issue on the project repository:
https://github.com/WangZixuan/IrishRentalAssistant/issues
