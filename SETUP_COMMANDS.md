# 📦 Installation & Setup Commands

## One-Time Setup

### Step 1: Install Dependencies

**Backend:**
```powershell
cd backend
npm install
```

This will install:
- express (web framework)
- mongoose (MongoDB ODM)
- bcryptjs (password hashing)
- jsonwebtoken (JWT)
- dotenv (environment variables)
- cors (cross-origin requests)
- nodemon (auto-restart in development)

**Frontend:**
No installation needed! Just open in browser or use http-server.

### Step 2: Verify Installations

**Node.js:**
```powershell
node --version
npm --version
```

**MongoDB:**
```powershell
mongod --version
```

---

## Running the Application

### Terminal 1: Start MongoDB
```powershell
# Option A: If installed as Windows service
Get-Service MongoDB

# Option B: Manual startup
mongod
```

**Expected output:**
```
[initandlisten] Listening on port 27017
```

### Terminal 2: Start Backend Server
```powershell
cd backend
npm start
```

**Expected output:**
```
MongoDB Connected: localhost
Server running on port 5000
Environment: development
```

For development with auto-reload:
```powershell
npm run dev
```

### Terminal 3: Start Frontend Server
```powershell
cd frontend

# Option A: Using http-server
npx http-server -p 8000

# Option B: Using Python 3
python -m http.server 8000

# Option C: Using Python 2
python -m SimpleHTTPServer 8000
```

**Expected output:**
```
Starting up http-server, serving ./
Hit CTRL-C to stop the server
http://localhost:8000
```

---

## Accessing the Application

Open your browser and visit:
```
http://localhost:8000
```

or directly to:
- Welcome: `http://localhost:8000/index.html`
- Register: `http://localhost:8000/register.html`
- Login: `http://localhost:8000/login.html`
- Dashboard: `http://localhost:8000/dashboard.html`

---

## Development Workflow

### Making Changes

**Backend Changes:**
1. Edit files in `backend/` folder
2. If using `npm run dev`, changes auto-reload
3. If using `npm start`, restart manually (Ctrl+C, then npm start)

**Frontend Changes:**
1. Edit files in `frontend/` folder
2. Refresh browser (F5)
3. Clear cache if needed (Ctrl+Shift+Delete)

### Viewing Logs

**Backend:**
```
- All console.log() output appears in Terminal 2
- Error messages show with stack traces
- MongoDB connection status shows on startup
```

**Frontend:**
```
- Open Browser DevTools: F12 or Right-click > Inspect
- Console tab shows all JavaScript logs
- Network tab shows API calls
```

### Database

**Access MongoDB:**
```powershell
# Open MongoDB shell
mongosh

# List databases
show databases

# Use login-system database
use login-system

# List collections
show collections

# View users
db.users.find().pretty()

# Count users
db.users.countDocuments()

# Exit
exit
```

---

## Useful Commands

### Kill a Port (if already in use)

```powershell
# Find process using port 5000
Get-NetTCPConnection -LocalPort 5000 | Select-Object -ExpandProperty OwningProcess

# Kill the process (replace PID)
Stop-Process -Id PID -Force

# Example:
Stop-Process -Id 12345 -Force
```

### Clear MongoDB Database

```powershell
mongosh
use login-system
db.users.deleteMany({})
exit
```

### Reinstall Dependencies

```powershell
cd backend

# Remove node_modules
rmdir node_modules -Recurse -Force

# Remove package-lock.json
rm package-lock.json

# Reinstall
npm install
```

---

## Environment Variables

Edit `/backend/.env`:

```env
# MongoDB Connection
MONGO_URI=mongodb://localhost:27017/login-system

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_change_this_in_production
JWT_EXPIRE=7d

# Server Configuration
PORT=5000
NODE_ENV=development
```

**For Production:**
- Change JWT_SECRET to strong random string
- Change NODE_ENV to "production"
- Update MONGO_URI to production database

---

## Testing the API

### Using Postman

1. Open Postman
2. Create requests for each endpoint:

**Register:**
```
Method: POST
URL: http://localhost:5000/api/auth/register
Body (JSON):
{
  "name": "Test User",
  "email": "test@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}
```

**Login:**
```
Method: POST
URL: http://localhost:5000/api/auth/login
Body (JSON):
{
  "email": "test@example.com",
  "password": "password123"
}
```

**Dashboard (Protected):**
```
Method: GET
URL: http://localhost:5000/api/auth/dashboard
Headers:
  Authorization: Bearer {token_from_login}
```

### Using curl (Command Line)

```powershell
# Register
$body = @{
    name = "Test User"
    email = "test@example.com"
    password = "password123"
    confirmPassword = "password123"
} | ConvertTo-Json

curl -X POST `
  -H "Content-Type: application/json" `
  -d $body `
  http://localhost:5000/api/auth/register

# Login
$body = @{
    email = "test@example.com"
    password = "password123"
} | ConvertTo-Json

curl -X POST `
  -H "Content-Type: application/json" `
  -d $body `
  http://localhost:5000/api/auth/login
```

---

## Stopping Services

To gracefully stop all services:

```powershell
# Stop Backend (in Terminal 2)
Ctrl + C

# Stop Frontend (in Terminal 3)
Ctrl + C

# Stop MongoDB (in Terminal 1)
Ctrl + C
```

Or stop services individually:

```powershell
# Stop MongoDB service
Stop-Service MongoDB

# Or if running as process, Ctrl+C in its terminal
```

---

## Debugging

### Enable Detailed Logging

Add to `/backend/server.js` before routes:

```javascript
app.use((req, res, next) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.path}`);
  next();
});
```

### Check MongoDB Connection

```powershell
# Test MongoDB connection
mongosh --eval "db.adminCommand('ping')"
```

### View Network Requests (Browser)

1. Open DevTools (F12)
2. Go to Network tab
3. Refresh page
4. Click on requests to see details

### View Console Logs (Browser)

1. Open DevTools (F12)
2. Go to Console tab
3. All errors and logs appear here

---

## Common Issues & Solutions

| Issue | Command to Fix |
|-------|---|
| MongoDB not starting | `mongod` or `Start-Service MongoDB` |
| Port 5000 in use | `Stop-Process -Id {PID} -Force` |
| Dependencies missing | `npm install` in backend folder |
| CORS errors | Use http-server, not file:// |
| Token invalid | Log in again |
| Database empty | Check MongoDB is running |

---

## Production Deployment

When ready to deploy:

1. **Build:**
```powershell
cd backend
npm install
```

2. **Configure:**
   - Update `.env` with production values
   - Set strong JWT_SECRET
   - Update MONGO_URI to production DB

3. **Deploy:**
   - Options: Heroku, Render, Azure, AWS, DigitalOcean
   - Upload to cloud platform
   - Follow platform-specific deployment steps

4. **Update Frontend:**
   - Change `http://localhost:5000` to production API URL
   - Deploy frontend to Vercel, Netlify, or same server

---

**For detailed information, see README.md**
