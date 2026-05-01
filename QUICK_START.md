# 🚀 Quick Start Guide

## 5-Minute Setup

### Prerequisites Check
```powershell
# Check Node.js version (should be v14+)
node --version

# Check npm version
npm --version

# Verify MongoDB is installed
mongod --version
```

### Step 1: Start MongoDB (30 seconds)
```powershell
# Option A: If MongoDB is installed as a service (Windows)
Get-Service MongoDB
# It should already be running

# Option B: If you installed MongoDB Portable or need to start manually
# Navigate to MongoDB bin folder
cd "C:\Program Files\MongoDB\Server\6.0\bin"
mongod
```

Keep this terminal open or the service running.

### Step 2: Setup Backend (2 minutes)
```powershell
# Open a new terminal window
cd backend

# Install dependencies
npm install

# Start the server
npm start
```

Expected output:
```
MongoDB Connected: localhost
Server running on port 5000
Environment: development
```

### Step 3: Run Frontend (1 minute)
```powershell
# Open a new terminal window in frontend folder
cd frontend

# Start a local server
npx http-server -p 8000
```

Or simply:
- Navigate to the `frontend` folder
- Double-click `index.html`

### Step 4: Test the Application (2 minutes)
1. Open browser: `http://localhost:8000`
2. Click "Register"
3. Fill in the form and submit
4. You should be redirected to the dashboard
5. Click "Logout" to test logout
6. Try logging in with your credentials

---

## Common Commands

### Terminal Window 1 (MongoDB)
```powershell
# Check if MongoDB is running
Get-Service MongoDB

# Or start it manually
mongod
```

### Terminal Window 2 (Backend Server)
```powershell
cd backend

# First time
npm install
npm start

# Subsequent times
npm start

# Development mode (auto-restart)
npm run dev
```

### Terminal Window 3 (Frontend)
```powershell
cd frontend

# Option 1: Using http-server
npx http-server -p 8000

# Option 2: Using Python
python -m http.server 8000

# Then open: http://localhost:8000
```

---

## Testing Accounts

After first registration, you can use:
- **Email:** any valid email you registered with
- **Password:** the password you set (min 6 characters)

---

## Verify It's Working

### Backend Health Check
Open this URL in browser:
```
http://localhost:5000/api/health
```

Should return:
```json
{
  "success": true,
  "message": "Server is running"
}
```

### Frontend Access
Open browser:
```
http://localhost:8000
```

You should see the welcome page with Register and Login buttons.

---

## Stopping Services

### Stop Backend Server
In backend terminal: Press `Ctrl + C`

### Stop Frontend Server
In frontend terminal: Press `Ctrl + C`

### Stop MongoDB
In MongoDB terminal: Press `Ctrl + C`

Or via Services (Windows):
```powershell
Stop-Service MongoDB
```

---

## File Structure Quick Reference

```
backend/
├── server.js ..................... Main server file
├── package.json .................. Dependencies
├── .env .......................... Configuration (CHANGE JWT_SECRET!)
├── config/db.js .................. MongoDB connection
├── models/User.js ................ User database schema
├── routes/auth.js ................ API endpoints
└── middleware/auth.js ............ JWT verification

frontend/
├── index.html .................... Welcome page
├── register.html ................. Registration form
├── login.html .................... Login form
├── dashboard.html ................ User dashboard
├── styles.css .................... All styling
└── script.js ..................... Utility functions
```

---

## Troubleshooting Quick Fixes

| Problem | Solution |
|---------|----------|
| "Cannot find MongoDB" | Install MongoDB from mongodb.com |
| "Port 5000 already in use" | Change PORT in .env or kill process |
| "CORS Error" | Use http-server instead of file:// |
| "Cannot connect to database" | Make sure mongod is running |
| "Invalid token" | Log in again (token expired after 7 days) |

---

## Environment Variables (.env)

Located in `/backend/.env`:

```
MONGO_URI=mongodb://localhost:27017/login-system
JWT_SECRET=your_jwt_secret_key_change_this_in_production
JWT_EXPIRE=7d
PORT=5000
NODE_ENV=development
```

**⚠️ Before Production:** Change `JWT_SECRET` to a strong random string!

---

## API Endpoints (for testing)

Use Postman or curl to test:

```bash
# Register
POST http://localhost:5000/api/auth/register
Content-Type: application/json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}

# Login
POST http://localhost:5000/api/auth/login
Content-Type: application/json
{
  "email": "john@example.com",
  "password": "password123"
}

# Dashboard (requires Authorization header with token)
GET http://localhost:5000/api/auth/dashboard
Authorization: Bearer {token}

# Logout (requires token)
GET http://localhost:5000/api/auth/logout
Authorization: Bearer {token}
```

---

## Next Steps

1. ✅ Get it running
2. ✅ Test all features
3. ✅ Read the full README.md
4. ✅ Explore the code
5. ✅ Make it your own with customizations
6. ⭐ Deploy to cloud (Heroku, Render, Vercel)

---

**Need help?** Check the main README.md file for detailed documentation!
