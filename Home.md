# TrainerMart

TrainerMart is a React and Express storefront for outdoor trainer gear.
Project 1 was a client-side React SPA. Project 2 adds accounts, a session cart, server-side orders, and MongoDB.

## Live site

https://trainermart-708419697431.us-west1.run.app

## Folders

- `client/` — React app
- `server/` — Express API

## Architecture

- Frontend: React, Vite, React Router (HashRouter), Bootstrap 5
- Backend: Express
- Database: MongoDB Atlas
- Sessions: express-session stored in MongoDB
- Deploy: Google Cloud Run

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

- `users` — accounts
- `products` — catalog used for server price lookup
- `orders` — placed orders, scoped to the logged-in user
- `sessions` — login and cart data

## Group work

- Erick: accounts, bcrypt, sessions, profile editing
- Matt: products and shopping cart
- Jose: checkout, orders, Cloud Run deploy

## Demos

- Checkout (Jose): https://drive.google.com/file/d/14v90d9GxzRNdtzgrHBpT0XiwGj0jpRSS/view?usp=sharing
- Shopping cart (Matt): https://drive.google.com/drive/folders/1FPX44DIRw75CxNKoRnhOAqjVDokqjjy_?usp=sharing