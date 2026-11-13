# Shopping Cart

The cart is stored in the Express session and synced with React.
The navbar count uses that same cart.

## Features

- Add item with product id, size, color, and quantity
- Increase or decrease quantity
- Remove an item
- Cart remains after refresh
- Cart clears after a successful order

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/cart` | Get the session cart |
| POST | `/api/cart` | Add an item |
| PUT | `/api/cart/:itemId` | Update quantity |
| DELETE | `/api/cart/:itemId` | Remove an item |

## Main files

- `server/controllers/cartController.js`
- `server/routes/cartRoutes.js`
- `client/src/App.jsx`

## Demo

Shopping cart demo: https://drive.google.com/drive/folders/1FPX44DIRw75CxNKoRnhOAqjVDokqjjy_?usp=sharing
