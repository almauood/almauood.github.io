# AL MAUOOD OFFICIAL — Website

Premium modest fashion storefront for AL MAUOOD (الموعود), published at https://almauood.github.io/.

## Structure
- `index.html`, `shop.html`, `collections.html`, `product.html`, `about.html`, `contact.html`, `cart.html`: customer-facing pages.
- `styles.css`: responsive cyan, teal, ivory and gold design system.
- `app.js`: shared navigation, catalogue rendering, persistent cart and WhatsApp checkout.
- `products.json`: catalogue source. Currently empty because the repository history contained no verified product data, images, prices, sizes or stock records.

## Add verified products
Add objects to `products.json` using this structure (omit unknown values):
```json
[
  {"id":"sku-001","name":"Verified product name","category":"Abayas","categorySlug":"abayas","description":"Verified description","price":12000,"salePrice":10000,"image":"assets/product.jpg","alt":"Product photograph","sizes":["S","M","L"],"colors":["Black"],"featured":true}
]
```
Prices are PKR numbers. Do not add salePrice unless a real sale is active. Product images should be added to the repository and referenced with relative paths. Product details are generated from these records; cart entries retain selected size and colour.

## Orders
Checkout opens WhatsApp at +92 309 6789 111 with item, variant, quantity, price, subtotal and delivery details. No payment gateway or server-side order storage is configured. Contact form and newsletter use the customer's email application as a no-backend fallback.
