# Full-Stack Task Management Application

A complete full-stack application built with **React.js** (frontend) and **Node.js + Express** (backend) featuring user authentication, profile management, and task CRUD operations.

---

## 📋 Tech Stack

### Frontend
- **React.js** 18.2+
- **React Router DOM** v6 (routing)
- **Axios** (HTTP client)
- **CSS3** (styling)

### Backend
- **Node.js** + **Express** 4.18+
- **MongoDB** (database)
- **Mongoose** 7.0+ (ODM)
- **bcrypt** (password hashing)
- **jsonwebtoken** (JWT authentication)
- **CORS** (cross-origin requests)

---

## 🚀 Quick Start

### Prerequisites
- Node.js (v14+)
- npm or yarn
- MongoDB (local or MongoDB Atlas)

### Backend Setup

1. **Navigate to backend folder:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create `.env` file** (copy from `.env.example`):
   ```bash
   cp .env.example .env
   ```

4. **Configure `.env`:**
   ```
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/fullstack-app
   JWT_SECRET=your-super-secret-jwt-key-change-in-production
   ```

5. **Start the server:**
   ```bash
   npm start
   # or for development with auto-reload:
   npm run dev
   ```

   Server runs on `http://localhost:5000`

---

### Frontend Setup

1. **Navigate to frontend folder:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create `.env` file** (copy from `.env.example`):
   ```bash
   cp .env.example .env
   ```

4. **Configure `.env`:**
   ```
   REACT_APP_API_URL=http://localhost:5000/api/v1
   ```

5. **Start the app:**
   ```bash
   npm start
   ```

   App runs on `http://localhost:3000`

---

## 🔐 Authentication Flow

1. **Signup** (`/signup`)
   - User creates account with email, password, and name
   - Password hashed with bcrypt (10 rounds)
   - JWT token generated and stored in localStorage

2. **Login** (`/login`)
   - User logs in with email and password
   - Backend verifies password and returns JWT
   - Token stored in localStorage

3. **Protected Routes**
   - Dashboard accessible only with valid JWT
   - Token sent in `Authorization: Bearer <token>` header
   - Invalid/expired tokens redirect to login

4. **Logout**
   - Clears JWT from localStorage
   - Redirects to login page

---

## 📝 API Endpoints

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/signup` | Register new user |
| POST | `/api/v1/auth/login` | Login user |

**Signup Request:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Login Request:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

---

### Profile (Protected Routes)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/profile/me` | Get user profile |
| PUT | `/api/v1/profile/me` | Update user profile |

**Update Profile Request:**
```json
{
  "name": "Jane Doe",
  "bio": "Software engineer"
}
```

---

### Tasks (Protected Routes)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/tasks` | Create task |
| GET | `/api/v1/tasks` | Get all user tasks |
| GET | `/api/v1/tasks/:id` | Get single task |
| PUT | `/api/v1/tasks/:id` | Update task |
| DELETE | `/api/v1/tasks/:id` | Delete task |

**Create Task Request:**
```json
{
  "title": "Complete project",
  "description": "Finish the full-stack app",
  "priority": "high"
}
```

**Query Parameters for GET /api/v1/tasks:**
- `status` - Filter by status (pending, in-progress, completed)
- `priority` - Filter by priority (low, medium, high)
- `search` - Search by title

**Example:** `GET /api/v1/tasks?status=pending&priority=high&search=urgent`

---

## 📁 Project Structure

```
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   │   └── axiosConfig.js       # Axios instance with JWT interceptor
│   │   ├── components/
│   │   │   ├── PrivateRoute.js      # Protected route wrapper
│   │   │   └── TaskList.js          # Task list display component
│   │   ├── pages/
│   │   │   ├── Signup.js            # Signup page
│   │   │   ├── Login.js             # Login page
│   │   │   └── Dashboard.js         # Main dashboard
│   │   ├── styles/
│   │   │   ├── Auth.css             # Auth pages styling
│   │   │   ├── Dashboard.css        # Dashboard styling
│   │   │   └── TaskList.css         # Task list styling
│   │   ├── App.js                   # Main app component
│   │   ├── App.css                  # App styling
│   │   ├── index.js                 # React entry point
│   │   └── index.css                # Global styles
│   ├── public/
│   │   └── index.html               # HTML template
│   ├── package.json
│   ├── .env.example
│   └── .gitignore
│
├── backend/
│   ├── config/
│   │   └── db.js                    # MongoDB connection
│   ├── middleware/
│   │   └── authMiddleware.js        # JWT verification middleware
│   ├── models/
│   │   ├── User.js                  # User schema
│   │   └── Task.js                  # Task schema
│   ├── routes/
│   │   ├── auth.js                  # Auth endpoints
│   │   ├── profile.js               # Profile endpoints
│   │   └── tasks.js                 # Task endpoints
│   ├── server.js                    # Express server setup
│   ├── package.json
│   ├── .env.example
│   └── .gitignore
│
└── README.md                         # This file
```

---

## 🧪 Testing Endpoints with cURL

### Signup
```bash
curl -X POST http://localhost:5000/api/v1/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }'
```

### Login
```bash
curl -X POST http://localhost:5000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

### Get Profile (replace TOKEN with actual JWT)
```bash
curl -X GET http://localhost:5000/api/v1/profile/me \
  -H "Authorization: Bearer TOKEN"
```

### Create Task
```bash
curl -X POST http://localhost:5000/api/v1/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{
    "title": "My first task",
    "description": "Description of the task",
    "priority": "high"
  }'
```

---

## 🔒 Security Features

- ✅ Passwords hashed with bcrypt (10 rounds)
- ✅ JWT-based authentication (7-day expiration)
- ✅ Protected routes require valid JWT token
- ✅ Input validation on frontend & backend
- ✅ Email format validation (regex)
- ✅ Password minimum length: 6 characters
- ✅ CORS enabled for cross-origin requests
- ✅ User-specific data isolation (users can only access own tasks)

---

## 📦 Demo Credentials

You can test the app with these credentials after signup:

```
Email: demo@example.com
Password: demo123456
Name: Demo User
```

---

## 🚀 Deployment & Scaling

### Frontend (React)
- **Vercel:** Automatic deployment from GitHub
  ```bash
  vercel deploy
  ```
- **Netlify:** Connect GitHub repo and auto-deploy
- **Build for production:**
  ```bash
  npm run build
  ```

### Backend (Node.js)
- **Heroku:**
  ```bash
  heroku create your-app-name
  heroku config:set MONGODB_URI=<your-atlas-uri>
  git push heroku main
  ```
- **Railway, Render, or AWS:**
  - Set environment variables in deployment platform
  - Deploy from GitHub

### Database
- **MongoDB Atlas** (recommended for cloud)
  - Create free cluster at https://www.mongodb.com/cloud/atlas
  - Get connection string and add to backend `.env`

### Optimization Tips
- **Database Indexing:** Add indexes on frequently queried fields
  ```javascript
  // In models/User.js:
  userSchema.index({ email: 1 });
  
  // In models/Task.js:
  taskSchema.index({ userId: 1, createdAt: -1 });
  ```
- **Caching:** Use Redis for frequently accessed user profiles
- **Environment Variables:** Never commit secrets to Git
- **CORS:** Restrict origins in production
  ```javascript
  app.use(cors({
    origin: process.env.FRONTEND_URL
  }));
  ```
- **Rate Limiting:** Add rate limiter to prevent abuse
- **Error Logging:** Use services like Sentry for error tracking

---

## 🛠️ Development Notes

### Frontend
- Uses React Hooks for state management
- React Router for client-side routing
- localStorage for JWT persistence
- Axios interceptors for automatic token injection

### Backend
- RESTful API design
- Middleware pattern for auth verification
- Mongoose pre-hooks for password hashing
- Query parameters for filtering/searching

---

## 📝 License

This project is open source and available under the MIT License.

---

## 🤝 Support

For issues or questions, please create an issue in the repository or contact the development team.

---

**Happy coding! 🎉**
