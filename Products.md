# Products

Shop, product detail, and the home featured list load from MongoDB.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/products` | List products |
| GET | `/api/products/:id` | Get one product |

## Main files

- `server/controllers/productController.js`
- `server/routes/productRoutes.js`
- `client/src/views/ShopView.jsx`
- `client/src/views/ProductDetailView.jsx`
- `client/src/views/HomeView.jsx`

## Seed

```bash
cd server
node seedProducts.js