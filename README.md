# Employee CRUD App

Simple Express.js API for managing employees with authentication and validation.

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create a `.env` file:

```env
PORT=4000
JWT_SECRET=change-this-secret
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH=<hashed password>
ADMIN_ROLE=admin  # optional: admin or viewer
```

To generate a password hash (recommended), run:

```bash
node scripts/hash-password.js supersecret
```

Then copy the output into `ADMIN_PASSWORD_HASH`.

3. Start the server:

```bash
npm run dev
```
3. Open the frontend in the browser:

- http://localhost:4000/
## API Endpoints

- `POST /auth/login` - returns a JWT for admin access
- `POST /auth/users` - create user (admin only)
- `GET /employees` - list employees (protected; supports pagination + search)
- `GET /employees/:id` - read single employee (protected)
- `POST /employees` - create employee (admin only)
- `PUT /employees/:id` - update employee (admin only)
- `DELETE /employees/:id` - delete employee (admin only)

## API Documentation

Once the server is running, open:

- http://localhost:4000/docs

## Notes

- Uses SQLite for storage (`data.sqlite3` created in repo root)
- Passwords are hashed using bcrypt
- Requests must include `Authorization: Bearer <token>` header for protected endpoints

## Frontend (optional)

A simple admin UI is available under `client/`.

1. Start the API server:

```bash
npm run dev
```

2. Open `client/index.html` in your browser.

> Note: The frontend expects the API to be running at `http://localhost:4000`.
