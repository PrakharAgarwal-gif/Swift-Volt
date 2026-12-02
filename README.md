# Swift-Volt — EV Dealer & Admin Management Platform

A full-stack B2B electric scooter dealer management and operations web application built with **Next.js**, **Express**, **Prisma ORM**, and **Socket.io**.

🌐 **Live Frontend Demo:** [frontend-beige-eight-85.vercel.app](https://frontend-beige-eight-85.vercel.app)

---

## Overview

**Swift-Volt** connects an EV manufacturer's administrative team with its dealer network in a unified portal. Administrators can manage scooter models, company stock, spare parts, dealer onboarding, and warranty claims, while dealers can browse the catalog, place orders, scan vehicle QR codes, manage customers, and generate invoices.

---

## Problem Statement

Electric vehicle distribution networks often manage dealer orders, vehicle inventory movements, spare part requests, warranty claims, and billing across disconnected spreadsheets. Swift-Volt centralizes inventory tracking, order approvals, invoicing, and audit logging into one role-based dashboard.

---

## Features

- **Role-Based Authentication (`ADMIN` & `DEALER`):** JWT-authenticated login and role-scoped dashboard routes.
- **Inventory & Scooter Catalog Management:** Track company stock, reserved/dispatched stock, dealer stock (`DealerInventory`), reorder levels, and `InventoryMovement` history.
- **Dealer Order & Quick-Order Workflows:** Dealers submit scooter and spare-part orders; admins approve, update statuses, and track fulfillment.
- **Billing, Invoicing & Exports:** Generate customer invoices (`CustomerInvoice`) and export order reports in **Excel** (`exceljs`) and **PDF** (`pdfkit`).
- **Warranty & QR Scanner Support:** Vehicle and warranty claim tracking plus browser QR scanning via `html5-qrcode`.
- **Real-Time Notifications & Audit Logs:** Live event notifications via **Socket.io**, email hooks via **Nodemailer** (when SMTP is configured), and an admin audit log view.
- **AI Assistant Endpoint (`/api/ai/chat`):** Backend chat endpoint wired to the OpenAI SDK (requires a valid `OPENAI_API_KEY` environment variable).

---

## Technology Stack

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS, Axios, Recharts, `html5-qrcode`, `js-cookie`, Socket.io Client, Lucide Icons
- **Backend:** Node.js, Express, Prisma ORM, `bcrypt`, `jsonwebtoken`, Socket.io, `pdfkit`, `exceljs`, `nodemailer`, `openai`
- **Database:** SQLite (`dev.db` via Prisma for local setup; configurable via `DATABASE_URL`)
- **Containerization:** Docker & Docker Compose (`docker-compose.yml`)

---

## Architecture

```text
Next.js Frontend (Port 3000 / 3005 in dev)
   │  REST API (Axios + JWT) & Socket.io
   ▼
Express Backend API (Port 3001)
   ├── Auth & RBAC (ADMIN / DEALER)
   ├── Inventory, Scooters & Spare Parts
   ├── Orders, Quick Orders & Invoices (PDFKit / ExcelJS)
   ├── Warranties, Customers & Audit Logs
   └── Optional Integrations (SMTP / OpenAI API)
   │
   ▼
Prisma ORM ──► SQLite (local) / PostgreSQL (configurable)
```

---

## Project Structure

```text
Swift-Volt/
├── docker-compose.yml            # Containerized backend & frontend setup
├── SwiftVolt-Production.bat      # Windows batch launcher
├── package.json                  # Root helper scripts for backend
├── backend/
│   ├── Dockerfile
│   ├── server.js                 # Express + Socket.io API server
│   ├── seed.js                   # Sample admin, dealers, scooters & stock seeder
│   ├── .env.example              # Environment variable template
│   ├── prisma/schema.prisma      # 16 database models
│   └── test_*.js                 # E2E, inventory, and invoice test scripts
└── frontend/
    ├── Dockerfile
    ├── package.json
    └── src/app/                  # Login, public catalog, and /dashboard/* modules
```

---

## Prerequisites

- **Node.js** v20+ and **npm**
- *(Optional)* **Docker Desktop** if running via `docker-compose.yml`

---

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/PrakharAgarwal-gif/Swift-Volt.git
   cd Swift-Volt
   ```

2. **Install backend and frontend dependencies:**
   ```bash
   cd backend
   npm install

   cd ../frontend
   npm install
   ```

---

## Configuration

Copy `backend/.env.example` to `backend/.env` and customize values for your environment (never commit real secrets):

```env
DATABASE_URL="file:./dev.db"
PORT=3001
JWT_SECRET="replace-with-a-strong-random-secret"

# Optional integrations
OPENAI_API_KEY="your_openai_api_key_here"
SMTP_HOST="smtp.gmail.com"
SMTP_PORT=587
SMTP_USER="your_email@gmail.com"
SMTP_PASS="your_app_password"
ADMIN_EMAIL="admin@swiftvolt.com"
```

> **Security Note:** Update `JWT_SECRET` in `backend/.env` and `docker-compose.yml` before deploying to any public or shared environment.

---

## Running the Project

### Option A: Local Development (Windows PowerShell)

**1. Initialize Prisma and seed sample data:**
```powershell
cd backend
npx prisma generate
npx prisma db push
node seed.js
npm start
```

**2. Start the frontend (in a new terminal):**
```powershell
cd frontend
npm run dev
```

- Frontend runs on `http://localhost:3005` (per `frontend/package.json` dev script) or `http://localhost:3000` in production build.
- Backend API runs on `http://localhost:3001`.
- Demo seeded logins: `admin@swiftvolt.com` / `admin123` (Admin) and `john@abcmotors.com` / `dealer123` (Dealer).

### Option B: Docker Compose
```bash
docker-compose up --build
```

---

## Screenshots

*(Screenshots of the Admin Overview, Dealer Inventory, Order Workflow, and PDF Invoice views can be added under `docs/screenshots/`.)*

---

## Testing

The `backend/` folder includes functional verification scripts (`test_e2e_flow.js`, `test_inventory.js`, `test_admin_inventory.js`, `test_invoice.js`) that run against a running backend on port `3001`:

```powershell
cd backend
node test_e2e_flow.js
```

---

## Future Improvements

- Remove committed SQLite `.db` files from Git history and track only `schema.prisma` + `seed.js`
- Enforce required `JWT_SECRET` via environment variables without hardcoded fallback strings
- Add automated unit/integration test runner configuration in `backend/package.json`
- Remove duplicate incomplete `Swift-Volt-frontend` repository

---

## Author

**Prakhar Agarwal**  
B.Tech Computer Science Engineering (DevOps Specialisation) — Bennett University

---

## Connect

- **GitHub:** [github.com/PrakharAgarwal-gif](https://github.com/PrakharAgarwal-gif)
- **LinkedIn:** [linkedin.com/in/prakhar-agarwal-86b130203](https://www.linkedin.com/in/prakhar-agarwal-86b130203/)
