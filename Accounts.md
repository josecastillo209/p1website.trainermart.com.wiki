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
| POST | `/api/login` | Log in and start a session |
| GET | `/api/account` | Get the logged-in account |
| PUT | `/api/account` | Update the logged-in account |
| POST | `/api/logout` | Log out |

## Main files

- `server/app.js`
- `server/controllers/accountController.js`
- `server/routes/accountRoutes.js`
- `src/views/CreateAccountView.jsx`
- `src/views/AccountView.jsx`
- `src/components/EditAccountForm.jsx`

## Local setup

Create `server/.env` (never commit it):

```dotenv
PORT=3000
MONGODB_URI=your_atlas_connection_string
MONGODB_DB=trainermart
SESSION_SECRET=your_random_secret
```

## Account Creation Demo

[Watch the account creation demo]
(https://drive.google.com/file/d/1RcNUxOAWePkQ78d3shYFunaAGgZ8YxZo/view?usp=sharing)

The video shows the MongoDB users collection before registration, account creation through the website, and the new user document afterward.