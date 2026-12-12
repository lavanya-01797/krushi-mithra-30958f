![Krishi Mitra home page](<Screenshot 2026-12-12 210230.png>)
![Krishi Mitra home page](<Screenshot 2026-12-12 210230.png>)
![Krishi Mitra screen 2](<Screenshot 2026-12-12 212723.png>)
![Krishi Mitra screen 3](<Screenshot 2026-12-12 212751.png>)
![Krishi Mitra screen 4](<Screenshot 2026-12-12 212807.png>)
# Krishi Mitra.com — Farmer Friends

A responsive, local-first farmer-to-trader marketplace prototype. The app uses plain HTML, CSS, and JavaScript; no build step, package install, account, or backend is required.

## Run it

Open `index.html` in a modern browser. For best results, serve the folder with a small local web server:

```powershell
py -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Try the flows

- Choose one of seven languages, then choose Farmer or Trader.
- Create a demo account with any name, phone number, and password.
- Traders choose their state and products, then browse farmer listings, view seller details, send an enquiry, place a bid, or create a mock order.
- Farmers choose their state, selling states, products, prices, and quantities. Their listings join the marketplace; the inbox shows incoming enquiries and bids to reply to or accept.
- Open **Ask Krishi AI** in the header or **Krishi AI** in the marketplace navigation to try the local assistant. Choose a crop and state, then ask about crop care, sowing, irrigation, common pest checks, or sample marketplace prices.
- All marketplace records and preferences are stored in this browser's `localStorage`. Use the same browser profile to revisit demo data.

Market prices are illustrative sample values and the price hint is a simple rules-based comparison. Krishi AI is a local preview with built-in responses; it does not connect to a language model, live weather, or live mandi data. Confirm crop protection decisions with a local agriculture expert. The microphone control is a placeholder, and checkout/payment is not connected.

## Files

- `index.html` — app shell
- `style.css` — responsive visual styles
- `app.js` — screens, demo records, and interactions
- `translations.js` — interface strings and translated product labels
- `mandi.html` — standalone sample Mandi Prices page
