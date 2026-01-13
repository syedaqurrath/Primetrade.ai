# Scalable Web App with Authentication & Dashboard

A full-stack web application built with Next.js (frontend) and Express.js (backend), featuring JWT authentication, user dashboard, and CRUD operations.

## 🚀 Features

- **Authentication**: Secure JWT-based user registration and login
- **Dashboard**: User profile management and task CRUD operations
- **Search & Filter**: Advanced filtering and search capabilities
- **Responsive Design**: Modern UI built with TailwindCSS
- **Security**: Password hashing with bcrypt, JWT token validation
- **Scalable Architecture**: Modular code structure ready for production scaling

## 📁 Project Structure

```
.
├── backend/          # Express.js backend API
├── frontend/         # Next.js frontend application
├── docs/             # API documentation
└── README.md
```

## 🛠️ Tech Stack

### Frontend
- Next.js 14 (React framework)
- TailwindCSS (styling)
- Axios (HTTP client)
- React Hook Form (form validation)

### Backend
- Node.js & Express.js
- MongoDB & Mongoose
- JWT (JSON Web Tokens)
- bcrypt (password hashing)

## 📦 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd periAI
```

2. Install all dependencies:
```bash
npm run install:all
```

3. Set up environment variables:

**Backend** (`backend/.env`):
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/scalable-app
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRE=7d
NODE_ENV=development
```

**Frontend** (`frontend/.env.local`):
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

4. Start MongoDB (if running locally):
```bash
# Make sure MongoDB is running on your system
```

5. Run the application:

Terminal 1 - Backend:
```bash
npm run dev:backend
```

Terminal 2 - Frontend:
```bash
npm run dev:frontend
```

6. Open your browser:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000/api

## 📚 API Documentation

See [docs/API.md](./docs/API.md) for complete API documentation.

## 🔐 Authentication Flow

1. User registers with email and password
2. Password is hashed using bcrypt
3. JWT token is generated and returned
4. Token is stored in localStorage (frontend)
5. Protected routes require valid JWT token
6. Token is validated on each API request

## 🎯 Usage

1. **Register**: Create a new account at `/register`
2. **Login**: Sign in at `/login`
3. **Dashboard**: Access protected dashboard at `/dashboard`
4. **Tasks**: Create, read, update, and delete tasks
5. **Profile**: View and update your profile

## 📝 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)

### Profile
- `GET /api/profile` - Get user profile (protected)
- `PUT /api/profile` - Update user profile (protected)

### Tasks
- `GET /api/tasks` - Get all tasks (protected)
- `POST /api/tasks` - Create new task (protected)
- `GET /api/tasks/:id` - Get task by ID (protected)
- `PUT /api/tasks/:id` - Update task (protected)
- `DELETE /api/tasks/:id` - Delete task (protected)

## 🚀 Scaling Considerations

See [docs/SCALING.md](./docs/SCALING.md) for detailed scaling strategies.

## 📄 License

ISC

