# 🚀 TTM Wallet — To The Moon Wallet

A record-keeping crypto wallet built with **vanilla JavaScript, HTML and CSS** — no frameworks, no chart libraries.

---

## 📋 Overview

TTM Wallet lets you keep a record of your crypto purchases and see how your portfolio looks today. It does **not** hold or move any real funds — it is a personal ledger: you log what you bought, and the app values it at current market prices.

All data is stored in the browser (`localStorage`), so it stays on your device and survives page reloads.

---

## ✨ Features

### 📝 Records
- Add a record with date, coin, purchase price and amount
- Coin name autocomplete with filtering by typed letters
- Records table (separate desktop and mobile layouts)
- Reset all data with one click

### 💱 Crypto pairs
- Pairs shown as cards (e.g. `BTC/USDT`) with icon, price and the amount you hold
- Add custom pairs or remove existing ones (with a delete sound)
- Infinite carousel for scrolling through pairs
- Five popular coins preloaded when the list is empty

### 📊 Charts
- **Line chart** — cumulative amount of the selected coin over time (last 14 records)
- **Pie chart** — portfolio split by coin
- Both drawn by hand on the **Canvas API**, scaled for high-DPI displays

### 💰 Live prices
- Coin list and current prices from the **CoinGecko REST API**
- Cached in `localStorage` and refreshed at most once a day
- Total balance in USD calculated from current prices

### 📱 Other
- Responsive design for desktop and mobile
- **Service worker** caches the app so it opens offline
- Welcome screen with CSS keyframe animations and an SVG rocket

---

## 🛠️ Tech Stack

|              |                                              |
| ------------ | -------------------------------------------- |
| Language     | JavaScript (ES modules), HTML5, CSS3         |
| Structure    | OOP — `CryptoPair` and `CryptoNote` classes  |
| Data         | CoinGecko REST API, `localStorage`           |
| Charts       | Canvas API (custom, no libraries)            |
| Offline      | Service worker + Cache API                   |
| Hosting      | GitHub Pages                                 |

---

## 🚀 Getting Started

The app is fully static — no build step and no dependencies.

```
git clone https://github.com/KekichSergich/TTM-Wallet.git
cd TTM-Wallet
```

Serve the folder with any local web server (ES modules and the service worker do not work when opening `index.html` as a file), for example:

```
npx serve .
```

or use the **Live Server** extension in VS Code, then open the address it prints.

---

## 📁 Project Structure

```
├── index.html            # Page layout, modals, welcome screen
├── service-worker.js     # Offline caching
├── css/                  # Styles and modal animations
├── js/
│   ├── components/       # CryptoPair, CryptoNote classes, modal windows
│   ├── actions/          # Adding records
│   ├── charts/           # Line chart and pie chart (Canvas API)
│   ├── storage/          # localStorage helpers, daily price-list refresh
│   ├── table/            # Records table and reset
│   └── utils/            # Autocomplete, balance, carousel, sounds, helpers
├── images/, fonts/, sounds/
├── tests/                # Early chart prototype
└── dokumentace.docx      # Project documentation
```

---

*This project is for educational purposes. Prices come from CoinGecko and are shown for information only.*
