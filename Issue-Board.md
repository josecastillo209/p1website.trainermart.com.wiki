# Issues and Fixes

Problems we hit while building and deploying TrainerMart, what caused them, and how we fixed them.

## Navbar case mismatch broke the Cloud Run build

**Problem**  
The Cloud Build failed with `Could not resolve './components/Navbar'`.

**Cause**  
Windows is not case-sensitive, so `Navbar.jsx` and `NavBar.jsx` looked the same locally. Git was tracking `NavBar.jsx`. Linux is case-sensitive, so the Docker build could not find the import.

**Fix**  
Renamed the file in Git with `git mv` so it is stored as `Navbar.jsx`, then pushed. The build could resolve the import.

## Cloud Run container failed to start on port 8080

**Problem**  
The revision failed its startup check. Cloud Run said the container did not listen on `PORT=8080`.

**Cause**  
Atlas Network Access only allowed our home IPs. Cloud Run uses Google’s IPs, so the server failed while connecting to MongoDB and exited before it could listen.

**Fix**  
Allowed `0.0.0.0/0` in Atlas Network Access and redeployed. The service stayed up and the live URL worked.

## Place order returned “Your cart is empty”

**Problem**  
Checkout validation passed, but `POST /api/orders` returned “Your cart is empty.”

**Cause**  
The cart lived only in React `useState`. The order route reads `req.session.cart`, which was never updated.

**Fix**  
Added session cart routes (`GET/POST/PUT/DELETE /api/cart`) and synced add, update, and remove from `App.jsx`. The navbar count and cart page use that same session cart.

## Place order returned “Product not found”

**Problem**  
After the session cart worked, place order failed with “Product not found for cart item.”

**Cause**  
Products were only in `src/data/products.json`. The server looks up prices in the MongoDB `products` collection and does not trust client prices.

**Fix**  
Added `server/seedProducts.js` and loaded 29 products into MongoDB. The order route could then look up each item and calculate totals.

## Create account said “Unable to reach the server”

**Problem**  
The registration form showed “Unable to reach the server.” The Vite terminal showed `http proxy error: /api/accounts` and `ECONNRESET`.

**Cause**  
The frontend could not complete the proxied request to Express. The backend was not stably reachable through the Vite `/api` proxy.

**Fix**  
Confirmed the server was running on port 3000, restarted Vite so the proxy reloaded, and retried. Account creation then succeeded.

## Git push to project-2-dev was rejected

**Problem**  
`git push` was rejected because the remote contained work we did not have locally.

**Cause**  
Another commit had been pushed to `project-2-dev` (README updates) after our last pull.

**Fix**  
Ran `git pull origin project-2-dev` to merge the remote commits, then pushed. We did not force-push.

## Checkout showed a success message but did not leave the page

**Problem**  
Place order stayed on the checkout page and showed “Checkout form is valid. Order API will be connected next.”

**Cause**  
The old temporary success path was still in `handleSubmit`, so the form never navigated to confirmation.

**Fix**  
Removed that temporary block and navigated to `/order-confirmation` with the order data after a valid submit. Later this was replaced with the real `POST /api/orders` call.

## Order history showed sample orders

**Problem**  
Order history and detail used hard-coded sample data instead of the user’s real orders.

**Cause**  
The views imported `sampleOrders` while the API was still being built.

**Fix**  
Switched both views to `GET /api/orders` and `GET /api/orders/:id` with `credentials: 'include'`. History now shows only the logged-in user’s orders.

## Shop page listed every product on one long page

**Problem**  
All 29 products rendered in a single list with no grouping.

**Cause**  
`ShopView` passed the full `products.json` array straight to `ProductList`.

**Fix**  
Added category filter buttons. Choosing a category shows only those products; **All** shows the full catalog.

## Project 1 images and routes failed on Cloud Storage

**Problem**  
On the static Cloud Storage host, images returned 404 and client-side routes did not match.

**Cause**  
Image paths did not match the uploaded files, and `BrowserRouter` needs server rewrites that Cloud Storage does not provide.

**Fix**  
Used relative image paths and switched to `HashRouter` so routes work as `/index.html#/...`.