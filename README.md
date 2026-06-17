# DSC Manager - Web & Desktop Application

A full-stack application for managing Digital Signature Certificate (DSC) entries, billing, and invoice generation. Built with React, Express.js, PostgreSQL, and Electron.

## 📋 Overview

**DSC Manager** is a modern replacement for Google Sheets-based DSC management system with:
- DSC entry form with auto-increment serial numbers
- Master data database view
- Auto billing module with invoice generation
- PDF invoice export (A4 format)
- Desktop app wrapper for Windows

## 🏗 Architecture

```
dsc-manager/
├── backend/                 # Express.js API
│   ├── src/
│   │   ├── config/         # Database & app config
│   │   ├── routes/         # API endpoints
│   │   ├── controllers/    # Business logic
│   │   ├── models/         # Database models
│   │   ├── middleware/     # Auth, validation
│   │   ├── utils/          # Helpers & utilities
│   │   └── server.js       # Express app entry
│   ├── migrations/         # Database migrations
│   ├── seeds/              # Seed data
│   ├── .env.example        # Environment template
│   ├── package.json
│   └── Dockerfile
├── frontend/               # React app
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/          # Page components
│   │   ├── services/       # API client
│   │   ├── utils/          # Frontend helpers
│   │   ├── context/        # React context
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
├── desktop/                # Electron app
│   ├── main/
│   │   ├── main.js         # Electron main process
│   │   ├── preload.js      # IPC preload script
│   │   └── handlers/       # IPC event handlers
│   ├── package.json
│   └── electron-builder.json
├── docker-compose.yml
├── .github/
│   └── workflows/          # CI/CD pipelines
└── docs/                   # Documentation
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL 13+
- Docker & Docker Compose (optional)

### Development Setup

**1. Clone & Install**
```bash
git clone https://github.com/csrajendrakapase-wq/dsc-manager.git
cd dsc-manager

# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install

# Desktop
cd ../desktop
npm install
```

**2. Setup Environment**
```bash
# Backend
cd backend
cp .env.example .env
# Edit .env with your database credentials
```

**3. Database Setup**
```bash
cd backend
npx sequelize-cli db:create
npx sequelize-cli db:migrate
npx sequelize-cli db:seed:all
```

**4. Run Applications**

**Backend (Terminal 1):**
```bash
cd backend
npm run dev
# Server runs on http://localhost:5000
```

**Frontend (Terminal 2):**
```bash
cd frontend
npm run dev
# App runs on http://localhost:5173
```

**Desktop App (Terminal 3):**
```bash
cd desktop
npm run dev
# Electron window opens with the app
```

### Using Docker

```bash
docker-compose up -d

# Backend runs on http://localhost:5000
# Frontend runs on http://localhost:3000
# PostgreSQL runs on localhost:5432
```

## 📦 Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React 18, Vite, Tailwind CSS, Axios |
| **Backend** | Express.js, Node.js, Sequelize ORM |
| **Database** | PostgreSQL 13+ |
| **Desktop** | Electron, IPC |
| **PDF Export** | PDFKit / Puppeteer |
| **Authentication** | JWT |
| **Validation** | Joi, Express-validator |
| **DevOps** | Docker, Docker Compose |

## 🎯 Features

### DSC Entry Module
- ✅ Auto-generate next Sr. No.
- ✅ Form with all DSC fields
- ✅ Search by applicant name (partial match)
- ✅ Edit & update existing entries
- ✅ Form validation & error handling

### DSC Data Master
- ✅ Tabular view of all entries
- ✅ Advanced search & filter
- ✅ Sort by any column
- ✅ Pagination
- ✅ Export to CSV

### Auto Billing Module
- ✅ Input comma-separated Sr. Nos
- ✅ Auto-generate invoice numbers (NN/FY_TEXT format)
- ✅ Client name & address input
- ✅ Dynamic invoice line items
- ✅ Generate new bills
- ✅ Modify existing bills
- ✅ Update billing status

### PDF Invoice Export
- ✅ A4 format invoice generation
- ✅ Professional header with firm details
- ✅ Line items table with descriptions & amounts
- ✅ Total & GST calculation
- ✅ Download (web) / Save locally (desktop)

## 📚 API Documentation

### Base URL
- Development: `http://localhost:5000/api`
- Production: `https://dsc-manager.com/api`

### Main Endpoints

**DSC Entries**
```
POST   /api/dsc-entries          # Create new entry
GET    /api/dsc-entries          # List all entries
GET    /api/dsc-entries/:id      # Get by ID
PUT    /api/dsc-entries/:id      # Update entry
DELETE /api/dsc-entries/:id      # Delete entry
GET    /api/dsc-entries/search?name=...  # Search by name
```

**Billing**
```
POST   /api/billing/generate     # Generate new bill
GET    /api/billing/invoices     # List invoices
GET    /api/billing/invoices/:id # Get invoice
PUT    /api/billing/invoices/:id # Modify invoice
POST   /api/billing/invoices/:id/pdf  # Generate PDF
```

**Authentication**
```
POST   /api/auth/login           # User login
POST   /api/auth/logout          # User logout
POST   /api/auth/refresh         # Refresh token
```

## 🔐 Authentication

Uses JWT (JSON Web Tokens) with:
- Access token validity: 1 hour
- Refresh token validity: 7 days
- Stored in HTTP-only cookies

## 📁 Database Schema

### Tables
- `users` - User accounts
- `dsc_entries` - Main DSC records
- `invoices` - Generated invoices
- `invoice_items` - Invoice line items
- `audit_logs` - Change tracking

See `backend/migrations/` for detailed schema.

## 🧪 Testing

```bash
# Backend tests
cd backend
npm run test

# Frontend tests
cd frontend
npm run test

# E2E tests (Cypress)
npm run e2e
```

## 📦 Build & Deployment

### Web App
```bash
# Frontend build
cd frontend
npm run build
# Output: dist/

# Docker build
docker build -t dsc-manager-frontend ./frontend
```

### Desktop App (Windows)
```bash
cd desktop
npm run build
# Output: dist/DSC Manager Setup 1.0.0.exe
```

### Backend Deployment
```bash
cd backend
npm run build
# Push to production server
```

## 🔧 Configuration

Edit `backend/.env`:
```env
# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=dsc_manager
DB_USER=postgres
DB_PASSWORD=your_password

# App
NODE_ENV=development
PORT=5000
JWT_SECRET=your_jwt_secret

# Billing
FISCAL_YEAR_TEXT=2026-27
FIRM_NAME=Your Company Name
FIRM_ADDRESS=Your Address
FIRM_GST=Your GST Number

# PDF
PDF_FOOTER_TEXT=Thank you for your business
```

## 📖 Documentation

- [Architecture Guide](./docs/ARCHITECTURE.md)
- [API Reference](./docs/API.md)
- [Database Schema](./docs/DATABASE.md)
- [Deployment Guide](./docs/DEPLOYMENT.md)
- [Contributing Guide](./CONTRIBUTING.md)

## 🤝 Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## 📄 License

MIT License - see [LICENSE](./LICENSE) file.

## 📧 Support

For issues or questions, please open a GitHub issue or contact support@dsc-manager.com

---

**Made with ❤️ for DSC Management**
