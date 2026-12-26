<div align="center">

<img src="docs/logo.svg" width="104" alt="Digital Xerox logo">

# Digital Xerox

**Print before you arrive.** A campus print and stationery ordering system for students, counter staff and shop admins.

![React](https://img.shields.io/badge/React-18-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-payments-0C2451?logo=razorpay&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-1E3AD6)](LICENSE)

[Live demo](https://kiroknights.gangadharsivaneni.tech/) · [Features](#-features) · [Screenshots](#-screenshots) · [Quick start](#-quick-start) · [API](#-api-overview) · [Deployment](#-deployment)

<img src="docs/screenshots/landing.png" alt="Digital Xerox landing page: Print before you arrive, with a sample order token" width="100%">

</div>

## 💡 The problem

College print counters are slow because everything happens in person: handing over a file, explaining the settings, paying, then waiting. Digital Xerox moves all of that online. A student uploads, configures and pays from their seat, gets a **token**, and walks to the counter only when the order is **ready**.

## ✨ Features

### 🎓 Students
- Upload **PDF, DOCX, JPG or PNG** files, up to 10 documents in one order
- Set copies, **A4 / A3**, black and white or colour, single or double-sided, and a page range
- PDF page counts are read from the file, and the price is calculated on the server
- Add **stationery** (pens, notebooks, record books) to the same order
- Pay online through Razorpay, or choose **cash at counter**
- Live queue, estimated ready time, notifications and order history

### 🧑‍💼 Counter staff
- Live queue with search and status filters
- Preview uploaded documents before printing
- Move orders from **Received → Processing → Ready → Completed**, or reject with a reason
- Verify cash payments at the counter

### 🛠️ Admin
- Dashboard with orders, revenue, turnaround time, rejection rate and orders by hour
- Edit printing rates and manage stationery products and stock
- Manage staff accounts and reset their passwords
- Audit log of admin actions

## 📸 Screenshots

| Upload and configure | Staff queue |
| :---: | :---: |
| <img src="docs/screenshots/student-upload.png" alt="Document upload step"> | <img src="docs/screenshots/staff-queue.png" alt="Staff queue with order tokens"> |
| **Student dashboard** | **Admin overview** |
| <img src="docs/screenshots/student-dashboard.png" alt="Student dashboard with an active order"> | <img src="docs/screenshots/admin-overview.png" alt="Admin overview with orders and service mix"> |

<sub>Captured from a local run with sample orders.</sub>

## 🔄 How an order flows

```mermaid
flowchart LR
  A[Upload file] --> B[Choose print settings]
  B --> C[Server calculates price]
  C --> D{Payment}
  D -->|Razorpay| E[Token issued]
  D -->|Cash at counter| E
  E --> F[Received] --> G[Processing] --> H[Ready] --> I[Completed]
```

## 🧱 Architecture

```mermaid
flowchart LR
  UI[React + TypeScript SPA] -->|REST /api, JWT| API[Express + TypeScript API]
  API --> DB[(JSON data store)]
  API --> FS[(Uploaded documents on disk)]
  API --> RZP[Razorpay or built-in simulator]
```

| Layer | Technology |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, React Router |
| Backend | Node.js, Express 5, TypeScript, Zod, Multer, pdf-lib |
| Security | JWT sessions, bcrypt password hashing, role-based routes, Helmet, rate limiting |
| Payments | Razorpay, with an offline simulator for development |
| Storage | File-based JSON database and a documents folder |
| Testing | Vitest, Supertest, Testing Library |

## 🚀 Quick start

You need **Node.js 20 or newer**.

```bash
git clone https://github.com/gangadhar-sivaneni/digitalxerox.git
cd digitalxerox

# Terminal 1: API on http://localhost:4000
cd backend
npm install
npm run dev

# Terminal 2: web app on http://localhost:5173
cd frontend
npm install
npm run dev
```

No database server and no payment keys are needed: sample data is created on first run and payments are simulated.

### Demo accounts (local development)

| Role | Email | Password |
| --- | --- | --- |
| Student | `gangadhar@mlrit.ac.in` | `demo1234` |
| Staff | `scope@mlrit.ac.in` | `demo1234` |
| Admin | `mlrit@mlrit.ac.in` | `demo1234` |

> These accounts are for local use. Change or remove them before putting the app online.

## ⚙️ Configuration

Copy `backend/.env.example` to `backend/.env`.

| Variable | Purpose |
| --- | --- |
| `PORT` | API port, default `4000` |
| `JWT_SECRET` | Secret used to sign sessions. **Set your own in production** |
| `CORS_ORIGIN` | Frontend origin allowed to call the API |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Enable the real Razorpay gateway |
| `RAZORPAY_MOCK` | `1` forces the simulator, `0` forces live mode |
| `DB_FILE`, `DOC_STORAGE` | Where data and uploads are stored |

## 🔌 API overview

All routes are under `/api`.

| Group | What it does |
| --- | --- |
| `/auth` | Register, log in, profile |
| `/documents` | Upload, list and preview files |
| `/orders` | Quote, create, pay and track orders |
| `/payments` | Razorpay intent, verification and webhook |
| `/queue` | Live queue status |
| `/staff` | Staff queue, status changes, cash verification |
| `/admin` | Overview, pricing, products, staff and audits |

## 📁 Project structure

```text
digitalxerox/
├── backend/
│   ├── src/        routes, services, data store, middleware
│   └── test/       API and pricing tests
└── frontend/
    └── src/        app router, features (student, staff, admin), services
```

## ✅ Testing

```bash
cd backend && npm test && npm run build
cd frontend && npm test && npm run build
```

## ☁️ Deployment

Build both apps with `npm run build`, serve `frontend/dist` as static files and run `backend` with `npm start`. Point `DB_FILE` and `DOC_STORAGE` at a persistent disk, otherwise data is lost on redeploy. See the [AWS EC2 deployment guide](AWS_EC2_DEPLOYMENT_GUIDE.md) and [local setup notes](LOCAL_SETUP.md).

## 🗺️ Roadmap

- [ ] Move from the JSON store to PostgreSQL
- [ ] Store uploads in object storage
- [ ] Add CI for tests and builds

## 🤝 Contributing

Issues and pull requests are welcome. Fork the repository, create a branch, run the tests and open a pull request.

## 📄 License

Released under the [MIT License](LICENSE).

## 👤 Author

**Gangadhar Sivaneni** · [GitHub](https://github.com/gangadhar-sivaneni) · [LinkedIn](https://www.linkedin.com/in/gangadharsivaneni) · [Portfolio](https://www.gangadharsivaneni.tech/)

---

<sub>**Keywords:** digital xerox, online print ordering, campus print shop, document printing management system, print queue, token system, stationery ordering, React, TypeScript, Vite, Node.js, Express, REST API, JWT authentication, role-based access, Razorpay integration, full-stack web application.</sub>
