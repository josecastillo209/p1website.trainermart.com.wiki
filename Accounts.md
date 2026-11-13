# Accounts and Authentication

## Features

- Registration with unique username and email
- Server-side validation
- Duplicate username/email rejection
- Passwords hashed with bcrypt
- Login and logout
- Express session stores the user MongoDB `_id`
- Session survives refresh
- View and edit profile
- Password change requires the current password

## API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/accounts` | Create an account |
| POST | `/api/login` | Log in |
| GET | `/api/account` | Get the logged-in account |
| PUT | `/api/account` | Update the logged-in account |
| POST | `/api/logout` | Log out |

## Main files

- `server/app.js`
- `server/controllers/accountController.js`
- `server/routes/accountRoutes.js`
- `client/src/views/CreateAccountView.jsx`
- `client/src/views/AccountView.jsx`
- `client/src/components/EditAccountForm.jsx`

## Local setup

Create `server/.env` (never commit it):

```dotenv
PORT=3000
MONGODB_URI=your_atlas_connection_string
MONGODB_DB=trainermart
SESSION_SECRET=your_random_secret

Frontend: cd client then npm run dev

Backend: cd server then npm run dev


