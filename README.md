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
- **Per-Listing Personal Notes & Cross-Device Sync (`📝`)**: Add, edit, search, and clear personal notes on any listing (viewing times, landlord replies, pros/cons). Your **saved listing list, settings, and notes** automatically sync across devices signed into the same Chrome or Edge account via `chrome.storage.sync`, persist across cache clears, and are included in Markdown, JSON, and CSV exports.
- **Auto-Pin Currently Viewed Listing**: Opening or switching to any Daft.ie listing already in your shortlist immediately pins and highlights it (`👁️ Viewing now`) at the top of the Side Panel so you can inspect its bills, total cost, and notes at a glance.
- **Export for External AI Comparison (`📤`)**: One-click **Copy for AI** (Markdown summary table + detailed evidence + comparison prompt), plus **Markdown**, **JSON**, and Excel-friendly **CSV** downloads.
- **Bilingual UI (English / 简体中文)**: Defaults to **English**; switch instantly between English and Simplified Chinese in Settings (`⚙️`).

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

---

### 简体中文简介

**Irish Rental Assistant（爱尔兰租房助手）** 是一款适用于 Chrome / Edge 的 Daft.ie 租房侧边栏插件（默认英文，可在右上角 `⚙️` 一键切换为简体中文）：
- 扫描 Daft.ie Saved Ads 并支持多页追加；自动识别 Bills（全包/部分包/不含/额外金额）、是否含 Gym、BER 等级与租期避坑标签；
- 按 BER 自动折算电/暖费用并补齐未含 Bills 与 Gym 费用，估算真实月总开销；
- 自动计算并缓存通勤道路距离与预计时长；
- 监听 Daft 网页原生红心按钮，自动同步增删列表；
- 重扫 Saved Ads 时自动清理已租/下架房源（同步从列表和 Daft 收藏夹移除）；
- 支持为每个房源添加个人备注，并通过 `chrome.storage.sync` 同账号跨设备自动同步房源清单、设置与备注（可搜索、清除缓存不丢失、导出自动携带）；
- 点开列表中的任意房源页时，侧边栏自动将该房源置顶高亮并滚回顶部，方便一眼查看详情；
- 支持一键复制 Markdown 给 AI 对比，或导出 MD / JSON / CSV。
