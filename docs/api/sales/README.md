# Sales Module

Tracks products sold at the student-led organic farm stand and records sales transactions, integrating with Point of Sale (POS) systems and future e-commerce storefronts via HTTP and JSON.

## Endpoints

All routes communicate using HTTP and JSON. `GET` routes read data without changing it, `POST` routes create, update, or delete records, and `:id` is a placeholder for a specific product or sale ID (for example, `/product/2`).

### Products
- `GET /products` — List all products.
- `GET /product/:id` — Get details for one product.
- `GET /product/:id/sales` — List all sales for a specific product.
- `POST /product/new` — Create a new product.
- `POST /product/:id/update` — Update an existing product.
- `POST /product/:id/delete` — Delete a product.

### Sales
- `GET /sales` — List all sales records.
- `GET /sale/:id` — Get details for one sale.
- `POST /sale/new` — Record a new sale.
- `POST /sale/:id/update` — Update an existing sale record.
- `POST /sale/:id/delete` — Delete a sale record.

## Related Documentation

- [farmapi Overview](../README.md)
- [Harvest Module](../harvest/README.md)
- [Labor Module](../labor/README.md)
- [Util Module](../util/README.md)
