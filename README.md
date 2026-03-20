# SecureAuth Pro – Full Stack Authentication System

This project demonstrates a modern, production-ready user authentication system using Node.js, Express, MySQL (via Sequelize), and a responsive frontend with glassmorphism design.

## Features

- 🔐 User registration with bcrypt hashing
- 🔑 Secure login issuing JWT tokens
- 🚪 Protected routes with token verification
- 👥 Role-based access control (User/Admin)
- ⚙️ Session management and logout
- 🌙 Dark/Light mode toggle
- 🧠 Password strength indicator, toast notifications, animated UI
- 📱 Responsive design with glass-style cards

## Folder Structure

```
secure-auth-system/
│
├── client/               # Frontend files (HTML/CSS/JS)
├── server/               # Backend Node/Express app
│   ├── config/db.js      # Sequelize setup
│   ├── controllers/      # Route handler logic
│   ├── middleware/       # auth & role checks
│   ├── models/           # Sequelize models
│   ├── routes/           # Express routes
│   └── utils/            # helper functions
├── .env                  # environment variables
├── package.json          # npm configuration
└── README.md
```

## Getting Started

### Prerequisites

- Node.js installed
- MySQL server running

### Setup steps

1. **Clone or copy workspace**
   ```bash
   git clone <repo> secure-auth-system
   cd secure-auth-system
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment**
   Copy `.env` and update values:
   ```text
   MYSQL_HOST=localhost
   MYSQL_DATABASE=secureauth
   MYSQL_USER=root
   MYSQL_PASSWORD=yourpassword
   JWT_SECRET=supersecretkey
   PORT=5000
   ```

   Create the database in MySQL:
   ```sql
   CREATE DATABASE secureauth;
   ```

4. **Run the server**
   ```bash
   npm run dev
   ```

   The server will sync models and start on port 5000.

5. **Open the frontend**
   Open `client/index.html` in your browser (live server recommended).

6. **Test the API**
   - Use Postman or UI forms to register and login
   - Valid endpoints:
     - `POST /api/register`
     - `POST /api/login`
     - `GET /api/profile` (requires `Authorization: Bearer <token>`)
     - `GET /api/admin` (Admin only)
     - `POST /api/logout`

## Additional Notes

- Tokens expire after 1 hour. Frontend clears token on logout.
- Role middleware ensures only admins can access `/admin`.
- Passwords are hashed with `bcryptjs` and never stored plaintext.

Feel free to extend this for production: add refresh tokens, rate limiting, helmet, CSRF protection, etc.

---
This system is suitable as a portfolio project or internship demo.
