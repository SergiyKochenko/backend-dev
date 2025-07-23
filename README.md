# Project Backend Setup

## Table of Contents
- [Project Backend Setup](#project-backend-setup)
  - [Table of Contents](#table-of-contents)
  - [Project Overview](#project-overview)
  - [Technologies Used](#technologies-used)
  - [Installation](#installation)
  - [Usage](#usage)
  - [Admin Login Page Setup](#admin-login-page-setup)
  - [Seller Register and Login](#seller-register-and-login)
  - [Database Connection](#database-connection)
  - [Middleware and Routes Management](#middleware-and-routes-management)
  - [Scripts](#scripts)
  - [License](#license)

---

## Project Overview
This project is a backend setup for an e-commerce application. It includes essential dependencies and configurations to run the server and handle API requests.

---

## Technologies Used
- Node.js
- Express.js
- MongoDB (via Mongoose)
- JSON Web Tokens (JWT)
- Stripe for payment processing
- Cloudinary for media management
- Other utilities like bcrypt, body-parser, cors, dotenv, formidable, etc.

---

## Installation
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```

---

## Usage
1. Start the server:
   ```bash
   npm run server
   ```
2. The server will run at `http://localhost:5000`.

---

## Admin Login Page Setup
1. Use the bcrypt generator to create hashed passwords for admin accounts:
   [Bcrypt Generator](https://bcrypt-generator.com/)
2. Add the generated hash to the `password` field in the `admins` collection in MongoDB.

---

## Seller Register and Login

1. **Seller Registration**:
   - Endpoint: `POST /api/auth/seller-register`
   - Body parameters: `name`, `email`, `password`
   - Registers a new seller account.

2. **Seller Login**:
   - (If implemented) Endpoint: `POST /api/auth/seller-login`
   - Body parameters: `email`, `password`
   - Authenticates a seller and returns a JWT token.

---

## Database Connection
1. Download and install MongoDB Community Edition:
   [MongoDB Community Edition](https://www.mongodb.com/try/download/community)
2. Start the MongoDB server and ensure the connection string in `.env` is correct:
   ```properties
   DB_URL=mongodb://127.0.0.1:27017/e-commerce
   ```

---

## Middleware and Routes Management
1. **Middleware**:
   - Middleware is used to handle authentication and other request processing tasks.
   - The `authMiddleware` checks for a valid JWT token in cookies and attaches user information to the request object.
   - File: `middlewares/authMiddleware.js`

2. **Routes**:
   - Routes define the API endpoints for the application.
   - The `authRoutes` file includes endpoints for admin login and fetching user information.
   - File: `routes/authRoutes.js`

---

## Scripts
- `npm run server`: Starts the server using nodemon for development.

---

## License
This project is licensed under the ISC License.