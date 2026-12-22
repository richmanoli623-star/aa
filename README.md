# Onchain Trading Dashboard

## Run locally

1. Install Node.js (18 or newer).
2. Open a terminal in this project folder.
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
5. Open the local URL printed by Vite (usually http://localhost:5173).

To create a production build, run `npm run build`.

## Responsive layout

The existing dashboard features and page components have been retained. Responsive CSS adapts the layout for desktop, tablet, and mobile widths. On mobile, the desktop sidebar becomes a fixed bottom navigation bar with Home, Markets, Trade, Wallet, and More; More exposes the remaining existing navigation destinations.

## Live market data

The market lists in Home, Markets, and Trade now read from external market-data feeds instead of fixed quote values:

- **Crypto:** Binance public 24-hour ticker REST endpoint for initial/fallback data, plus Binance's public all-market ticker WebSocket stream for continuous updates. No API key is required for these public market-data endpoints.
- **Stocks, Forex, and Metals:** Yahoo Finance chart data, refreshed every 30 seconds through the browser-accessible `proxy.cors.dev` relay because Yahoo's chart endpoint does not provide browser CORS headers.

The UI retains the existing market pairs and names. The Yahoo symbols used for metals are spot currency symbols (`XAUUSD=X`, `XAGUSD=X`, `XPTUSD=X`, `XPDUSD=X`).

**Data limitations:** Binance crypto tickers update continuously. Yahoo Finance data is unofficial, may be delayed, can be rate-limited or change without notice, and is not an exchange-grade licensed feed. The free CORS relay is a third-party service. For production or financial execution, replace the Yahoo adapter with a licensed provider and/or a backend that holds provider credentials. A missing/unavailable quote is displayed as `—`; the app does not silently substitute the old hardcoded quote values.

No private API keys or trading credentials are included in this project.
