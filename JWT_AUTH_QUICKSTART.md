# Quick Start - JWT Authentication

## 🎯 What Changed?

Clerk authentication has been completely removed and replaced with a custom JWT-based authentication system using bcryptjs for password hashing and jsonwebtoken for token management.

## ⚡ Quick Setup (5 minutes)

### 1. Install Dependencies
```bash
npm install
```

### 2. Update `.env` File
Replace the Clerk variables with:
```env
# JWT Configuration (CHANGE THESE IN PRODUCTION!)
JWT_SECRET=your-super-secret-jwt-key-change-in-production-12345678
JWT_REFRESH_SECRET=your-super-secret-refresh-key-change-in-production
JWT_EXPIRATION=15m
REFRESH_TOKEN_EXPIRATION=7d
BCRYPT_ROUNDS=10
```

### 3. Run Database Migration (if using PostgreSQL)
If you have an existing database, run:
```bash
psql postgresql://user:password@host:5432/dbname < database/migrate_from_clerk_to_jwt.sql
```

### 4. Start Backend
```bash
npm run dev:server
```

### 5. Start Frontend (new terminal)
```bash
npm run dev
```

### 6. Test It!
- Go to http://localhost:5173/auth
- Register a new account
- Log in and enjoy! 🎉

---

## 📚 Important Files

| File | Purpose |
|------|---------|
| `server/auth/authService.js` | JWT token generation, password hashing |
| `src/context/AuthContext.jsx` | Frontend auth state & token management |
| `src/pages/AuthPage.jsx` | Login & registration forms |
| `database/schema_pgadmin.sql` | Updated DB schema (no clerk_id) |
| `database/migrate_from_clerk_to_jwt.sql` | Migration script for existing DB |
| `CLERK_TO_JWT_MIGRATION.md` | Detailed migration guide |

---

## 🔐 Password Requirements

Users must create passwords with:
- ✅ 8+ characters
- ✅ At least one UPPERCASE letter (A-Z)
- ✅ At least one lowercase letter (a-z)
- ✅ At least one number (0-9)
- ✅ At least one special character (!@#$%^&*...)

Example: `MyPassword123!`

---

## 🚀 Deployed to Production?

1. **Generate secure secrets:**
   ```bash
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   # Run twice - use once for JWT_SECRET, once for JWT_REFRESH_SECRET
   ```

2. **Set env vars on your platform** (Vercel, Render, etc):
   - `JWT_SECRET` = your generated secure string
   - `JWT_REFRESH_SECRET` = another generated secure string
   - `DATABASE_URL` = your production database
   - `REDIS_URL` = if using execution queue

3. **Run migration** on production database:
   ```bash
   psql $DATABASE_URL < database/migrate_from_clerk_to_jwt.sql
   ```

4. **Deploy!**

---

## 🐛 Common Issues

### "Password is too weak"
Your password doesn't meet the requirements. Add more variety:
- Missing uppercase? Add "A"
- Missing number? Add "1"
- Missing special char? Add "!"

### "Email already registered"
Try logging in instead, or use a different email.

### "Cannot reach backend server"
Ensure:
- Backend is running (`npm run dev:server`)
- Frontend is running (`npm run dev`)
- Check .env has correct values

### "Invalid token" or "Unauthorized"
- Token might have expired → refresh the page
- Database migration might not have run
- Check backend console for errors

---

## ✨ What Still Works

Everything! All your existing features:
- 🎯 Projects & collaboration
- 📝 File management
- 💬 Chat
- ▶️ Code execution
- 🤖 AI assistant
- 🎙️ Voice channels
- 🔑 Role-based access

---

## 📖 Full Documentation

See `CLERK_TO_JWT_MIGRATION.md` for:
- Complete list of changes
- Detailed migration steps
- API reference
- Security best practices
- Troubleshooting guide

---

**That's it! You're ready to go.** 🚀
