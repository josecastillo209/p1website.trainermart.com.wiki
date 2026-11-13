# Validation

## Client

Checkout and account forms validate required fields before submit.
Invalid fields use Bootstrap `is-invalid` and `invalid-feedback`.

Checkout checks:

- First and last name
- Email format
- Shipping street, city, state, and ZIP
- Billing address unless "same as shipping" is checked
- Card type
- Exactly four digits for the card
- Non-empty cart

## Server

Account, cart, and order routes validate again on the server.
Order prices are looked up from the `products` collection.
Users can only read their own orders.

## HTML

Nu HTML Checker results from Project 1: no errors or warnings.
(Attach the checker screenshot if required.)