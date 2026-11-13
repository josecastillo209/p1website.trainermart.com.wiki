# Checkout and Orders

Live site: https://trainermart-708419697431.us-west1.run.app

Checkout collects customer, shipping, billing, and payment details.
The server looks up product prices in MongoDB and calculates totals.
Client prices are not trusted. Only card type and the last four digits are stored.

## Flow

1. User adds items to the session cart.
2. User submits the checkout form.
3. Client-side validation checks required fields, email, ZIP, and last 4.
4. `POST /api/orders` requires a logged-in user.
5. Server loads each product from the `products` collection.
6. Server calculates subtotal, 8% tax, shipping ($5, free at $75), and total.
7. Order is saved to the `orders` collection.
8. Session cart is cleared.
9. Confirmation page shows the saved order.
10. History and detail only return that user's orders.

## API

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/orders` | Logged-in user |
| GET | `/api/orders` | Logged-in user's orders |
| GET | `/api/orders/:id` | Logged-in user, own order only |

## Main files

- `server/controllers/orderController.js`
- `server/routes/orderRoutes.js`
- `client/src/views/CheckoutView.jsx`
- `client/src/views/OrderConfirmationView.jsx`
- `client/src/views/OrderHistoryView.jsx`
- `client/src/views/OrderDetailView.jsx`

## Demo

Checkout demo: https://drive.google.com/drive/folders/1FPX44DIRw75CxNKoRnhOAqjVDokqjjy_?usp=sharing