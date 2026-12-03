# Nexora E-Commerce Platform

Nexora is a full-stack e-commerce web application built with Node.js, Express, MongoDB, and React. It handles user authentication, product browsing and search, cart management, wishlists, order tracking, admin catalog management, and payments through Stripe or Cash on Delivery (COD).

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture and Data Flow](#architecture-and-data-flow)
- [Project Structure](#project-structure)
- [Database Models](#database-models)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running Locally](#running-locally)
- [API Endpoints](#api-endpoints)
- [Security Notes](#security-notes)
- [Known Issues](#known-issues)
- [License](#license)
- [Additional Documentation](#additional-documentation)

---

## Overview

All application data (users, products, carts, orders, payments, wishlists, reviews, and processed Stripe webhook events) lives in a single MongoDB database.

Order placement runs inside MongoDB multi-document transactions. Stock is checked and decremented atomically during checkout so concurrent orders cannot oversell inventory. Stripe webhooks are deduplicated using a `ProcessedEvent` collection to prevent duplicate processing on retries.

---

## Features

### Storefront
- Product catalog with pagination, category filters, keyword search, and sorting
- Product detail pages with image galleries and stock availability
- Server-synced shopping cart that filters out deactivated or deleted items on fetch
- Checkout with shipping address validation and support for Stripe Elements or Cash on Delivery
- Idempotent checkout attempts using client-generated `checkoutAttemptId` values
- Order history and order detail views (`pending` -> `processing` -> `shipped` -> `delivered`, plus cancellation with stock restoration)
- Wishlist for saving products
- User registration, login, and profile updates

### Admin Panel
- Create, edit, activate, and deactivate products
- View all customer orders and update order statuses along valid transitions
- Manage product stock and catalog visibility

---

## Tech Stack

### Frontend
- React 19
- Vite 8
- React Router 7
- Axios
- Stripe (`@stripe/react-stripe-js`, `@stripe/stripe-js`)
- Plain CSS

### Backend
- Node.js (ES Modules)
- Express 5
- MongoDB & Mongoose 9
- Stripe Node SDK
- JSON Web Tokens (`jsonwebtoken`) & `cookie-parser`
- `bcrypt` for password hashing
- `cors` & `dotenv`

---

## Architecture and Data Flow

### System Overview

```mermaid
graph TB
    subgraph Client ["Browser"]
        UI["React SPA (Vite)"]
        StripeElem["Stripe Elements"]
    end

    subgraph Middleware ["Express Middleware"]
        CORS["CORS (credentials: true)"]
        RawBody["Raw Body Parser (/payments/webhook)"]
        JSONBody["JSON & Cookie Parsers"]
        AuthMid["JWT Cookie Auth"]
        AdminMid["Admin Role Check"]
    end

    subgraph Controllers ["Backend Routes & Controllers"]
        UserCtrl["Users / Auth"]
        ProdCtrl["Products"]
        CartCtrl["Cart"]
        OrderSvc["Orders (MongoDB Transactions)"]
        PayCtrl["Payments & Webhooks"]
        WishCtrl["Wishlist"]
    end

    subgraph DB ["MongoDB"]
        Collections[("Users, Products, Carts, Orders, Payments, Wishlists, ProcessedEvents")]
    end

    subgraph External ["External"]
        StripeAPI["Stripe API"]
    end

    UI --> CORS
    CORS --> RawBody
    CORS --> JSONBody
    RawBody --> PayCtrl
    JSONBody --> AuthMid
    AuthMid --> AdminMid
    AuthMid --> UserCtrl
    AuthMid --> ProdCtrl
    AuthMid --> CartCtrl
    AuthMid --> OrderSvc
    AuthMid --> WishCtrl
    AdminMid --> ProdCtrl
    AdminMid --> OrderSvc

    UserCtrl --> Collections
    ProdCtrl --> Collections
    CartCtrl --> Collections
    OrderSvc --> Collections
    WishCtrl --> Collections
    PayCtrl --> Collections

    PayCtrl <--> StripeAPI
    StripeAPI --> PayCtrl
    StripeElem <--> StripeAPI
```

### Checkout and Payment Flow

1. The client sends `POST /payments/create-intent` with the shipping address and a `checkoutAttemptId`.
2. The backend starts a MongoDB transaction, checks for an existing order with the same `userId` + `checkoutAttemptId`, validates active cart items, and decrements product stock where `stock >= quantity`.
3. A `pending` order is created with `stockReserved: true`, ordered items are removed from the cart, and the transaction is committed.
4. A Stripe `PaymentIntent` is created and linked to the order, returning `clientSecret` to the frontend to confirm payment via Stripe Elements.
5. When Stripe sends `POST /payments/webhook`, the signature is verified against the raw request body, checked against `ProcessedEvent` for duplicates, and the order/payment status is updated (or reserved stock is restored if payment failed or was cancelled).

---

## Project Structure

```
E_commerce_app/
├── README.md
├── ARCHITECTURE.md
├── SYSTEM_DESIGN.md
├── API_REFERENCE.md
│
├── backend/
│   ├── index.js
│   ├── server.js
│   ├── package.json
│   ├── config/
│   │   ├── mongo.js
│   │   └── stripe.js
│   ├── controllers/
│   │   ├── cart.controller.js
│   │   ├── order.controller.js
│   │   ├── payment.controller.js
│   │   ├── product.controller.js
│   │   ├── user.controller.js
│   │   └── wishlist.controller.js
│   ├── middlewares/
│   │   ├── admin.middleware.js
│   │   └── auth.middleware.js
│   ├── models/
│   │   └── mongo/
│   │       ├── cart.mongo.js
│   │       ├── order.model.js
│   │       ├── payment.model.js
│   │       ├── processedEvent.model.js
│   │       ├── product.model.js
│   │       ├── review.model.js
│   │       ├── user.model.js
│   │       └── wishlist.model.js
│   ├── routes/
│   │   ├── admin.routes.js
│   │   ├── cart.routes.js
│   │   ├── getprofile.routes.js
│   │   ├── login.routes.js
│   │   ├── logout.routes.js
│   │   ├── order.routes.js
│   │   ├── payment.routes.js
│   │   ├── products.routes.js
│   │   ├── user.routes.js
│   │   └── wishlist.routes.js
│   ├── services/
│   │   └── order.service.js
│   └── utils/
│       ├── searchHelper.js
│       └── validateShippingAddress.js
│
└── frontend/
    ├── index.html
    ├── vite.config.js
    ├── package.json
    ├── public/
    └── src/
        ├── main.jsx
        ├── App.jsx
        ├── assets/
        ├── components/
        │   ├── Navbar.jsx
        │   ├── OrderCard.jsx
        │   ├── ProductCard.jsx
        │   └── home/
        ├── context/
        │   ├── AuthContext.jsx
        │   └── CartContext.jsx
        ├── pages/
        │   ├── Cart.jsx
        │   ├── Checkout.jsx
        │   ├── Home.jsx
        │   ├── Login.jsx
        │   ├── OrderDetails.jsx
        │   ├── OrderHistory.jsx
        │   ├── OrderSuccess.jsx
        │   ├── Payment.jsx
        │   ├── PaymentForm.jsx
        │   ├── ProductDetails.jsx
        │   ├── Products.jsx
        │   ├── Profile.jsx
        │   ├── Register.jsx
        │   ├── Wishlist.jsx
        │   └── admin/
        │       ├── AddProduct.jsx
        │       ├── AdminDashboard.jsx
        │       ├── AdminOrders.jsx
        │       ├── AdminProducts.jsx
        │       └── EditProduct.jsx
        ├── routes/
        │   ├── AppRoutes.jsx
        │   └── ProtectedRoute.jsx
        ├── services/
        │   └── api.js
        ├── styles/
        └── utils/
            └── imageHelper.js
```

---

## Database Models

All collections are stored in MongoDB via Mongoose (`backend/models/mongo/`):

- **User**: `name`, `email` (unique), `password` (bcrypt hash, excluded by default), `role` (`user` or `admin`), `phone`
- **Product**: `name`, `description`, `category`, `brand`, `price` (stored as integer minor units), `stock`, `isActive`, `images`
- **Cart**: `userId`, `items` (`productId`, `quantity`)
- **Order**: `userId`, `checkoutAttemptId`, `paymentIntentId`, `totalAmount`, `shippingAmount`, `paymentMethod` (`COD` or `Stripe`), `paymentStatus`, `orderStatus`, `stockReserved`, `shippingAddress`, `items` (price/product snapshot at purchase time)
- **Payment**: `orderId`, `paymentIntentId`, `amount`, `currency`, `status`, `gateway`, `rawMetadata`
- **ProcessedEvent**: `eventId`, `eventType`, `status`, `processedAt` (used for Stripe webhook idempotency)
- **Wishlist**: `userId`, `items` (`productId`)
- **Review**: Product review schema

---

## Getting Started

### Prerequisites

- Node.js (v20 or v22 recommended)
- npm
- MongoDB running as a replica set (required for multi-document transactions) or a MongoDB Atlas cluster
- A Stripe account for test API keys (`pk_test_...` and `sk_test_...`)

### Installation

Clone the repository and install dependencies for both backend and frontend:

```bash
git clone <your-repo-url>
cd E_commerce_app
```

Backend:

```bash
cd backend
npm install
```

Frontend:

```bash
cd ../frontend
npm install
```

### Environment Variables

Create `backend/.env`:

```env
PORT=3000
NODE_ENV=development

# MongoDB connection string (replica set required for transactions)
MONGO_URI=mongodb://localhost:27017/e_commerce?replicaSet=rs0

# Frontend origin allowed by CORS
CLIENT_URL=http://localhost:5173

# JWT signing secret
JWT_SECRET=change_this_to_a_long_random_secret

# Stripe keys
STRIPE_SECRET_KEY=sk_test_your_secret_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:3000
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_publishable_key
```

### Running Locally

1. Start the backend server:

```bash
cd backend
npm start
```

Or with nodemon for auto-reload:

```bash
npx nodemon index.js
```

The API will run at `http://localhost:3000`.

2. Start the frontend dev server in another terminal:

```bash
cd frontend
npm run dev
```

The frontend will run at `http://localhost:5173`.

3. (Optional) Forward Stripe webhooks locally using the Stripe CLI:

```bash
stripe listen --forward-to localhost:3000/payments/webhook
```

Copy the webhook signing secret printed by the CLI into `STRIPE_WEBHOOK_SECRET` in `backend/.env`.

---

## API Endpoints

| Area | Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- | :--- |
| Auth | `POST` | `/users/register` | Public | Register a new user |
| Auth | `POST` | `/users/login` | Public | Login and set HTTP-only JWT cookie |
| Auth | `POST` | `/users/logout` | Authenticated | Clear auth cookie |
| Profile | `GET` | `/users/profile` | Authenticated | Get logged-in user profile |
| Profile | `PUT` | `/users/profile` | Authenticated | Update name and phone |
| Products | `GET` | `/product` | Public | List products with search, filter, sort, pagination |
| Products | `GET` | `/product/categories` | Public | List distinct product categories |
| Products | `GET` | `/product/:id` | Public | Get single product details |
| Admin | `POST` | `/product` | Admin | Create a product |
| Admin | `PUT` | `/product/:id` | Admin | Update a product or toggle `isActive` |
| Admin | `DELETE` | `/product/:id` | Admin | Delete a product |
| Admin | `GET` | `/product/admin/all` | Admin | List all products including inactive ones |
| Cart | `GET` | `/cart` | Authenticated | Get current user's cart |
| Cart | `POST` | `/cart` | Authenticated | Add item to cart or update quantity |
| Cart | `PUT` | `/cart/:productId` | Authenticated | Update item quantity in cart |
| Cart | `DELETE` | `/cart/:productId` | Authenticated | Remove item from cart |
| Orders | `POST` | `/order` | Authenticated | Place a Cash on Delivery order |
| Orders | `GET` | `/order` | Authenticated | List current user's orders |
| Orders | `GET` | `/order/:orderId` | Authenticated | Get order details |
| Orders | `PUT` | `/order/cancel/:orderId` | Authenticated | Cancel order, restore stock, refund if paid |
| Admin | `GET` | `/admin/order` | Admin | List all orders |
| Admin | `PUT` | `/admin/order/:orderId` | Admin | Update order status |
| Payments | `POST` | `/payments/create-intent` | Authenticated | Reserve stock and create Stripe PaymentIntent |
| Payments | `POST` | `/payments/webhook` | Stripe | Handle Stripe webhook events |
| Wishlist | `GET` | `/wishlist` | Authenticated | Get saved wishlist items |
| Wishlist | `POST` | `/wishlist/:productId` | Authenticated | Add product to wishlist |
| Wishlist | `DELETE` | `/wishlist/:productId` | Authenticated | Remove product from wishlist |

See [API_REFERENCE.md](API_REFERENCE.md) for request/response schemas and examples.

---

## Security Notes

- JWT tokens are stored in `httpOnly`, `sameSite: "lax"` cookies rather than `localStorage`.
- Stripe webhook routes receive the raw request buffer (`express.raw({ type: "application/json" })`) before `express.json()` so `stripe.webhooks.constructEvent()` can verify the signature.
- Webhook deliveries are recorded in `ProcessedEvent` to prevent duplicate execution.
- User-scoped endpoints (cart, orders, wishlist) filter queries by `req.user.id`.

---

## Known Issues

- **Frontend logout path mismatch**: `AuthContext.jsx` calls `api.post("/logout")`, whereas the backend mounts the logout route under `/users/logout`.
- **Minor currency unit consistency**: Some parts of the backend store prices in minor units (paise) while certain frontend product views display prices without dividing by 100, and shipping defaults differ between frontend (`50`) and backend (`5000`).

---

## License

ISC

---

## Additional Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) - System architecture and component flows
- [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md) - Transaction design, idempotency, and concurrency notes
- [API_REFERENCE.md](API_REFERENCE.md) - Full REST API reference
