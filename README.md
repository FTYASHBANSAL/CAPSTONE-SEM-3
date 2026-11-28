Multi-Vendor E-Commerce & Inventory Management System

A Full-Stack Web Development Capstone Project

A web-based e-commerce platform designed to bring customers, sellers, and administrators together through a unified shopping and inventory management system.

The application provides product discovery, shopping cart management, order processing, inventory tracking, seller dashboards, and administrative controls. It follows a role-based architecture to provide different functionality and permissions to each type of user.

---

📌 Project Overview

This project focuses on developing a complete e-commerce ecosystem where multiple sellers can manage their products and inventory while customers can browse products, place orders, and track purchases.

The platform includes three main user roles:

- Customer: Browse products, manage shopping carts, place orders, maintain wishlists, and review purchased products.
- Seller: Manage product listings, monitor stock levels, process orders, and view sales reports.
- Administrator: Manage users, approve sellers, organize product categories, and control promotional coupons.

The frontend and backend communicate through RESTful APIs, with MongoDB handling persistent application data.

✨ Key Features

1. Customer Module

- User registration and secure login.
- Browse and search available products.
- Product details and customer reviews.
- Add and remove products from shopping carts.
- Wishlist management.
- Apply discount coupons.
- Checkout and order placement.
- View order history and order status.
- Manage personal profile information.

2. Seller Module

- Dedicated seller dashboard.
- Create, update, and delete product listings.
- Manage product prices and stock quantities.
- Monitor low-stock products.
- View and process customer orders.
- Track sales and revenue reports.
- Receive real-time order and inventory notifications.

3. Administrator Module

- Centralized administration dashboard.
- View and manage registered users.
- Approve seller accounts.
- Manage product categories.
- Create and manage promotional coupons.
- Monitor platform activity and reports.

4. Security and Authentication

- JWT-based authentication.
- Access and refresh token management.
- Password hashing using bcryptjs.
- Role-based access control.
- Protected application routes.
- Request validation and error handling.
- Login rate limiting and security headers.

5. Real-Time Functionality

- Real-time order notifications.
- Order status updates.
- Inventory change notifications.
- Low-stock alerts.
- Socket.IO-based communication.

6. Order and Payment Management

- Shopping cart calculations.
- Order creation and cancellation.
- Stock validation during checkout.
- Coupon validation and discount calculations.
- Shipping and tax calculations.
- Simulated payment processing.

«Payment Notice: Payment processing in this project is simulated for demonstration and testing purposes. No real financial transactions are performed.»

---

🛠️ Technology Stack

Component| Technologies
Frontend| React.js, Vite
Styling| Tailwind CSS
Routing| React Router
Charts| Recharts
Backend| Node.js, Express.js
Database| MongoDB, Mongoose
Authentication| JWT, bcryptjs
Real-Time Communication| Socket.IO
Validation| Zod
Security| Helmet, Express Rate Limit
API Testing| Postman, Newman
Version Control| Git, GitHub

---

📂 Project Structure

CAPSTONE-SEM-3/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── sockets/
│   │   ├── seed/
│   │   └── utils/
│   │
│   ├── tests/
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   └── pages/
│   │
│   └── package.json
│
├── docs/
│   └── TESTING.md
│
├── postman/
│   └── ecommerce.postman_collection.json
│
├── .gitignore
├── README.md
└── package-lock.json

---

⚙️ Installation and Setup

Prerequisites

Make sure the following tools are installed:

- Node.js (18 or later)
- npm
- MongoDB (local installation or MongoDB Atlas)
- Git
- Postman (optional, for API testing)

1. Clone the Repository

git clone https://github.com/FTYASHBANSAL/CAPSTONE-SEM-3.git

cd CAPSTONE-SEM-3

2. Backend Setup

cd backend

npm install

Create a ".env" file inside the backend directory:

PORT=5000
NODE_ENV=development

MONGO_URI=your_mongodb_connection_string

JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret

CLIENT_URL=http://localhost:5173

USE_TRANSACTIONS=false

Use strong private secrets and never upload your actual ".env" file to GitHub.

For MongoDB transaction support, configure a replica set and enable "USE_TRANSACTIONS=true".

Start the backend:

npm run dev

The backend will run on:

"http://localhost:5000"

3. Frontend Setup

Open another terminal:

cd frontend

npm install

npm run dev

The frontend will be available at:

"http://localhost:5173"

4. Database Setup

Configure your MongoDB connection in the backend ".env" file before starting the application.

An optional sample-data command is available:

cd backend

npm run seed

Warning: The seed script clears existing collections in the configured database before inserting demonstration data. Use only a disposable development database.

---

🧪 Testing and Quality Assurance

The project includes multiple testing approaches to verify backend functionality and frontend rendering.

Backend Integration Testing

cd backend

npm test

Tests cover authentication, authorization, product management, shopping cart operations, coupons, checkout, orders, inventory and other API functionality.

API Testing with Postman

The repository includes a Postman collection:

"postman/ecommerce.postman_collection.json"

To run it using Newman from the project root:

npx newman run postman/ecommerce.postman_collection.json

Start the backend and prepare the demonstration database before running the collection.

Frontend Smoke Testing

cd frontend

npm run smoke

This checks frontend rendering and role-based route behaviour.

Recorded Testing Results

The project's testing documentation records:

- 17 backend integration tests passing.
- 87 Postman requests with 110 assertions passing.
- 28 frontend route and role smoke checks.
- Socket.IO notification checks.
- Successful Vite production build.

See "docs/TESTING.md" for the testing details and known limitations.

---

🔄 Application Architecture

The application follows a client-server architecture.

        CUSTOMER / SELLER / ADMIN
                   |
                   v
            REACT FRONTEND
                   |
                   v
          REST API (EXPRESS.JS)
                   |
          -------------------
          |                 |
          v                 v
      MONGODB          SOCKET.IO
          |                 |
          v                 v
     DATA STORAGE     REAL-TIME EVENTS

The frontend communicates with the backend through REST APIs, while Socket.IO provides real-time notifications and updates.

---

🔮 Future Enhancements

- Integration with a real payment gateway.
- Advanced product recommendation system.
- Enhanced sales analytics and reporting.
- Product image upload improvements.
- Email notifications and order confirmations.
- Improved mobile responsiveness.
- Additional security and performance enhancements.

---

🎓 Project Information

Project Type: Semester 3 Web Development Capstone Project

Repository: CAPSTONE-SEM-3

Development Areas: Frontend Development, Backend Development, Database Management, API Integration and Software Testing.

Author: FTYASHBANSAL

---

📄 License

This project is developed for academic and educational purposes as part of a Semester 3 Capstone Project.
