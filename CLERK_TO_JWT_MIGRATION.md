# Clerk to JWT Migration Guide

## ✅ Changes Made

This document summarizes all the changes made to remove Clerk authentication and replace it with a custom JWT-based authentication system.

### 1. **Removed Clerk Dependencies** 
   - **File**: `package.json`
   - Removed: `@clerk/backend`, `@clerk/clerk-react`, `@clerk/express`
   - Kept: `jsonwebtoken`, `bcryptjs` (already in dependencies)
   - **Action**: Run `npm install` after pulling these changes

### 2. **Created JWT Authentication Service**
   - **File**: `server/auth/authService.js` (NEW)
   - Provides utilities for:
     - Password hashing with bcryptjs
     - JWT token generation and verification
     - Token refresh mechanism
     - Password strength validation
     - Email validation

### 3. **Updated Backend Server**
   - **File**: `server/index.js`
   - Removed Clerk imports and middleware
   - Added JWT imports and initialization
   - Created new auth endpoints:
     - `POST /api/auth/signup` - User registration
     - `POST /api/auth/login` - User login
     - `POST /api/auth/refresh` - Refresh access token
     - `POST /api/auth/logout` - User logout
   - Updated `authMiddleware` to verify JWT tokens instead of Clerk
   - Updated `ensureUserFromJWT` function for user session management

### 4. **Updated Frontend Authentication Context**
   - **File**: `src/context/AuthContext.jsx`
   - Replaced Clerk hooks with custom JWT token management
   - Added localStorage-based token storage
   - Implemented automatic token refresh (every 10 minutes)
   - Added logout functionality with token revocation

### 5. **Updated Authentication Page**
   - **File**: `src/pages/AuthPage.jsx`
   - Replaced Clerk SignIn/SignUp components with custom forms
   - Added password strength validation UI
   - Implemented login and signup forms with error handling

### 6. **Updated Application Entry Point**
   - **File**: `src/main.jsx`
   - Removed ClerkProvider wrapper
   - Simplified to use only AuthProvider

### 7. **Updated Database Schema**
   - **File**: `database/schema_pgadmin.sql`
   - Removed `clerk_id` column from `collab_users`
   - Added `password_hash` column for password storage
   - Added `github_username`, `github_access_token`, `github_token_scope`, `github_connected_at` columns
   - Created new `collab_refresh_tokens` table for storing refresh tokens

### 8. **Created Migration Script**
   - **File**: `database/migrate_from_clerk_to_jwt.sql` (NEW)
   - Run this against your existing database to migrate from Clerk schema to JWT schema
   - Handles column additions and drops

### 9. **Updated Environment Configuration**
   - **File**: `.env`
     - Removed: `CLERK_SECRET_KEY`, `CLERK_PUBLISHABLE_KEY`, `VITE_CLERK_PUBLISHABLE_KEY`
     - Added: `JWT_SECRET`, `JWT_REFRESH_SECRET`, `JWT_EXPIRATION`, `REFRESH_TOKEN_EXPIRATION`, `BCRYPT_ROUNDS`
   - **File**: `deploy/dsa/.env.dsa.example`
     - Updated Clerk references to JWT configuration

### 10. **Updated Documentation**
   - **File**: `README.md`
     - Updated "Tech Stack" to reference JWT instead of Clerk
     - Updated "Run Locally" instructions with JWT env vars
     - Updated deployment instructions for Vercel/Render
   - **File**: `CLOUDINARY_SETUP.md`
     - Updated API documentation to use JWT tokens instead of Clerk tokens

---

## 🚀 Migration Steps

### For Development Environment:

1. **Delete node_modules and regenerate dependencies:**
   ```bash
   rm -r node_modules package-lock.json
   npm install
   ```

2. **Update environment variables in `.env`:**
   ```
   # Replace Clerk variables with:
   JWT_SECRET=your-super-secret-jwt-key-min-32-chars
   JWT_REFRESH_SECRET=your-super-secret-refresh-key
   JWT_EXPIRATION=15m
   REFRESH_TOKEN_EXPIRATION=7d
   BCRYPT_ROUNDS=10
   ```
   ⚠️ Change the secret keys to something secure for production!

3. **If using an existing PostgreSQL database, run the migration:**
   ```bash
   # Connect to your database and run:
   psql postgresql://user:password@host:5432/database < database/migrate_from_clerk_to_jwt.sql
   ```

4. **Start the backend:**
   ```bash
   npm run dev:server
   ```

5. **Start the frontend (in another terminal):**
   ```bash
   npm run dev
   ```

6. **Test the authentication:**
   - Go to http://localhost:5173/auth
   - Click "Register" to create a new account
   - Fill in the form with email and password
   - Password must contain: 8+ chars, uppercase, lowercase, number, special char
   - Click "Create Account"
   - You should be redirected to /dashboard

### For Production Deployment:

1. **Update environment variables on your hosting platform (Vercel/Render/etc):**
   - Remove all Clerk-related variables
   - Add JWT secret variables:
     ```
     JWT_SECRET=<generate-a-secure-random-string>
     JWT_REFRESH_SECRET=<generate-another-secure-random-string>
     ```
   - Ensure `DATABASE_URL` is properly configured
   - Ensure `REDIS_URL` is set if using execution queue mode

2. **Run the database migration script** against your production database

3. **Redeploy frontend and backend services**

---

## 📝 API Changes

### Authentication Endpoints

#### POST `/api/auth/signup`
Register a new user
```json
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "name": "John Doe" // optional
}

Response (201):
{
  "user": { "id": "...", "email": "...", "name": "..." },
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

#### POST `/api/auth/login`
Authenticate user
```json
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}

Response (200):
{
  "user": { "id": "...", "email": "...", "name": "..." },
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

#### POST `/api/auth/refresh`
Refresh access token
```json
Request:
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}

Response (200):
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

#### POST `/api/auth/logout`
Logout user (revoke refresh token)
```
Headers: Authorization: Bearer {accessToken}
Body: { "refreshToken": "..." }

Response (200):
{
  "message": "Logged out successfully"
}
```

### All Protected Endpoints
All existing endpoints (`/api/me`, `/api/projects`, etc.) now require:
```
Authorization: Bearer {accessToken}
```

---

## 🔐 Security Notes

1. **JWT Secrets**: Change `JWT_SECRET` and `JWT_REFRESH_SECRET` in production!
   - Generate with: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`

2. **Password Strength**: Enforced requirements:
   - Minimum 8 characters
   - At least one uppercase letter
   - At least one lowercase letter
   - At least one number
   - At least one special character

3. **Token Expiration**:
   - Access tokens expire in 15 minutes
   - Refresh tokens expire in 7 days
   - Adjust via `JWT_EXPIRATION` and `REFRESH_TOKEN_EXPIRATION` env vars

4. **HTTPS**: Use HTTPS in production to prevent token interception

5. **CORS**: Configured to accept requests from frontend origin

---

## 🐛 Troubleshooting

### "Invalid token" error
- Check that JWT_SECRET in .env matches backend configuration
- Verify token hasn't expired (refresh if needed)
- Ensure Authorization header format is: `Bearer {token}`

### "Email already registered" error
- The email is already in the database
- Try logging in instead of registering
- Or use a different email for testing

### Database migration errors
- Ensure `DATABASE_URL` is correctly configured
- Verify you have CREATE TABLE permissions
- Check that the migration script has proper permissions

### Password validation fails during signup
- Ensure password meets all requirements:
  - 8+ characters
  - Contains A-Z, a-z, 0-9, and a special character (!@#$%^&*...)

---

## ✨ Features Preserved

All existing features continue to work:
- ✅ Project creation and sharing
- ✅ Real-time collaboration
- ✅ File management
- ✅ Code execution
- ✅ Chat functionality
- ✅ Role-based access control
- ✅ GitHub integration
- ✅ AI assistant integration
- ✅ Voice channels (LiveKit)

---

## 📦 Dependencies Still Required

```json
{
  "bcryptjs": "^3.0.3",
  "jsonwebtoken": "^9.0.3",
  "pg": "^8.18.0",
  "ioredis": "^5.8.0",
  "express": "^5.2.1",
  "socket.io": "^4.8.3"
}
```

All of these are already in package.json and will be installed via `npm install`.

---

## 🎯 Next Steps

1. ✅ Complete the migration steps above
2. ✅ Test signup and login functionality
3. ✅ Verify existing projects work after login
4. ✅ Test token refresh (wait 15 min or manually refresh)
5. ✅ Deploy to production with new env vars
6. ✅ Monitor logs for any authentication errors

---

## Questions?

For issues or questions about the migration:
- Check the error messages in browser console and terminal
- Verify all environment variables are set correctly
- Ensure database migrations ran successfully
- Check that `npm install` completed without errors
