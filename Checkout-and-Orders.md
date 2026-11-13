# Checkout and Orders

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
- `src/views/CheckoutView.jsx`
- `src/views/OrderConfirmationView.jsx`
- `src/views/OrderHistoryView.jsx`
- `src/views/OrderDetailView.jsx`
- `src/utils/orderTotals.js`
- `server/seedProducts.js`

## Seed products

```bash
cd server
node seedProducts.js


## Demo

Checkout demo: https://drive.google.com/file/d/14v90d9GxzRNdtzgrHBpT0XiwGj0jpRSS/view?usp=sharing

1. Log in
2. Add a product with size and color
3. Open the cart
4. Place the order
5. Confirmation page
6. Order history and detail