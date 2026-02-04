# 🚀 QUICK START GUIDE

## Step-by-Step Setup (5-10 minutes)

### ✅ **Step 1: Backend Setup**

```bash
# Navigate to backend
cd backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env with your MongoDB connection string
# Then start the server
npm start
```

**Expected output:**
```
Server running on port 5000
MongoDB connected: localhost
```

---

### ✅ **Step 2: Frontend Setup**

Open a **new terminal** and run:

```bash
# Navigate to frontend
cd frontend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Start React app
npm start
```

**Expected output:**
```
Compiled successfully!
You can now view fullstack-app-frontend in the browser.
  http://localhost:3000
```

---

### ✅ **Step 3: Test the Application**

1. Open browser: `http://localhost:3000`
2. Click **Sign Up**
3. Create account:
   - Name: `Test User`
   - Email: `test@example.com`
   - Password: `password123`
4. You're logged in! 🎉
5. Create a task to test the full flow

---

## 📌 **Important Notes**

### Database Setup (Choose One)

**Option A: Local MongoDB (Recommended for testing)**
```bash
# Install MongoDB locally via Homebrew (macOS):
brew install mongodb-community

# Start MongoDB service:
brew services start mongodb-community

# Default connection string:
MONGODB_URI=mongodb://localhost:27017/fullstack-app
```

**Option B: MongoDB Atlas (Cloud - Free Tier)**
1. Go to https://www.mongodb.com/cloud/atlas
2. Create free account
3. Create a cluster
4. Get connection string: `mongodb+srv://username:password@cluster.mongodb.net/fullstack-app?retryWrites=true&w=majority`
5. Update `.env` file in backend

---

## 🧪 **Testing the API**

### Using cURL (Terminal)

```bash
# 1. Signup
curl -X POST http://localhost:5000/api/v1/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }'

# Copy the token from response and save it as TOKEN

# 2. Get Profile (with token)
curl -X GET http://localhost:5000/api/v1/profile/me \
  -H "Authorization: Bearer TOKEN"

# 3. Create Task
curl -X POST http://localhost:5000/api/v1/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{
    "title": "My first task",
    "priority": "high"
  }'
```

### Using Postman

1. Import `POSTMAN_COLLECTION.json` into Postman
2. Replace `YOUR_TOKEN_HERE` with actual JWT token
3. Replace `TASK_ID_HERE` with actual task ID
4. Test each endpoint

---

## 🔧 **Troubleshooting**

### Port 5000 already in use?
```bash
# Kill process on port 5000 (macOS/Linux):
lsof -ti:5000 | xargs kill -9

# Then restart: npm start
```

### Port 3000 already in use?
```bash
# Specify different port:
PORT=3001 npm start
```

### MongoDB connection failed?
- Check MongoDB is running: `brew services list`
- Verify connection string in `.env`
- Check credentials if using Atlas

### JWT errors?
- Make sure `.env` has `JWT_SECRET` set
- Check token is passed in header: `Authorization: Bearer TOKEN`

---

## 📂 **Project Structure Reference**

```
Assignment/
├── backend/          ← Node.js + Express server
│   ├── server.js
│   ├── package.json
│   ├── .env          ← Create from .env.example
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   └── config/
│
├── frontend/         ← React.js app
│   ├── src/
│   ├── package.json
│   ├── .env          ← Create from .env.example
│   └── public/
│
├── README.md         ← Full documentation
├── POSTMAN_COLLECTION.json
└── QUICK_START.md    ← This file
```

---

## 🎯 **Next Steps**

After basic setup works:

1. **Test all auth flows** (signup → login → logout)
2. **Create/edit/delete tasks** from UI
3. **Test API directly** with Postman
4. **Add more features** (email verification, profile picture, etc.)
5. **Deploy** to production (Heroku, Vercel, Railway, etc.)

---

## 📚 **Useful Commands**

```bash
# Backend
npm start              # Run server
npm run dev           # Run with auto-reload (nodemon)

# Frontend
npm start             # Run React dev server
npm run build         # Build for production

# Both
npm install           # Install dependencies
npm test              # Run tests
```

---

## 🚨 **Common Issues Checklist**

- [ ] Backend running on 5000?
- [ ] Frontend running on 3000?
- [ ] MongoDB connected?
- [ ] `.env` files created in both folders?
- [ ] Dependencies installed (`node_modules` exists)?
- [ ] Ports not blocked by other apps?

---

## 💡 **Pro Tips**

- Use **VS Code REST Client** extension for quick API testing
- Keep **two terminals** open (one for backend, one for frontend)
- Check **browser DevTools** → Network tab for API issues
- Use **MongoDB Compass** to visualize database data
- Enable **nodemon** for backend auto-reload on file changes

---

**You're all set! Happy coding! 🎉**
