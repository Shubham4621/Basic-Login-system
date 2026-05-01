# ✅ Testing Checklist

Use this checklist to verify all features are working correctly.

---

## 🌐 Frontend Tests

### Navigation & UI
- [ ] Welcome page loads correctly at `/index.html`
- [ ] Register button navigates to `/register.html`
- [ ] Login button navigates to `/login.html`
- [ ] Dashboard button visible after login
- [ ] Responsive design works on mobile (F12 > Toggle device toolbar)

### Register Page
- [ ] Page loads without errors
- [ ] Form has all 5 fields: name, email, password, confirm password, submit button
- [ ] Password visibility toggle works (eye icon)
- [ ] Form styling is clean and modern

### Register Form Validation
- [ ] **Empty Name:** Shows error "Name is required"
- [ ] **Short Name:** Shows error "Name must be at least 2 characters"
- [ ] **Empty Email:** Shows error "Email is required"
- [ ] **Invalid Email:** Shows error "Please enter a valid email" (try: test, test@, test@.com)
- [ ] **Empty Password:** Shows error "Password is required"
- [ ] **Short Password:** Shows error "Password must be at least 6 characters" (try: 12345)
- [ ] **Empty Confirm:** Shows error "Confirm password is required"
- [ ] **Mismatched Passwords:** Shows error "Passwords do not match"
- [ ] **All Valid:** Form submits and redirects to dashboard

### Register Success
- [ ] Loader appears during submission
- [ ] Success message shows: "Registration successful! Redirecting..."
- [ ] After 1.5 seconds, redirects to dashboard
- [ ] Token is saved to localStorage (F12 > Application > Local Storage)

### Register Errors
- [ ] **Email Already Exists:** Shows error "User already exists with this email"
- [ ] **Invalid Input:** Shows appropriate error messages
- [ ] **Server Error:** Shows "Registration failed" message

### Login Page
- [ ] Page loads without errors
- [ ] Form has all 4 fields: email, password, remember me, submit button
- [ ] Password visibility toggle works (eye icon)
- [ ] "Remember me" checkbox is clickable
- [ ] "Don't have account?" link goes to register page

### Login Form Validation
- [ ] **Empty Email:** Shows error "Email is required"
- [ ] **Invalid Email:** Shows error "Please enter a valid email"
- [ ] **Empty Password:** Shows error "Password is required"
- [ ] **All Valid:** Form submits successfully

### Login Success
- [ ] Loader appears during submission
- [ ] Success message shows: "Login successful! Redirecting..."
- [ ] After 1.5 seconds, redirects to dashboard
- [ ] Token is saved to localStorage

### Login Errors
- [ ] **Wrong Password:** Shows error "Invalid credentials"
- [ ] **Non-existent Email:** Shows error "Invalid credentials"
- [ ] **Both Messages Generic:** Doesn't reveal which field is wrong (security best practice)

### Remember Me Feature
- [ ] **Checked:** Email saved to localStorage
- [ ] **Unchecked:** Email not saved
- [ ] **On Return Visit:** If checked before, email pre-fills in login form

### Password Visibility Toggle
- [ ] **Register Password Field:** Eye icon toggles between • • • and actual text
- [ ] **Register Confirm Field:** Eye icon works independently
- [ ] **Login Password Field:** Eye icon toggles between • • • and actual text

### Dashboard Page
- [ ] Page requires login (try accessing directly with new incognito window)
- [ ] Shows welcome message with user's first name
- [ ] Displays user information: name, email, member since date
- [ ] Features list shows 6 checkmarks
- [ ] Logout button present in top right
- [ ] Responsive design works on mobile

### Logout
- [ ] Logout button is clickable
- [ ] After click, redirected to login page
- [ ] Token removed from localStorage
- [ ] Cannot access dashboard without logging in again

### Error Handling
- [ ] All API errors show user-friendly messages
- [ ] No sensitive information in error messages
- [ ] Console doesn't show unhandled errors (F12 > Console)

---

## 🔧 Backend Tests

### Server Startup
- [ ] Backend starts without errors: `npm start`
- [ ] Shows: "MongoDB Connected: localhost"
- [ ] Shows: "Server running on port 5000"
- [ ] Shows: "Environment: development"

### Health Check API
- [ ] `GET http://localhost:5000/api/health` returns 200
- [ ] Response: `{"success": true, "message": "Server is running"}`

### Register API (POST /api/auth/register)
- [ ] **Valid Request:** Returns 201 with token and user data
- [ ] **Missing Field:** Returns 400 with error message
- [ ] **Invalid Email:** Returns 400 with error message
- [ ] **Short Password:** Returns 400 with error message
- [ ] **Password Mismatch:** Returns 400 with error message
- [ ] **Email Exists:** Returns 400 with appropriate error
- [ ] **Token Generated:** Token is valid JWT format

### Login API (POST /api/auth/login)
- [ ] **Valid Credentials:** Returns 200 with token and user data
- [ ] **Missing Email:** Returns 400 with error
- [ ] **Missing Password:** Returns 400 with error
- [ ] **Wrong Password:** Returns 401 "Invalid credentials"
- [ ] **Wrong Email:** Returns 401 "Invalid credentials"
- [ ] **Token Generated:** Token is valid JWT format

### Dashboard API (GET /api/auth/dashboard)
- [ ] **Valid Token:** Returns 200 with user information
- [ ] **Missing Token:** Returns 401 "Not authorized..."
- [ ] **Invalid Token:** Returns 401 "Invalid token"
- [ ] **Expired Token:** Returns 401 "Invalid token"

### Logout API (GET /api/auth/logout)
- [ ] **Valid Token:** Returns 200 with success message
- [ ] **Missing Token:** Returns 401
- [ ] **Invalid Token:** Returns 401

---

## 💾 Database Tests

### MongoDB Connection
- [ ] MongoDB service is running
- [ ] Backend connects successfully on startup
- [ ] No connection errors in console

### User Collection
- [ ] After registration, new user appears in MongoDB
- [ ] `db.users.find()` shows registered users
- [ ] User has fields: name, email, password (hashed), createdAt, updatedAt

### Data Integrity
- [ ] Email field is unique (duplicate registration fails)
- [ ] Password is hashed (not stored as plain text)
- [ ] User can login after registration
- [ ] User cannot login with wrong password

### Data Validation
- [ ] Empty name field fails validation
- [ ] Invalid email format fails validation
- [ ] Short password (< 6 chars) fails validation

---

## 🔐 Security Tests

### Password Hashing
- [ ] Password not stored as plain text in database
- [ ] Password appears as long hash in MongoDB (starts with $2a or $2b)
- [ ] Same password hashes differently each time (bcrypt salting works)

### JWT Token
- [ ] Token format is valid JWT (3 parts separated by dots)
- [ ] Token can be decoded (use jwt.io - don't use real tokens for security!)
- [ ] Token expires after 7 days (configured in .env)
- [ ] Invalid token rejected by protected routes

### CORS
- [ ] Frontend can make requests to backend without CORS errors
- [ ] Requests include proper headers

### Protected Routes
- [ ] Cannot access `/dashboard` without valid token
- [ ] 401 error when token missing
- [ ] 401 error when token invalid
- [ ] 200 success when token valid

### Input Validation
- [ ] Email format strictly validated (no spaces, @, domain)
- [ ] Password length minimum enforced
- [ ] Name length minimum enforced
- [ ] Empty fields rejected

---

## 📱 Responsive Design Tests

### Mobile (320px - 480px)
- [ ] All text is readable
- [ ] Buttons are clickable (44px+ height)
- [ ] Forms are single column
- [ ] No horizontal scroll

### Tablet (481px - 768px)
- [ ] Layout adjusts nicely
- [ ] All elements visible
- [ ] Forms are easy to fill

### Desktop (769px+)
- [ ] Full layout is displayed
- [ ] Centered content with max-width
- [ ] Spacing looks proportional

Test with: F12 > Toggle device toolbar > Select devices

---

## 🔄 Full User Journey Test

### Complete Flow
1. [ ] Open `http://localhost:8000`
2. [ ] See welcome page with Register and Login buttons
3. [ ] Click Register
4. [ ] Fill form with:
   - Name: "Test User"
   - Email: "test@example.com"
   - Password: "password123"
   - Confirm: "password123"
5. [ ] Submit form
6. [ ] See success message
7. [ ] Redirected to dashboard
8. [ ] See welcome message and user info
9. [ ] Click Logout
10. [ ] Redirected to login page
11. [ ] Email field is cleared (not remembered)
12. [ ] Click Remember Me checkbox
13. [ ] Fill email: "test@example.com"
14. [ ] Fill password: "password123"
15. [ ] Submit
16. [ ] Back on dashboard
17. [ ] Logout
18. [ ] Return to login page
19. [ ] See email "test@example.com" pre-filled (remembered)
20. [ ] Fill password and login
21. [ ] Successfully on dashboard

### Complete Flow Results
- [ ] All 20 steps completed without errors
- [ ] No console errors (F12 > Console)
- [ ] User experience is smooth
- [ ] All error messages are helpful

---

## 🐛 Bug/Edge Case Tests

### Browser Behavior
- [ ] Works in Chrome
- [ ] Works in Firefox
- [ ] Works in Edge
- [ ] localStorage works (verified in DevTools)

### Session Management
- [ ] Cannot access dashboard in new incognito window (no token)
- [ ] Token persists across page refreshes
- [ ] Logout clears token
- [ ] Old token doesn't work after logout

### Form Edge Cases
- [ ] Spaces-only input treated as empty (name: "   ")
- [ ] Extra spaces trimmed from inputs
- [ ] Very long names accepted (if under limit)
- [ ] Special characters in name accepted (John O'Brien)
- [ ] International email addresses work
- [ ] Multiple dots in domain work (mail.company.co.uk)

### API Edge Cases
- [ ] Multiple rapid registrations don't cause duplicate issues
- [ ] Multiple rapid logins work correctly
- [ ] Server stays responsive under load
- [ ] Network timeout shows appropriate error

---

## 📊 Performance Tests

### Load Times
- [ ] Page load: < 2 seconds
- [ ] Form submission: < 2 seconds
- [ ] Dashboard load: < 2 seconds

### Browser Performance
- [ ] No memory leaks (DevTools > Memory)
- [ ] No excessive CPU usage
- [ ] Smooth animations (60fps)

---

## ✨ Feature Completeness

### Required Features
- [ ] ✅ Frontend Register page
- [ ] ✅ Frontend Login page
- [ ] ✅ Frontend form validation
- [ ] ✅ Backend POST /register
- [ ] ✅ Backend POST /login
- [ ] ✅ Backend GET /dashboard (protected)
- [ ] ✅ MongoDB User schema
- [ ] ✅ Password hashing (bcrypt)
- [ ] ✅ JWT token authentication
- [ ] ✅ Protected route middleware

### Bonus Features
- [ ] ✅ Logout functionality
- [ ] ✅ Remember me checkbox
- [ ] ✅ Password visibility toggle
- [ ] ✅ Dashboard page
- [ ] ✅ Error/success messages
- [ ] ✅ Loading indicators
- [ ] ✅ Responsive design

---

## 📝 Testing Notes

### Date Tested: _______________
### Tester Name: _______________
### Browser/OS: _______________

**Issues Found:**
1. ___________________________________
2. ___________________________________
3. ___________________________________

**Additional Notes:**
________________________________

---

## ✅ Final Checklist

- [ ] All required features working
- [ ] All bonus features working
- [ ] No critical bugs
- [ ] No console errors
- [ ] Responsive on all devices
- [ ] Security best practices followed
- [ ] Code is clean and documented
- [ ] Ready for production (after setup changes)

**Overall Status:** __________ (Ready / Needs Work)

---

**Congratulations on testing! 🎉**
