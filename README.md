# Property Auction Platform

Admin portal for managing property auctions and bidder registrations at MSIL.

## Tech Stack

- **Frontend:** React 18, React Router 6, Bootstrap 5
- **HTTP Client:** Axios
- **Build Tool:** Vite
- **Mock API:** JSON Server

## Project Structure

```
src/
├── components/         # Reusable UI components
│   ├── Navbar.jsx
│   ├── PropertyDetailsCard.jsx
│   ├── PropertyDetailsForm.jsx
│   └── ProtectedRoute.jsx
├── context/            # Global state (Auth)
│   └── AuthContext.jsx
├── pages/              # Page-level components
│   ├── Home.jsx
│   ├── Login.jsx
│   ├── admin/          # System Admin pages
│   │   ├── AuctionList.jsx
│   │   ├── CreateAuction.jsx
│   │   └── EditAuction.jsx
│   └── manager/        # Bidder Manager pages
│       ├── BidderList.jsx
│       ├── BidderRegistration.jsx
│       └── EditBidder.jsx
├── services/           # API layer
│   └── api.js
├── App.jsx
├── App.css
└── main.jsx
```

## Getting Started

### Prerequisites

- Node.js (v18+)
- npm

### Installation

```bash
npm install
```

### Running Locally

Start the mock API server and dev server in separate terminals:

```bash
# Terminal 1 — Mock API (port 3001)
npm run server

# Terminal 2 — Frontend (port 5173)
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

## Mock API (`db.json`)

> **Note:** `db.json` is used only for local development with [JSON Server](https://github.com/typicode/json-server). It provides mock REST endpoints (`/auctions`, `/bidders`) so the frontend can be developed and tested independently. In production, these endpoints will be replaced by real backend APIs. The base URL is configured in `src/services/api.js`.

## Features

### Create Auction (Admin)
- Property ID (auto-generated)
- Property Name, Address, Configuration
- Property Photos (max 3, compressed)
- Property Size, Age, Floor
- Reserve Price
- Start Date, End Date
- Extend End Date functionality

### Register Bidder (Manager)
- Bidder Type: Buyer / Broker
- Name, Contact, Address, Email
- PAN No., Aadhar No.
- If Broker — Buyer Name, Phone, Email, Aadhar, PAN
- Properties Interested (multi-select)

## Roles

| Role    | Login Path       | Access                          |
|---------|------------------|---------------------------------|
| Admin   | `/admin/login`   | Create/Edit Auctions            |
| Manager | `/manager/login` | Register/Edit Bidders           |
