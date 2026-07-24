# 🚗 Rydify - Production-Grade Vehicle Rental & Fleet Management Platform

[![Node.js](https://img.shields.io/badge/Node.js-v18%2B-green.svg?style=flat-square&logo=node.js)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-v19.0-blue.svg?style=flat-square&logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-v8.0-purple.svg?style=flat-square&logo=vite)](https://vitejs.dev/)
[![Express](https://img.shields.io/badge/Express-v4.21-lightgrey.svg?style=flat-square&logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%20v9-emerald.svg?style=flat-square&logo=mongodb)](https://mongoosejs.com/)
[![License](https://img.shields.io/badge/License-ISC-brightgreen.svg?style=flat-square)](LICENSE)

**Rydify** is a full-stack, enterprise-grade vehicle rental and fleet management web application built with the MERN stack (MongoDB, Express.js, React 19, Node.js). Designed to cater to multi-role ecosystems, Rydify seamlessly connects vehicle owners/dealers, customers seeking vehicle rentals, and platform administrators.

With real-time booking processing, automated HTML email notifications, role-based JWT authentication via HTTP-only cookies, side-by-side vehicle comparison, and robust administrative control, Rydify provides an end-to-end digital solution for modern vehicle rental marketplace operations.

---

## 📋 Table of Contents

- [Key Features](#-key-features)
  - [👤 Customer / End-User Portal](#-customer--end-user-portal)
  - [🚗 Dealer / Vehicle Owner Portal](#-dealer--vehicle-owner-portal)
  - [🛡️ Admin Control Center](#️-admin-control-center)
  - [🌐 Public Exploration Portal](#-public-exploration-portal)
- [Architecture & Design System](#-architecture--design-system)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Database Schema & Models](#-database-schema--models)
- [API Architecture & Endpoints](#-api-architecture--endpoints)
  - [Public & Index Routes (`/api/v1`)](#public--index-routes-apiv1)
  - [User Routes (`/api/v1/user`)](#user-routes-apiv1user)
  - [Dealer Routes (`/api/v1/dealer`)](#dealer-routes-apiv1dealer)
  - [Admin Routes (`/api/v1/admin`)](#admin-routes-apiv1admin)
- [Getting Started & Installation](#-getting-started--installation)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#1-backend-setup)
  - [Frontend Setup](#2-frontend-setup)
  - [Database Seeding](#3-database-seeding)
- [Environment Configuration](#-environment-configuration)
- [Security & Middleware](#-security--middleware)
- [Email Service & Notifications](#-email-service--notifications)
- [Troubleshooting & Verification](#-troubleshooting--verification)
- [License & Credits](#-license--credits)

---

## ✨ Key Features

### 👤 Customer / End-User Portal
* **Intuitive Search & Filtering**: Filter vehicles by category, brand, fuel type (Petrol, Diesel, Electric, Hybrid, CNG), transmission (Manual, Automatic, CVT), and price range.
* **Vehicle Comparison Tool**: Side-by-side spec comparison (mileage, engine capacity, pricing, seats, fuel type) to assist decision-making.
* **Seamless Rental Booking**: Request car rentals for dynamic date ranges with automated total calculation.
* **Booking Lifecycle Tracking**: Monitor reservation status in real-time (`Pending`, `Confirmed`, `Completed`, `Cancelled`).
* **Reviews & Ratings**: Submit detailed ratings and feedback for completed rentals to build community trust.
* **Profile Management**: Update contact information, address details, and manage profile photos.

### 🚗 Dealer / Vehicle Owner Portal
* **Dealer Verification Onboarding**: Multi-step registration process requiring official documentation (Aadhaar, PAN Card, Mobile verification) subject to Admin approval.
* **Fleet Management (CRUD)**: Add, edit, toggle availability (`Available`, `Rented`, `Maintenance`), and remove vehicles with detailed specifications and image uploads.
* **Rental Request Desk**: Review pending rental requests from users with single-click Approval or Rejection workflows.
* **Automated Customer Communication**: Send rental approval confirmations and updates directly via integrated Nodemailer templates.
* **Dealer Analytics Dashboard**: View key metric cards for active listings, approved rentals, completed trips, and total revenue generated.

### 🛡️ Admin Control Center
* **Dealer Verification & Moderation**: Approve or reject registering dealers after reviewing credentials to ensure platform security.
* **Category & Brand Management**: Dynamically add, update, and manage vehicle categories (e.g., SUVs, Sedans, Luxury, Bikes) and brand listings.
* **System-Wide Booking Oversight**: Access comprehensive booking logs across all dealers and users in real-time.
* **User & Dealer Account Management**: Audit user lists, view dealer document compliance, and toggle account activation statuses.
* **Platform Analytics**: Comprehensive statistics tracking registered users, verified dealers, listed fleet size, and platform activity.

### 🌐 Public Exploration Portal
* **High-Performance Landing Page**: Modern glassmorphism UI highlighting top-rated vehicles, core platform benefits, and testimonials.
* **Detailed Vehicle Dossier (`SingleCar`)**: Detailed specifications, dealer details, accidental history disclosure, chassis number verification, and rental terms.
* **Interactive Contact & FAQ**: Built-in support portal for platform inquiries.

---

## 🏗️ Architecture & Design System

Rydify follows a decoupled client-server architecture with RESTful API protocols:

```mermaid
graph TD
    Client[React 19 + Vite Frontend SPA] -->|Axios REST Requests| Server[Node.js + Express.js API Server]
    Server -->|Mongoose ORM| Database[(MongoDB Database)]
    Server -->|JWT Middleware| Auth[Cookie-Based JWT Session Guard]
    Server -->|Nodemailer| Email[SMTP Email Service]
    Server -->|Express-FileUpload| Storage[Local Media Storage /public/images]
```

### Key Architectural Highlights:
1. **Role-Based Authorization**: Independent authentication guards (`AuthorizeUser`, `AuthorizeDealer`, `AuthorizeAdmin`) using HTTP-Only cookies (`UserToken`, `DealerToken`, `AdminToken`).
2. **Modular Frontend Layouts**: Separate page wrappers (`PublicLayout`, `AdminLayout`, `DealerLayout`, `UserLayout`) enforcing security at route navigation boundaries via React Router 7 `ProtectedRoute`.
3. **Optimized Frontend Delivery**: Dynamic code splitting with `React.lazy()` and `Suspense` fallback UI loaders for lightning-fast page loading.
4. **State Management**: Centralized client state using Zustand and React Context (`AuthContext`).

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: [React 19](https://react.dev/)
- **Build Tool**: [Vite 8](https://vitejs.dev/)
- **State Management**: [Zustand](https://github.com/pmndrs/zustand) & React Context
- **Routing**: [React Router DOM v7](https://reactrouter.com/)
- **HTTP Client**: [Axios](https://axios-http.com/)
- **Form Handling**: [React Hook Form](https://react-hook-form.com/)
- **Styling**: Modular CSS (`.module.css`) with custom dark mode theme & glassmorphism
- **Notifications**: [React Hot Toast](https://react-hot-toast.com/)

### Backend
- **Runtime Environment**: [Node.js](https://nodejs.org/)
- **Web Framework**: [Express.js v4](https://expressjs.com/)
- **Database Engine**: [MongoDB](https://www.mongodb.com/)
- **ODM**: [Mongoose v9](https://mongoosejs.com/)
- **Authentication**: JSON Web Tokens (`jsonwebtoken`) & `cookie-parser`
- **Validation**: [Express Validator](https://express-validator.github.io/docs/)
- **File Processing**: `express-fileupload`
- **Mail Service**: [Nodemailer](https://nodemailer.com/) with HTML templates

---

## 📁 Project Structure

```
react_node_mongodb/
├── backend/
│   ├── controllers/            # Route logic controllers
│   │   ├── adminController.js  # Admin management & analytics
│   │   ├── dealerController.js # Fleet CRUD & request workflows
│   │   ├── indexController.js  # Public vehicle exploration
│   │   └── userController.js   # User booking & profile logic
│   ├── middleware/
│   │   └── validationMiddleware.js # Input validation handling
│   ├── mongo_models/           # Mongoose Data Schemas
│   │   ├── admin.js            # Admin schema
│   │   ├── booking.js          # Booking transaction schema
│   │   ├── car.js              # Vehicle listing schema
│   │   ├── car_request.js      # Rental request schema
│   │   ├── category.js         # Vehicle category schema
│   │   ├── dealer.js           # Dealer schema
│   │   ├── review.js           # Review & rating schema
│   │   └── user.js             # User schema
│   ├── routes/                 # Express API endpoints
│   │   ├── admin.js            # Admin routes (/api/v1/admin)
│   │   ├── dealer.js           # Dealer routes (/api/v1/dealer)
│   │   ├── index.js            # Public routes (/api/v1)
│   │   └── user.js             # User routes (/api/v1/user)
│   ├── scripts/                # Database migration & seed scripts
│   │   ├── migrate.js          # DB schema migration utility
│   │   ├── seed.js             # Initial Super Admin seeder
│   │   └── verify.js           # Integrity check utility
│   ├── utils/
│   │   └── emailService.js     # Nodemailer HTML templates & service
│   ├── public/                 # Static media uploads (car/profile images)
│   ├── app.js                  # Main Express app initialization
│   ├── mongodb.config.js       # MongoDB connection setup
│   └── package.json            # Backend dependencies & scripts
├── frontend/
│   ├── src/
│   │   ├── components/         # Reusable UI components & guards
│   │   ├── context/            # AuthContext provider
│   │   ├── layouts/            # Modular layout wrappers
│   │   ├── pages/              # Role-specific application views
│   │   │   ├── admin/          # Admin management dashboards
│   │   │   ├── dealer/         # Dealer fleet & request management
│   │   │   └── user/           # User dashboard & booking history
│   │   ├── routes/             # AppRoutes config & ProtectedRoute
│   │   ├── services/           # Axios API services
│   │   ├── store/              # Zustand global state stores
│   │   ├── App.jsx             # Root React component
│   │   └── main.jsx            # Entry point
│   ├── index.html              # Vite HTML template
│   ├── vite.config.js          # Vite build config
│   └── package.json            # Frontend dependencies
├── rydify_db.admins.json       # Exported Admin seed data
└── README.md                   # Project documentation
```

---

## 🗄️ Database Schema & Models

```mermaid
erDiagram
    USER ||--o{ BOOKING : places
    USER ||--o{ REVIEW : writes
    DEALER ||--o{ CAR : owns
    DEALER ||--o{ BOOKING : receives
    CATEGORY ||--o{ CAR : classifies
    CAR ||--o{ BOOKING : booked_in
    CAR ||--o{ REVIEW : reviewed_in
    CAR_REQUEST }|--|| CAR : references
    CAR_REQUEST }|--|| USER : requested_by
    CAR_REQUEST }|--|| DEALER : handled_by

    USER {
        ObjectId _id
        string first_name
        string last_name
        string email
        string password
        string mobile
        string gender
        string photo
        string address
        string city
        string status
    }

    DEALER {
        ObjectId _id
        string name
        string email
        string password
        string adhar_card
        string pan_card
        string mobile
        string gender
        string photo
        string address
        string city
        string status
    }

    CAR {
        ObjectId _id
        string brand
        string model
        string name
        string type
        string fuelType
        string transmissionType
        number mileage
        number kmDriven
        number engineCapacity
        string chassisNumber
        number price
        string ownerType
        string accidentalHistory
        string address
        string email
        string photo
        ObjectId dealer
        ObjectId category
        string status
    }

    BOOKING {
        ObjectId _id
        ObjectId car
        ObjectId user
        ObjectId dealer
        Date startDate
        Date endDate
        number totalAmount
        string paymentId
        string status
    }

    REVIEW {
        ObjectId _id
        ObjectId car
        ObjectId user
        ObjectId dealer
        number rating
        string feedback
    }
```

---

## 🌐 API Architecture & Endpoints

### Public & Index Routes (`/api/v1`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/ping` | Health check endpoint |
| `GET` | `/api/v1/cars` | Fetch all active vehicle listings |
| `GET` | `/api/v1/fetchCategories` | Fetch all vehicle categories |
| `GET` | `/api/v1/fetchcars/:id` | Filter vehicles by category ID |
| `GET` | `/api/v1/single_car/:id` | Fetch single vehicle details |
| `GET` | `/api/v1/fetchreviews` | Fetch public vehicle reviews |

### User Routes (`/api/v1/user`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/user/register` | Public | Register new user account |
| `POST` | `/api/v1/user/login` | Public | Authenticate user & receive `UserToken` |
| `GET` | `/api/v1/user/token` | Required | Validate active user session |
| `GET` | `/api/v1/user/showProfile` | Required | Fetch current user profile |
| `PUT` | `/api/v1/user/updateProfile/:id` | Required | Update user details & photo |
| `POST` | `/api/v1/user/addBooking` | Required | Create vehicle rental booking |
| `GET` | `/api/v1/user/fetchMyBookings` | Required | List all user bookings |
| `POST` | `/api/v1/user/addreview` | Required | Submit review for completed booking |
| `GET` | `/api/v1/user/logout` | Required | Clear `UserToken` cookie |

### Dealer Routes (`/api/v1/dealer`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/dealer/register` | Public | Register dealer application |
| `POST` | `/api/v1/dealer/login` | Public | Authenticate dealer & receive `DealerToken` |
| `POST` | `/api/v1/dealer/addcar` | Required | Add new vehicle to dealer fleet |
| `GET` | `/api/v1/dealer/fetchcars` | Required | List dealer's owned fleet |
| `PUT` | `/api/v1/dealer/updatecar/:id` | Required | Update vehicle specs & pricing |
| `DELETE` | `/api/v1/dealer/deletecar/:id` | Required | Delete vehicle listing |
| `GET` | `/api/v1/dealer/fetchcarreq` | Required | List incoming customer rental requests |
| `PUT` | `/api/v1/dealer/updatereq/:id` | Required | Approve or reject rental request |
| `GET` | `/api/v1/dealer/stats` | Required | Fetch dealer dashboard analytics |
| `GET` | `/api/v1/dealer/logout` | Required | Clear `DealerToken` cookie |

### Admin Routes (`/api/v1/admin`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/admin/login` | Public | Authenticate administrator |
| `GET` | `/api/v1/admin/dashboard_stats` | Required | Fetch platform-wide analytics |
| `GET` | `/api/v1/admin/fetchDealer` | Required | Fetch all registered dealers |
| `PUT` | `/api/v1/admin/update_dealerstatus/:id`| Required | Approve (`Active`) or deactivate dealer |
| `POST` | `/api/v1/admin/add_category` | Required | Create new vehicle category |
| `GET` | `/api/v1/admin/fetchbooking` | Required | View system-wide rental bookings |
| `GET` | `/api/v1/admin/logout` | Required | Clear `AdminToken` cookie |

---

## 🚀 Getting Started & Installation

### Prerequisites
Make sure you have the following installed on your development machine:
- **Node.js**: `v18.0.0` or higher
- **npm**: `v9.0.0` or higher
- **MongoDB**: Local MongoDB instance running on `mongodb://localhost:27017` or a MongoDB Atlas URI.

---

### 1. Backend Setup

```bash
# Navigate to the backend directory
cd backend

# Install server dependencies
npm install

# Create environment file (.env) - optional override
# Default MONGO_URI: mongodb://localhost:27017/rydify_db
# Default PORT: 5000

# Seed initial Super Admin account
npm run seed

# Start development server with Nodemon
npm run dev
```
The backend API server will start at `http://localhost:5000`.

---

### 2. Frontend Setup

```bash
# Open a new terminal and navigate to the frontend directory
cd frontend

# Install client dependencies
npm install

# Start Vite development server
npm run dev
```
The React frontend application will launch at `http://localhost:5173`.

---

### 3. Database Seeding

To quickly populate an initial Super Admin account:
```bash
cd backend
npm run seed
```
**Default Admin Credentials**:
- **Email**: `admin@gmail.com`
- **Password**: `123456`

---

## ⚙️ Environment Configuration

### Backend Configuration (`backend/.env` or defaults)
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/rydify_db
JWT_SECRET=abcd#$%@12345678
EMAIL_USER=dummymail2003s@gmail.com
EMAIL_PASS=uevludqlpergxtje
```

### Frontend Configuration (`frontend/.env`)
```env
VITE_API_BASE_URL=http://localhost:5000/api/v1
```

---

## 🔐 Security & Middleware

- **HTTP-Only Cookies**: Prevents Cross-Site Scripting (XSS) attacks by storing JWT auth tokens in encrypted cookies.
- **Input Validation**: Uses `express-validator` across registration, login, vehicle creation, and category operations to block malicious payloads.
- **File Upload Sanitization**: Validates file types and sizes for uploaded vehicle and user profile images using `express-fileupload`.
- **Protected Routing**: React Router 7 client-side protection (`ProtectedRoute`) checks role claims (`admin`, `dealer`, `user`) before rendering sensitive views.

---

## ✉️ Email Service & Notifications

Rydify features an automated Nodemailer transaction engine complete with responsive HTML email templates:
- 📩 **Welcome Email**: Sent automatically upon User and Dealer account registration.
- 🔔 **Dealer Booking Alert**: Instant notification sent to vehicle owners when a user places a rental request.
- ✅ **Booking Confirmation**: Sent to users once a dealer approves their rental reservation.
- ⭐ **Review Feedback Alert**: Sent to dealers when a customer leaves a rating/review.

---

## 🧪 Verification & Maintenance Utilities

Rydify includes built-in backend maintenance scripts located in `backend/scripts/`:

```bash
# Verify database connection and schema integrity
node backend/scripts/verify.js

# Execute DB schema migration routines
node backend/scripts/migrate.js
```

---

## 📄 License & Credits

This project is licensed under the **ISC License**.

Developed as a full-stack production showcase demonstrating scalable MERN architecture, robust authentication, state management, and modern UI design.
