# TrustBox 🔐
### Enterprise-Grade Secure Digital Locker Platform

> A production-ready full-stack document management platform with multi-layer authentication, AES-256 encryption, Role-Based Access Control, and tokenized secure sharing — built as a self-hostable alternative to DigiLocker for private organizations.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React.js-61DAFB?style=flat&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [API Endpoints](#api-endpoints)
- [Security Implementation](#security-implementation)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Team](#team)

---

## Overview

TrustBox is a full-stack secure document management platform that goes beyond traditional authentication systems. It provides a complete security infrastructure for organizations that need encrypted file storage, granular access control, and auditable document sharing — without relying on third-party black-box solutions.

**The problem it solves:**
Most document storage systems expose raw file paths, store passwords insecurely, rely on single-factor authentication, and offer no granular access control. TrustBox addresses every one of these gaps at the engineering layer.

---

## Features

### Authentication & Security
- JWT stateless authentication with access + refresh token rotation
- TOTP-based Two-Factor Authentication via Google Authenticator (RFC 6238)
- bcrypt password hashing with salt rounds
- Role-Based Access Control — User, Admin, Verifier
- Tiered rate limiting — 10/50/100 requests per 15 minutes per route category
- Input sanitization across all endpoints

### Document Management
- Secure document upload with MIME type validation and size enforcement
- View, search, categorize, and delete documents
- UUID-based filename generation — raw file paths never exposed
- File download via server-side streaming

### Encrypted Notes
- AES-256-CBC encryption with per-record IV generation
- Zero plain-text persistence in database
- User-scoped retrieval with server-side decryption

### Secure Sharing
- Tokenized share links via `crypto.randomBytes(32)`
- Configurable expiry controls
- Manual revocation support
- No raw file path exposure to recipients

### Admin Dashboard
- User management and file oversight
- Real-time metrics — storage usage, document count, active links
- Force delete and access revocation capabilities

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend Runtime | Node.js |
| Backend Framework | Express.js |
| Frontend | React.js |
| Database | MongoDB + Mongoose ODM |
| Authentication | JWT (jsonwebtoken) |
| Password Hashing | bcrypt |
| 2FA | otplib (TOTP — RFC 6238) |
| Encryption | Node.js crypto (AES-256-CBC) |
| File Uploads | Multer |
| Rate Limiting | express-rate-limit |
| Environment Config | dotenv |
| API Testing | Postman |

---

## System Architecture

```
Client (React.js)
        │ HTTPS
        ▼
   API Gateway
  Rate Limiting · Input Sanitization
        │
   ┌────┴────┐
   ▼         ▼
Auth       Document
Service    Service
JWT·bcrypt Upload·View
TOTP·RBAC  Delete·Search
   │         │
   ▼         ▼
Encrypted  Secure Link
Notes      Sharing
AES-256    Token+Expiry
   │         │
   └────┬────┘
        ▼
    MongoDB
users · documents · notes · sharedlinks
        │
        ▼
  File Storage
  Multer → /uploads → AWS S3 (planned)
        │
        ▼
  Security Layer
JWT · TOTP · RBAC · bcrypt · Rate Limit
        │
        ▼
  Admin Dashboard
User Mgmt · Analytics · File Oversight
```

---

## Project Structure

```
TrustBox/
├── server/
│   ├── index.js                      # Entry point — Express server setup
│   ├── .env                          # Environment variables
│   ├── package.json
│   │
│   ├── config/
│   │   └── db.js                     # MongoDB connection via Mongoose
│   │
│   ├── models/
│   │   ├── User.js                   # User schema — auth, roles, TOTP secret
│   │   ├── Document.js               # Document schema — metadata, owner, category
│   │   ├── Note.js                   # Note schema — encrypted content + IV
│   │   └── SharedLink.js             # Share link schema — token, expiry, revocation
│   │
│   ├── routes/
│   │   ├── auth.routes.js            # /api/auth — register, login, 2FA, refresh
│   │   ├── document.routes.js        # /api/documents — upload, view, search, delete
│   │   ├── note.routes.js            # /api/notes — create, fetch, delete
│   │   └── share.routes.js           # /api/share — generate, access, revoke
│   │
│   ├── controllers/
│   │   ├── auth.controller.js        # Registration, login, TOTP, refresh logic
│   │   ├── document.controller.js    # Upload handling, retrieval, deletion
│   │   ├── note.controller.js        # Note encryption, storage, retrieval
│   │   └── share.controller.js       # Token generation, expiry validation
│   │
│   ├── middleware/
│   │   ├── auth.middleware.js        # JWT verification on protected routes
│   │   ├── rbac.middleware.js        # Role enforcement — User, Admin, Verifier
│   │   ├── upload.middleware.js      # Multer config — type validation, UUID naming
│   │   └── rateLimit.middleware.js   # Tiered rate limiting per route category
│   │
│   └── utils/
│       ├── jwt.utils.js              # Generate and verify access/refresh tokens
│       ├── totp.utils.js             # TOTP generation and validation via otplib
│       ├── encrypt.utils.js          # AES-256-CBC encrypt/decrypt with IV
│       └── token.utils.js            # Secure share token generation
│
├── client/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Login.jsx             # Login form with TOTP verification step
│   │   │   ├── Register.jsx          # Registration form
│   │   │   ├── Dashboard.jsx         # Storage usage, metrics, recent uploads
│   │   │   ├── Documents.jsx         # Document list, upload, search, delete
│   │   │   ├── Notes.jsx             # Encrypted notes UI
│   │   │   ├── SharedLinks.jsx       # Active share links management
│   │   │   └── AdminPanel.jsx        # Admin — user management, file oversight
│   │   │
│   │   ├── components/
│   │   │   ├── Navbar.jsx            # Role-aware navigation
│   │   │   ├── UploadModal.jsx       # Drag and drop file upload modal
│   │   │   ├── DocumentCard.jsx      # Document display with share/delete
│   │   │   ├── NoteCard.jsx          # Encrypted note display card
│   │   │   └── ProtectedRoute.jsx    # Route guard — JWT + role verification
│   │   │
│   │   ├── api/
│   │   │   └── axios.js              # Axios instance — base URL, auth headers
│   │   │
│   │   └── context/
│   │       └── AuthContext.jsx       # Global auth state — user, token, role
│
├── uploads/                          # Local file storage (Multer destination)
├── .gitignore
└── README.md
```

---

## API Endpoints

### Auth Routes `/api/auth`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/register` | Register new user | Public |
| POST | `/login` | Login with email + password | Public |
| POST | `/verify-totp` | Submit TOTP 2FA code | Public |
| POST | `/refresh` | Get new access token | Public |
| POST | `/logout` | Revoke refresh token | Protected |
| GET | `/totp-setup` | Get QR code for authenticator setup | Protected |

### Document Routes `/api/documents`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/upload` | Upload a new document | Protected |
| GET | `/` | Fetch all own documents | Protected |
| GET | `/search?q=` | Search by name or category | Protected |
| DELETE | `/:id` | Delete a document | Protected |
| GET | `/:id/download` | Download a document | Protected |

### Note Routes `/api/notes`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/` | Create encrypted note | Protected |
| GET | `/` | Fetch all decrypted notes | Protected |
| DELETE | `/:id` | Delete a note | Protected |

### Share Routes `/api/share`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/:id` | Generate tokenized share link | Protected |
| GET | `/:token` | Access document via share token | Public |
| DELETE | `/:token` | Revoke an active share link | Protected |

### Admin Routes `/api/admin`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/users` | Fetch all registered users | Admin only |
| DELETE | `/users/:id` | Delete a user account | Admin only |
| GET | `/documents` | View all documents across users | Admin only |
| DELETE | `/documents/:id` | Force delete any document | Admin only |
| GET | `/stats` | Dashboard stats — users, storage, uploads | Admin only |

---

## Security Implementation

### Authentication Flow
```
1. Register     → password hashed with bcrypt (salt rounds: 10)
2. Login        → bcrypt.compare() verifies password
3. 2FA prompt   → tempToken issued if TOTP enabled
4. TOTP verify  → otplib validates 6-digit code against secret
5. Success      → accessToken (15 min) + refreshToken (7 days) issued
6. Protected    → auth middleware verifies accessToken on every request
7. Expiry       → refresh endpoint issues new accessToken
8. Logout       → refreshToken deleted from database
```

### Encryption
```
Algorithm  : AES-256-CBC
IV         : Random 16 bytes generated per record
Storage    : encryptedContent + iv stored in MongoDB
Key        : ENCRYPTION_KEY from environment variables
Guarantee  : Same plain text → different cipher text every time
```

### RBAC Middleware
```
User      → Upload/view/delete own documents and notes
Admin     → Manage all users, view all files, revoke links
Verifier  → Verify official documents only
```

### Rate Limiting
```
Auth routes      → 10 requests / 15 minutes  (brute-force prevention)
Document routes  → 50 requests / 15 minutes  (abuse prevention)
Global fallback  → 100 requests / 15 minutes
```

---

## Getting Started

### Prerequisites
- Node.js v18+
- MongoDB (local or Atlas)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/Anshika-111105/Full-stack-Auth-System.git
cd Full-stack-Auth-System

# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install
```

### Running the Application

```bash
# Start backend (from /server)
npm run dev

# Start frontend (from /client)
npm run dev
```

Backend runs on `http://localhost:5000`
Frontend runs on `http://localhost:3000`

---

## Environment Variables

Create a `.env` file in the `/server` directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_access_secret
JWT_REFRESH_SECRET=your_jwt_refresh_secret

ENCRYPTION_KEY=your_32_byte_aes_encryption_key

CLIENT_URL=http://localhost:3000
```

> Never commit your `.env` file. It is included in `.gitignore`.

---

## Testing

All endpoints validated using Postman.

| Test | Status |
|---|---|
| User Registration & Login | ✅ Pass |
| JWT Authentication & Authorization | ✅ Pass |
| Password Hashing (bcrypt) | ✅ Pass |
| Two-Factor Authentication (TOTP) | ✅ Pass |
| Document Upload API (Multer) | ✅ Pass |
| RBAC — User, Admin, Verifier | ✅ Pass |
| Edge Cases — Expired Tokens, Invalid TOTP | ⚠️ Partial |

---

## Deliverables Status

| Deliverable | Status |
|---|---|
| Backend Authentication System | ✅ Complete |
| Password Security (bcrypt) | ✅ Complete |
| Two-Factor Authentication (TOTP) | ✅ Complete |
| Database Design (MongoDB + Mongoose) | ✅ Complete |
| Role-Based Access Control | ✅ Complete |
| Document Management APIs | ✅ Complete |
| Encrypted Notes System | ✅ Complete |
| Secure Link Sharing | ✅ Complete |
| Rate Limiting & Input Sanitization | ✅ Complete |
| API Testing (Postman) | ✅ Complete |
| Frontend Dashboard (React.js) | 🔄 In Progress |
| Admin Dashboard | 🔄 In Progress |
| API Documentation | 🔄 In Progress |
| Final Security Audit | 🔄 In Progress |
| Production Deployment | ⏳ Pending |

---

## Team

**Team Name:** Code_Clash

| Name | Role | Responsibility |
|---|---|---|
| Anshika Saklani | Team Lead | Backend architecture, Auth system, RBAC, Encrypted notes |
| Ayush Chand | Backend + Testing | File system, APIs, Secure sharing, Postman testing |
| Akriti Rawat | Frontend | React.js UI, Dashboard, API integration |
| Rakhi Bisht | Database + Config | MongoDB schemas, File handling, Environment config |

---

## Future Improvements

- AWS S3 integration for scalable cloud file storage
- Document versioning with restore capability
- Full-text search via MongoDB Atlas Search
- In-browser PDF and image preview
- Automated document and link expiry
- Audit logs for compliance tracking
- Multi-tenant architecture for enterprise deployments
- End-to-end client-side encryption (zero-knowledge)
- React Native mobile application

---

## License

This project was built as part of the B.Tech CSE curriculum at **Graphic Era Hill University, Dehradun**.

---

> *"The features are the canvas. The security architecture is the actual project."*
