# Demand Guide: Full Project Setup and Local Run

This file is a separate documentation file created as requested.

## 1. Project Overview

This is a MERN-based expense management application with:
- JWT authentication (register/login)
- Expense create/list/filter/delete
- React frontend dashboard
- Express and MongoDB backend API

## 2. Folder Structure Summary

- backend: Node.js + Express API, MongoDB integration, auth and expense routes
- frontend: React app with Login, Register, and Dashboard pages

## 3. Prerequisites

- Node.js (16 or higher)
- npm
- MongoDB local server or MongoDB Atlas URI

## 4. MongoDB From Scratch

Use this section if you are setting up MongoDB for the first time.

### Option A: MongoDB Atlas

1. Create a MongoDB Atlas account.
2. Create a new project.
3. Create a free shared cluster.
4. Create a database user with read and write access.
5. Allow your IP address in Network Access, or allow `0.0.0.0/0` temporarily for development.
6. Copy the Node.js connection string from Atlas.
7. Replace the password if needed and add a database name in the URI.
8. Put the final connection string in `backend/.env` as `MONGO_URI`.

### Option B: Local MongoDB

1. Install MongoDB Community Server on Windows.
2. Make sure the MongoDB service is running.
3. Use the local URI format below in `backend/.env`.

```env
MONGO_URI=mongodb://127.0.0.1:27017/expense_manager
```

### Database Format Used by This Project

- Database engine: MongoDB
- ODM: Mongoose
- Collections: `users` and `expenses`
- Relationship: one user can have many expenses
- Expense ownership: `expenses.userId` references `users._id`
- Timestamps: enabled on both schemas

### Important Connection String Notes

- Keep credentials private and never commit `.env`.
- If your Atlas password contains special characters, URL-encode it.
- Add a database name after `.net/` in the Atlas URI, for example `expense_manager`.
- If you shared a URI publicly, rotate the password in MongoDB Atlas before using it again.

## 5. Environment Setup

Create backend/.env with the following values:

```env
MONGO_URI=mongodb://127.0.0.1:27017/expense_manager
JWT_SECRET=your_strong_secret_here
JWT_EXPIRE=7d
PORT=5001
CORS_ORIGIN=http://localhost:3001
```

Optional frontend/.env:

```env
REACT_APP_API_URL=http://localhost:5001
```

If you are using Atlas, replace the local MongoDB URI with your Atlas connection string.

## 6. Dependency Installation

From project root:

```bash
cd backend
npm install

cd ../frontend
npm install
```

## 7. Terminal Commands by Subfolder

### Root folder commands

```bash
# from AI-FSD-MSE2 root
cd backend
cd frontend
git ls-files
```

### Backend commands

```bash
cd backend
npm install
npm run dev
npm start
```

### Frontend commands

```bash
cd frontend
npm install
npm start
npm run build
npm test
```

## 8. Local Run Flow (Start to End)

1. Open terminal 1 and run backend:

```bash
cd backend
npm run dev
```

2. Open terminal 2 and run frontend:

```bash
cd frontend
npm start
```

3. Open browser at:
- Frontend: http://localhost:3001
- Backend health: http://localhost:5001

4. In app flow:
- Register a user
- Login
- Add expense
- Filter by category
- Delete expense

## 9. API Endpoints

Public:
- POST /register
- POST /login

Protected (Bearer token required):
- POST /expense
- GET /expenses
- GET /expenses?category=Food
- DELETE /expense/:id

Health:
- GET /

## 10. Troubleshooting

- Error: MONGO_URI undefined
  - Cause: backend/.env missing or incorrect
  - Fix: set MONGO_URI in backend/.env

- 401 unauthorized on expense routes
  - Cause: missing/invalid Bearer token
  - Fix: login first and send Authorization header

- Frontend cannot reach backend
  - Cause: backend not running or wrong API URL
  - Fix: run backend and verify REACT_APP_API_URL or default localhost:5001

- CORS blocked
  - Cause: origin not in CORS_ORIGIN
  - Fix: set CORS_ORIGIN to frontend origin

## 11. Validation Notes

Based on local checks already performed:
- backend npm install completed
- frontend npm install completed
- frontend start/build commands completed successfully
- backend requires valid MONGO_URI to connect and run fully

## 12. Production Commands

Frontend build:

```bash
cd frontend
npm run build
```

Backend production start:

```bash
cd backend
npm start
```
