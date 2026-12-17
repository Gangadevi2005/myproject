# MyWebsite — React + Express + MongoDB

A responsive website based on the uploaded 4-page design:
- Login / create account
- Protected Home, About and Contact pages
- JWT authentication
- Contact messages saved in MongoDB

## Requirements
- Node.js (LTS)
- MongoDB Community Server running locally, or a MongoDB Atlas connection string

## 1. Backend setup
```bash
cd backend
npm install
```
Create `backend/.env` (copy from `.env.example`) and set your MongoDB URL and JWT secret:
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/mywebsite
JWT_SECRET=replace_this_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
```
Start the backend:
```bash
npm run dev
```
The API runs at http://localhost:5000

## 2. Frontend setup
Open a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173

## Test
1. Select **Create an account** and register.
2. Login with that email and password.
3. Home, About and Contact are protected; Logout returns to Login.
4. Submit a contact message. It is stored in MongoDB.

## API routes
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Create account |
| POST | `/api/auth/login` | Login and receive JWT |
| GET | `/api/auth/me` | Get logged-in user |
| POST | `/api/contact` | Save a contact message (JWT required) |

Passwords are hashed with bcryptjs. The JWT is sent as a Bearer token.
