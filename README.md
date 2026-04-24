# E-Commerce Application

A full-stack e-commerce app with authentication, product management, image uploads, and cart functionality.

## Tech Stack

- Frontend: React
- Backend: Node.js, Express
- Database: MongoDB
- Auth: JWT

## Features

- User signup and login
- Role-based access (`user` and `admin`)
- Admin product management (create, update, delete)
- Product image upload and static image serving
- User cart management (add, view, remove/decrease quantity)

## Project Structure

```text
Ecommers-App/
  backend/
  frontend/
```

## Prerequisites

Install the following on your machine:

- Node.js (v18+ recommended)
- npm
- MongoDB (local or cloud instance)

## Environment Variables (Backend)

Create a `.env` file inside `backend/`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_strong_secret_key
```

## Setup Instructions

### 1) Clone and open the project

```bash
git clone <your-repo-url>
cd Ecommers-App
```

### 2) Install backend dependencies

```bash
cd backend
npm install
```

### 3) Install frontend dependencies

Open a new terminal:

```bash
cd frontend
npm install
```

## Run the Application (Local)

You need two terminals running at the same time.

### Terminal 1 - Start Backend

```bash
cd backend
npm run dev
```

Backend runs on: `http://localhost:5000`

### Terminal 2 - Start Frontend

```bash
cd frontend
npm start
```

Frontend runs on: `http://localhost:3000`

## API Base URL

Frontend is configured to call:

`http://localhost:5000/api`

## Main API Routes

- `POST /api/auth/signup` - Register user
- `POST /api/auth/login` - Login user
- `GET /api/items` - Get items
- `POST /api/items` - Create item (authenticated)
- `PUT /api/items/:id` - Update item (authenticated)
- `DELETE /api/items/:id` - Delete item (authenticated)
- `GET /api/cart` - Get cart (authenticated)
- `POST /api/cart` - Add to cart (authenticated)
- `DELETE /api/cart/:id` - Remove/decrease cart item (authenticated)

## Notes

- Uploaded files are served from `backend/uploads/`.
- Keep your `.env` file private and never commit secrets.
