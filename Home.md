# TrainerMart

TrainerMart is a React and Express storefront for outdoor trainer gear.
Project 1 was a client-side React SPA. Project 2 adds accounts, a session cart, server-side orders, and MongoDB.

## Live site

https://trainermart-708419697431.us-west1.run.app

## Architecture

- Frontend: React, Vite, React Router (HashRouter), Bootstrap 5
- Backend: Express in `server/`
- Database: MongoDB Atlas
- Sessions: express-session stored in MongoDB
- Deploy: Google Cloud Run (Dockerfile builds the Vite app; Express serves it)

## Main views

| Route | View |
|---|---|
| `/` | HomeView |
| `/shop` | ShopView |
| `/product/:id` | ProductDetailView |
| `/cart` | CartView |
| `/checkout` | CheckoutView |
| `/order-confirmation` | OrderConfirmationView |
| `/orders` | OrderHistoryView |
| `/orders/:id` | OrderDetailView |
| `/account` | AccountView |
| `/create-account` | CreateAccountView |

## Collections

- `users` — accounts, password hashes excluded from responses
- `products` — catalog used for server price lookup
- `orders` — placed orders, scoped to the logged-in user
- `sessions` — login and cart data

## Group work

- Erick: accounts, bcrypt, sessions, profile editing
- Matt: products and shopping cart
- Jose: checkout, orders, Cloud Run deploy