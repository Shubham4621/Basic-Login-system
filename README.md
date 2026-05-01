# 🔐 Full-Stack Login System

A complete, production-ready login system built with modern technologies. This project demonstrates best practices in authentication, security, and full-stack development.

## 🌟 Features

### 🎨 Frontend
- ✅ Beautiful, responsive UI (HTML, CSS, JavaScript)
- ✅ Register and Login pages with form validation
- ✅ Password visibility toggle
- ✅ Real-time error messages
- ✅ Loading indicators during API calls
- ✅ Dashboard page for authenticated users
- ✅ Remember me functionality
- ✅ Mobile-friendly design

### 🔧 Backend
- ✅ Express.js REST API
- ✅ MongoDB database with Mongoose ODM
- ✅ JWT (JSON Web Token) authentication
- ✅ bcrypt password hashing
- ✅ Protected routes middleware
- ✅ CORS enabled
- ✅ Environment configuration with dotenv

### 🔒 Security
- ✅ Passwords hashed with bcrypt (10 salt rounds)
- ✅ JWT token-based authentication
- ✅ Protected routes requiring valid tokens
- ✅ Email validation
- ✅ Input sanitization

## 📁 Project Structure

```
Login Form/
├── frontend/
│   ├── index.html           # Welcome/home page
│   ├── register.html        # Registration page
│   ├── login.html           # Login page
│   ├── dashboard.html       # Protected dashboard
│   ├── styles.css           # Global styles
│   └── script.js            # Utility functions
│
├── backend/
│   ├── server.js            # Express server entry point
│   ├── package.json         # Node dependencies
│   ├── .env                 # Environment variables
│   ├── .gitignore
│   ├── config/
│   │   └── db.js            # MongoDB connection
│   ├── models/
│   │   └── User.js          # User schema
│   ├── routes/
│   │   └── auth.js          # Authentication routes
│   └── middleware/
│       └── auth.js          # JWT verification middleware
│
└── README.md                # This file
```

## 🚀 Getting Started

### Prerequisites

Before you begin, make sure you have installed:
- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **MongoDB** - [Download](https://www.mongodb.com/try/download/community)
- A code editor (VS Code recommended)

### Step 1: Install MongoDB

#### On Windows:
1. Download MongoDB Community Edition from [mongodb.com](https://www.mongodb.com/try/download/community)
2. Run the installer and follow the setup wizard
3. MongoDB will be installed as a service and run automatically

#### Verify MongoDB is running:
```powershell
# Open PowerShell and check if MongoDB service is running
Get-Service MongoDB
```

Alternatively, you can run MongoDB locally without service installation:
```powershell
cd C:\Program Files\MongoDB\Server\6.0\bin
mongod
```

### Step 2: Backend Setup

1. **Navigate to backend directory:**
```powershell
cd backend
```

2. **Install dependencies:**
```powershell
npm install
```

3. **Configure environment variables:**

The `.env` file is already created with default values:
```
MONGO_URI=mongodb://localhost:27017/login-system
JWT_SECRET=your_jwt_secret_key_change_this_in_production
JWT_EXPIRE=7d
PORT=5000
NODE_ENV=development
```

**⚠️ For production:**
- Change `JWT_SECRET` to a strong random string
- Change `NODE_ENV` to "production"
- Update `MONGO_URI` with your production MongoDB URL

4. **Start the backend server:**
```powershell
npm start
```

Or use Nodemon for development (auto-restart on changes):
```powershell
npm run dev
```

Expected output:
```
MongoDB Connected: localhost
Server running on port 5000
Environment: development
```

### Step 3: Frontend Setup

1. **Open the frontend in a browser:**

Since the frontend is static files (HTML, CSS, JS), you can open it directly:

Option A - Open directly (simple):
- Navigate to `frontend` folder
- Double-click `index.html` to open in default browser

Option B - Use a local server (recommended):
```powershell
# Navigate to frontend folder
cd frontend

# Using Python 3
python -m http.server 8000

# Or using Node.js http-server
npx http-server -p 8000
```

Then open: `http://localhost:8000`

## 📝 API Endpoints

### Base URL
```
http://localhost:5000/api/auth
```

### 1. Register User
```
POST /register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}

Response (201):
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

### 2. Login User
```
POST /login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}

Response (200):
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

### 3. Get Dashboard (Protected)
```
GET /dashboard
Authorization: Bearer {token}

Response (200):
{
  "success": true,
  "message": "Welcome to dashboard",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "createdAt": "2024-05-01T10:30:00.000Z"
  }
}
```

### 4. Logout (Protected)
```
GET /logout
Authorization: Bearer {token}

Response (200):
{
  "success": true,
  "message": "Logout successful"
}
```

## 🧪 Testing the Application

### Test Registration:
1. Open `register.html`
2. Fill in the form with valid data
3. Click "Register"
4. You should be redirected to dashboard

### Test Login:
1. Open `login.html`
2. Enter the email and password you registered with
3. Check "Remember me" (optional)
4. Click "Login"
5. You should see your profile information on the dashboard

### Test Protected Route:
1. Login successfully
2. Try accessing dashboard.html without logging in (open new incognito window)
3. You will be redirected to login page

### Test Form Validation:
1. Try submitting empty fields
2. Try invalid email format
3. Try passwords less than 6 characters
4. Try mismatched passwords
- All should show appropriate error messages

## 🔄 How Authentication Works

```
1. User Registration
   ├── User provides: name, email, password
   ├── Password is hashed with bcrypt (10 rounds)
   ├── User document saved to MongoDB
   └── JWT token generated and sent to client

2. User Login
   ├── User provides: email, password
   ├── User found in database
   ├── Password compared with hashed password
   ├── If match: JWT token generated
   └── Token stored in localStorage (frontend)

3. Accessing Protected Routes
   ├── Client sends request with token in Authorization header
   ├── Middleware verifies token signature
   ├── If valid: request proceeds
   └── If invalid: 401 error returned

4. Logout
   ├── Token removed from localStorage
   └── User redirected to login page
```

## 📊 Database Schema

### User Collection
```javascript
{
  _id: ObjectId,
  name: String,              // User's full name (min 2 chars)
  email: String,             // Unique email (validated)
  password: String,          // Hashed with bcrypt
  createdAt: Date,           // Auto-generated
  updatedAt: Date,           // Auto-generated
  timestamps: true
}
```

## 🛠️ Configuration

### Environment Variables (.env)

| Variable | Description | Default |
|----------|-------------|---------|
| `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017/login-system` |
| `JWT_SECRET` | Secret key for JWT signing | `your_jwt_secret_key_change_this_in_production` |
| `JWT_EXPIRE` | JWT token expiration time | `7d` |
| `PORT` | Server port | `5000` |
| `NODE_ENV` | Environment | `development` |

## 🐛 Troubleshooting

### MongoDB Connection Error
```
Error connecting to MongoDB: connect ECONNREFUSED 127.0.0.1:27017
```
**Solution:** Make sure MongoDB is running:
```powershell
# Check if MongoDB service is running
Get-Service MongoDB

# Or start it manually
mongod
```

### CORS Error
```
Access to XMLHttpRequest at 'http://localhost:5000/...' from origin 'file://...'
```
**Solution:** Use http-server instead of opening HTML files directly:
```powershell
cd frontend
npx http-server -p 8000
```

### Token Expires
If you see "Invalid token" error after 7 days, it's because the JWT token has expired. Simply log in again to get a new token.

### Port Already in Use
```
Error: listen EADDRINUSE: address already in use :::5000
```
**Solution:** Kill the process using port 5000 or change the PORT in .env file:
```powershell
# Kill process using port 5000
Get-Process -Id (Get-NetTCPConnection -LocalPort 5000).OwningProcess | Stop-Process
```

## 🚀 Bonus Features Implemented

- ✅ **Logout Functionality** - Clears token and redirects to login
- ✅ **Remember Me** - Saves email to localStorage for quick login
- ✅ **Password Visibility Toggle** - Toggle between password and text
- ✅ **Dashboard** - Shows user information after login
- ✅ **Form Validation** - Client-side validation for all inputs
- ✅ **Loading Indicators** - Shows loader during API calls
- ✅ **Responsive Design** - Works on mobile, tablet, and desktop

## 📚 Tech Stack Details

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with flexbox and grid
- **Vanilla JavaScript** - No frameworks, pure ES6+
- **Fetch API** - For HTTP requests

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **bcryptjs** - Password hashing
- **jsonwebtoken** - JWT implementation
- **CORS** - Cross-origin requests
- **dotenv** - Environment variables

## 🔐 Security Best Practices Implemented

1. **Password Hashing** - bcrypt with 10 salt rounds
2. **JWT Tokens** - Stateless authentication
3. **Protected Routes** - Middleware validation
4. **Input Validation** - Email and password verification
5. **CORS** - Configured for development
6. **Unique Emails** - Database index on email field
7. **Token Expiration** - JWT expires in 7 days

## 📖 Learning Outcomes

This project demonstrates:
- Full-stack development workflow
- REST API design and implementation
- Database modeling with Mongoose
- Authentication and authorization
- Password security with bcrypt
- JWT token management
- Frontend-backend integration
- Error handling and validation
- Responsive web design

## 📄 License

This project is open source and available for personal and educational use.

## 🤝 Contributing

Feel free to fork this project and submit pull requests with improvements!

## 💡 Next Steps / Enhancements

Consider adding these features:
- [ ] Email verification on registration
- [ ] Forgot password functionality
- [ ] Two-factor authentication (2FA)
- [ ] OAuth (Google, GitHub login)
- [ ] Rate limiting on API endpoints
- [ ] Refresh token rotation
- [ ] User profile update endpoint
- [ ] Password change endpoint
- [ ] Delete account functionality
- [ ] Admin dashboard
- [ ] Deployment to cloud (Heroku, AWS, Azure)

## 🆘 Support

If you encounter any issues:
1. Check the Troubleshooting section above
2. Review the console for error messages
3. Verify MongoDB is running
4. Ensure all dependencies are installed
5. Check that ports 5000 and 8000 are available

---

**Happy coding! 🎉**

Created with ❤️ for learning full-stack development
