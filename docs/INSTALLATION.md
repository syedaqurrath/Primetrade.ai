# Installation Guide

## Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- MongoDB (local installation or MongoDB Atlas account)

## Step-by-Step Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd periAI
```

### 2. Install Dependencies

Install all dependencies for root, backend, and frontend:

```bash
npm run install:all
```

Or install manually:

```bash
# Root dependencies
npm install

# Backend dependencies
cd backend
npm install
cd ..

# Frontend dependencies
cd frontend
npm install
cd ..
```

### 3. Set Up MongoDB

#### Option A: Local MongoDB

1. Install MongoDB locally from [mongodb.com](https://www.mongodb.com/try/download/community)
2. Start MongoDB service:
   ```bash
   # Windows
   net start MongoDB
   
   # macOS/Linux
   sudo systemctl start mongod
   ```

#### Option B: MongoDB Atlas (Cloud)

1. Create a free account at [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Get your connection string
4. Update the `MONGODB_URI` in backend `.env` file

### 4. Configure Environment Variables

#### Backend Configuration

Create `backend/.env` file:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/scalable-app
# Or for MongoDB Atlas:
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/scalable-app

JWT_SECRET=your-super-secret-jwt-key-change-in-production-min-32-chars
JWT_EXPIRE=7d
NODE_ENV=development
```

**Important:** Generate a secure JWT secret:
```bash
# Generate a random secret (32+ characters)
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

#### Frontend Configuration

Create `frontend/.env.local` file:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

### 5. Start the Application

#### Development Mode

**Terminal 1 - Backend:**
```bash
npm run dev:backend
# Or
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
npm run dev:frontend
# Or
cd frontend
npm run dev
```

#### Production Mode

**Build Frontend:**
```bash
cd frontend
npm run build
npm start
```

**Start Backend:**
```bash
cd backend
npm start
```

### 6. Access the Application

- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:5000/api
- **Health Check:** http://localhost:5000/api/health

## Troubleshooting

### MongoDB Connection Issues

1. **Check if MongoDB is running:**
   ```bash
   # Windows
   net start MongoDB
   
   # Check MongoDB status
   mongosh
   ```

2. **Verify connection string:**
   - Check `MONGODB_URI` in `backend/.env`
   - Ensure no spaces or special characters in connection string
   - For Atlas, ensure IP whitelist includes your IP

### Port Already in Use

If port 5000 or 3000 is already in use:

1. **Change backend port:**
   - Update `PORT` in `backend/.env`
   - Update `NEXT_PUBLIC_API_URL` in `frontend/.env.local`

2. **Change frontend port:**
   ```bash
   cd frontend
   PORT=3001 npm run dev
   ```

### CORS Issues

If you encounter CORS errors:

1. Check `backend/server.js` - CORS is enabled by default
2. Verify `NEXT_PUBLIC_API_URL` matches backend URL
3. Ensure backend is running before frontend

### JWT Token Issues

1. **Token not being saved:**
   - Check browser console for errors
   - Verify cookies are enabled
   - Check `lib/api.ts` for token handling

2. **Token expired:**
   - Default expiry is 7 days
   - Update `JWT_EXPIRE` in `backend/.env` if needed

## Verification

### Test Backend API

```bash
# Health check
curl http://localhost:5000/api/health

# Register user
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@example.com","password":"password123"}'
```

### Test Frontend

1. Open http://localhost:3000
2. You should be redirected to `/login`
3. Register a new account
4. You should be redirected to `/dashboard`

## Next Steps

- Import Postman collection from `docs/postman_collection.json`
- Review API documentation in `docs/API.md`
- Check scaling considerations in `docs/SCALING.md`

