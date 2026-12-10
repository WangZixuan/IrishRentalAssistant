# Irish Rental Assistant

A Chrome & Edge (Manifest V3) Side Panel extension for **Daft.ie** apartment hunting. Load your Saved Ads into a persistent side panel, automatically parse **Bills, Gym access, BER ratings, commute distance, and lease restrictions**, estimate true monthly costs, sync with Daft's native heart button, auto-clean rented-out listings, and export everything for AI comparison.

## Features

- **Saved Ads Scanner & Multi-Page Merge**: Automatically scans your Daft.ie Saved Ads (or any listing results page) and supports appending additional pages with one click.
- **Smart Bills & Gym Total Cost Estimation**:
  - Classifies listings into **All Bills Included**, **Partial** (differentiating Bins/Trash, WiFi/Internet, Electricity, Gas/Heating, Water, Parking), **Excluded/Shared**, or **Unknown**, with expandable original text snippets as evidence.
  - Detects **on-site / included gyms** from facilities and descriptions (filtering out "nearby gym" false positives) and estimates an external gym membership fee when none is included.
  - Automatically scales estimated **Electricity & Gas/Heating** costs using the listing's **BER rating (A–G)** relative to a C-rated baseline.
  - Customizable monthly rates in Settings (`⚙️`) with **Whole Rent** and **Room Share** presets, plus sorting by **Est. Total (Bills+Gym)**.
- **Automatic Commute Distance & Caching**: Set your work/university destination and travel mode (Transit, Walking, Bicycling, Driving) to automatically calculate and cache road distance & realistic urban travel times via OpenStreetMap Nominatim + OSRM, with one-click Google Maps route links.
- **Native Daft Heart Button Sync**: Clicking Daft's native heart/favourite button while browsing automatically adds or removes that listing in your Side Panel working list (even if the Side Panel is closed).
- **Auto-Cleanup of Rented / Expired Listings**: Re-scanning your Saved Ads page performs a live availability check (detecting 404/410, redirects, `EXPIRED`, `Let Agreed`, and rented banners) and automatically removes unavailable listings from **both your Side Panel list and Daft.ie's Saved Ads**.
- **BER & Lease Restriction Tags**: Highlights official Irish BER color badges (`A1–G`, `Exempt`) and common gotchas (`Mon–Fri / Digs only`, `Owner Occupied`, `Students Only`, `Single Occupancy`, `No Pets`, `Deposit`, minimum lease, etc.).
- **Export for External AI Comparison (`📤`)**: One-click **Copy for AI** (Markdown summary table + detailed evidence + comparison prompt), plus **Markdown**, **JSON**, and Excel-friendly **CSV** downloads.
- **Bilingual UI (English / 简体中文)**: Defaults to **English**; switch instantly between English and Simplified Chinese in Settings (`⚙️`).

## Installation (Chrome / Edge)

1. Open your browser's extensions page:
   - **Chrome**: `chrome://extensions/`
   - **Edge**: `edge://extensions/`
2. Enable **Developer mode**.
3. Click **Load unpacked** and select this project folder.
4. Pin **Irish Rental Assistant** to your toolbar for quick access to the Side Panel.

## Quick Start

1. Sign in to [daft.ie](https://www.daft.ie/) and open your **Saved Ads** page (`https://www.daft.ie/my-daft/saved-ads`).
2. Click the extension icon to open the **Side Panel**.
3. Click **🔍 Scan Saved Ads** (auto-scans on first open when your list is empty).
   - If you have multiple pages of Saved Ads, go to the next page and click **➕ Append Page**.
   - Re-clicking **🔍 Scan Saved Ads** later live-checks availability and automatically cleans up rented/expired listings from both the list and Daft.ie.
4. Open **⚙️ Settings** to:
   - Switch language (**English** / **简体中文**).
   - Set your **Commute Destination** and travel mode.
   - Adjust monthly baseline rates for uncovered Bills & Gym (or pick **Whole Rent** / **Room Share** presets).
5. Open **📤 Export** to copy a structured Markdown comparison for ChatGPT / Claude / Copilot, or download `.md`, `.json`, or `.csv`.

## Project Structure

- `manifest.json` — Manifest V3 configuration, permissions, and content script registration.
- `background.js` — Opens Side Panel and syncs native heart clicks to the working list.
- `content.js` — On-demand scanner for Daft.ie Saved Ads and search result pages.
- `heart_watcher.js` — Listens for real user clicks on Daft.ie's native heart/save buttons.
- `lib/parser.js` — Parses `__NEXT_DATA__` / HTML for bills, gym, BER, restrictions, coordinates, status, and cost estimation.
- `lib/commute.js` — Nominatim geocoding, OSRM road distance, urban duration estimation, and local caching.
- `lib/exporter.js` — Markdown, JSON, and UTF-8 BOM CSV exporters.
- `lib/i18n.js` — English & Simplified Chinese localization strings and dynamic formatters.
- `lib/storage.js` — Local caching (24h TTL for listings), settings, and working list persistence.
- `sidepanel/` — Side Panel UI (`sidepanel.html`, `sidepanel.css`, `sidepanel.js`).

---

### 简体中文简介

**Irish Rental Assistant（爱尔兰租房助手）** 是一款适用于 Chrome / Edge 的 Daft.ie 租房侧边栏插件（默认英文，可在右上角 `⚙️` 一键切换为简体中文）：
- 扫描 Daft.ie Saved Ads 并支持多页追加；自动识别 Bills（全包/部分包/不含/额外金额）、是否含 Gym、BER 等级与租期避坑标签；
- 按 BER 自动折算电/暖费用并补齐未含 Bills 与 Gym 费用，估算真实月总开销；
- 自动计算并缓存通勤道路距离与预计时长；
- 监听 Daft 网页原生红心按钮，自动同步增删列表；
- 重扫 Saved Ads 时自动清理已租/下架房源（同步从列表和 Daft 收藏夹移除）；
- 支持一键复制 Markdown 给 AI 对比，或导出 MD / JSON / CSV。
