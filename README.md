# DukaanSmart — Smart Shop & POS Management App

DukaanSmart is a complete, mobile-first Point of Sale (POS) and shop management Progressive Web App (PWA) designed for Indian shopkeepers. Built with React, TypeScript, Vite, and Firebase, it helps manage daily billing, inventory, customer credit (Udhaar), and supply orders seamlessly.

## Key Features

- **Fast Billing & Checkout:** Quick item selection, cart management, and instant digital receipts.
- **Inventory Management:** Track stock levels, add/edit products, and manage product categories.
- **Udhaar Khata (Credit Ledger):** Maintain customer credit balances, payment history, and pending dues.
- **AI Bill OCR & Barcode Scanner:** Scan product barcodes using the device camera and extract bill details automatically using AI.
- **Supply & Business Dashboard:** Monitor daily sales analytics, business insights, and supplier orders.
- **Multi-Language Support:** Built-in localization support for easy regional use.
- **PWA & Android Ready:** Installable on mobile devices with offline support and ready for APK packaging.

## Tech Stack

- **Frontend:** React, TypeScript, Vite, CSS
- **Backend & Database:** Firebase Authentication, Cloud Firestore
- **Integrations:** AI Bill OCR (Gemini API), Camera Barcode Scanner, PWA Service Worker

## Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd dukaansmart-app
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Copy `.env.example` to `.env` and add your Firebase and AI API credentials.

4. **Run locally:**
   ```bash
   npm run dev
   ```

5. **Build for production:**
   ```bash
   npm run build
   ```
