# CV Boost — Delegate Route Passport

A zero-backend, single-page **Route Passport** web app for career fair / CV Boost delegates, reading live stall schedules directly from an Excel workbook (`route_data.xlsx`).

---

## Features

- **Delegate Lookup**: Sign in with a delegate registration number (e.g., `CV_1234` or numeric ID) to load your personalized company stall itinerary.
- **Excel-Backed Scheduling**: Parses `route_data.xlsx` client-side to map delegates, company stalls, time slots, and waitlist status.
- **Interactive Stamp Passport**: Tap completed company stalls to stamp them as visited, with progress persisted in `localStorage` and session cookies.
- **Zero-Backend Deployment**: Pure static HTML/CSS/JS—can be hosted on GitHub Pages, Netlify, or any static file server.

---

## Tech Stack

- **Frontend**: Vanilla HTML5, CSS3, JavaScript
- **Data Parsing**: Client-side Excel (`route_data.xlsx`) parsing

---

## How to Run

1. Serve the folder over HTTP (required for `fetch('route_data.xlsx')` due to browser CORS on `file://` URLs):
   ```bash
   python3 -m http.server 8000
   ```
2. Open `http://localhost:8000` in your browser and enter a delegate ID from `route_data.xlsx`.

---

## What I Built & Learned

- Designed a mobile-friendly passport UI with tactile stamp animations and persistent client-side state (`localStorage` + cookies) so delegates could track their career-fair route without needing a backend database.

---

## License

MIT License — see [LICENSE](LICENSE).
