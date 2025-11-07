# PharmaChain - Pharmaceutical Supply Chain Monitoring

PharmaChain is a single-file, production-grade web application for real-time, tamper-evident monitoring of pharmaceutical shipments. It's built with **zero external frameworks** (using pure "vanilla" JavaScript) and provides end-to-end visibility, cryptographic integrity checks, and a live dashboard.

The application is designed to be fully self-contained and can run in two modes:
1.  **Mock Mode:** No internet or database required. Uses an in-browser data simulator.
2.  **Live Mode:** Connects to a real **Supabase** (Postgres) backend for authentication, a live database, and real-time subscriptions.



## 🚀 Key Features

* **Dual Mode System:** Toggle between `MOCK` mode (for demo) and `LIVE` mode (for production) at any time.
* **Real-time Dashboard:** A comprehensive dashboard featuring:
    * **Live Map:** (via Leaflet.js) Plots all active shipments in real-time.
    * **Live Chart:** (via Chart.js) Plots incoming temperature sensor data.
    * **KPI Cards:** Key metrics like Active Shipments, Temp Alerts, and Tamper Alerts.
    * **Live Event Timeline:** A feed of the latest events (e.g., `TEMP_ALERT`, `TAMPER`).
* **Cryptographic Integrity:** Implements a client-side **SHA-256 hash-chain** on the event log. A "Verify Hash" button allows an auditor to confirm that the event history has not been tampered with.
* **Authentication:** Full auth flow (Login, Signup, Password Reset) using Supabase Auth. Signup includes role-based metadata (e.g., FDA, Manufacturer).
* **Live Tracker Page:** A separate view (`/tracker`) that uses the browser's **Geolocation API** to simulate a real IoT device and send live sensor data to the backend.
* **Zero Frameworks:** Built with pure, modern JavaScript (ES Modules), HTML5, and CSS3. This makes it extremely lightweight, fast, and easy to deploy.
* **Accessible & Responsive:** Designed with accessibility (WCAG AA-minded) and a mobile-first, responsive layout.

## 🛠 Tech Stack

* **Frontend:** HTML5, CSS3 (with Design Tokens/Variables), Vanilla JavaScript (ESM)
* **Backend (Live Mode):** [Supabase](https://supabase.com/)
    * **Database:** Supabase Postgres
    * **Auth:** Supabase Auth
    * **Realtime:** Supabase Realtime Channels
* **Libraries (via CDN):**
    * [Leaflet.js](https://leafletjs.com/) for interactive maps
    * [Chart.js](https://www.chartjs.org/) for data visualization

## ⚙️ Setup & Installation

You can run this project in two ways:

### 1. Mock Mode (Easy Demo)

**No setup is required.**

1.  Open the `index.html` file in any modern web browser.
2.  The app will start in `MOCK` mode by default.
3.  Click the "**Try Demo (Mock)**" button to be taken to the dashboard.
4.  The dashboard will automatically populate with simulated data from an in-browser generator. The map will show mock shipments moving around Chennai.

### 2. Live Mode (Supabase Setup)

To connect the app to a real backend, follow these steps:

#### Step 1: Create a Supabase Project

1.  Go to [supabase.com](https://supabase.com/) and create a new project.
2.  In your project dashboard, go to the **API Settings** (the API icon in the left sidebar).
3.  Find your **Project URL** and `anon` (public) **API Key**.

#### Step 2: Update the Config

In the `index.html` file, find the `CONFIG` object inside the `<script type="module">` tag (around line 1080).

Replace the placeholder URL and Key with your own:

```javascript
/* =========================
    config.js
    ========================= */
const CONFIG = {
    SUPABASE_URL: 'YOUR_SUPABASE_PROJECT_URL',       // <-- PASTE YOUR URL HERE
    SUPABASE_ANON_KEY: 'YOUR_SUPABASE_ANON_KEY',    // <-- PASTE YOUR ANON KEY HERE
    DEFAULT_MODE: localStorage.getItem('pharmachain:mode') || 'MOCK', // 'MOCK' | 'LIVE'
    // ... other config
};