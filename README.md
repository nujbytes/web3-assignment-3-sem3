# Inventory & Data Management System (Lab 3)

A RESTful API built with **Node.js, Express and MongoDB (Mongoose)** to manage product inventory. It supports full CRUD, filtering / sorting / pagination, stock adjustment (restock & sale), input validation, centralized error handling and aggregation-based reports.

## Tech Stack

- Node.js + Express 4
- MongoDB + Mongoose 8
- dotenv, nodemon (dev)

## Project Structure

```
src/
├── config/db.js                  # MongoDB connection
├── controllers/productController.js
├── middleware/
│   ├── errorHandler.js           # Centralized error handling
│   └── validateInput.js          # Request body validation (POST)
├── models/Product.js             # Product schema + isLowStock virtual
├── routes/productRoutes.js
└── server.js
```

## Setup & Run

```bash
# 1. Clone and install
git clone <your-repo-url>
cd <repo-folder>
npm install

# 2. Create the environment file
cp .env.example .env
#   PORT=5000
#   MONGO_URI=mongodb://localhost:27017/inventory_db

# 3. Start MongoDB (local) or use a MongoDB Atlas URI in .env

# 4. Run the server
npm run dev     # with nodemon
# or
npm start
```

Server runs at `http://localhost:5000`.

## Product Schema

| Field | Type | Rules |
|---|---|---|
| name | String | required, 2–100 chars |
| sku | String | required, unique, uppercase letters/numbers/hyphens |
| category | String | required, one of: Electronics, Clothing, Food, Furniture, Sports, Books, Toys, Other |
| description | String | optional, max 500 chars |
| price | Number | required, ≥ 0 |
| stock | Number | default 0, ≥ 0 |
| lowStockThreshold | Number | default 10 |
| supplier | String | optional |
| isActive | Boolean | default true |
| isLowStock | Virtual | `stock <= lowStockThreshold` |

## API Endpoints

| # | Method | Endpoint | Description |
|---|---|---|---|
| 1 | GET | `/` | Health check |
| 2 | POST | `/api/products` | Create product |
| 3 | GET | `/api/products` | List products (filter, sort, paginate) |
| 4 | GET | `/api/products/:id` | Get product by ID |
| 5 | PUT | `/api/products/:id` | Update product details (stock excluded) |
| 6 | PATCH | `/api/products/:id/stock` | Restock / sale |
| 7 | DELETE | `/api/products/:id` | Delete product |
| 8 | GET | `/api/products/reports/low-stock` | Low-stock report |
| 9 | GET | `/api/products/reports/category-summary` | Category-wise summary |

**Query params for `GET /api/products`:** `category`, `minPrice`, `maxPrice`, `inStock=true`, `search`, `sortBy`, `order=asc|desc`, `page`, `limit`.

---





### 1. Health Check — `GET /`
![Health Check](screenshots/01-health-check.png)

### 2. Create Product — `POST /api/products`
Body:
```json
{
  "name": "Wireless Mouse",
  "sku": "MOUSE-001",
  "category": "Electronics",
  "description": "2.4GHz wireless mouse",
  "price": 799,
  "stock": 50,
  "lowStockThreshold": 10,
  "supplier": "Logitech India"
}
```
![Create Product](screenshots/02-create-product.png)

### 3. Create Product — Validation Error (missing fields) → `400`
![Create Validation Error](screenshots/03-create-validation-error.png)

### 4. Create Product — Duplicate SKU → `409`
![Duplicate SKU](screenshots/04-create-duplicate-sku.png)

### 5. Get All Products — `GET /api/products`
![Get All Products](screenshots/05-get-all-products.png)

### 6. Filter / Sort / Paginate — `GET /api/products?category=Electronics&minPrice=100&maxPrice=5000&sortBy=price&order=asc&page=1&limit=5`
![Filter Sort Paginate](screenshots/06-filter-sort-pagination.png)

### 7. Search — `GET /api/products?search=mouse`
![Search](screenshots/07-search-products.png)

### 8. Get Product by ID — `GET /api/products/:id`
![Get By ID](screenshots/08-get-product-by-id.png)

### 9. Get Product — Not Found → `404`
![Not Found](screenshots/09-get-product-not-found.png)

### 10. Get Product — Invalid ID → `400`
![Invalid ID](screenshots/10-get-product-invalid-id.png)

### 11. Update Product — `PUT /api/products/:id`
Body: `{ "price": 849, "supplier": "Logitech" }`

![Update Product](screenshots/11-update-product.png)

### 12. Restock — `PATCH /api/products/:id/stock`
Body: `{ "type": "restock", "quantity": 25 }`

![Restock](screenshots/12-stock-restock.png)

### 13. Sale — `PATCH /api/products/:id/stock`
Body: `{ "type": "sale", "quantity": 10 }`

![Sale](screenshots/13-stock-sale.png)

### 14. Sale — Insufficient Stock → `400`
Body: `{ "type": "sale", "quantity": 9999 }`

![Insufficient Stock](screenshots/14-stock-insufficient.png)

### 15. Low-Stock Report — `GET /api/products/reports/low-stock`
![Low Stock Report](screenshots/15-report-low-stock.png)

### 16. Category Summary — `GET /api/products/reports/category-summary`
![Category Summary](screenshots/16-report-category-summary.png)

### 17. Delete Product — `DELETE /api/products/:id`
![Delete Product](screenshots/17-delete-product.png)

### 18. Unknown Route → `404`
![Unknown Route](screenshots/18-route-not-found.png)

---

## Error Response Format

```json
{
  "success": false,
  "message": "Description of the error"
}
```

| Status | Meaning |
|---|---|
| 400 | Validation error / invalid ID / bad stock request |
| 404 | Product or route not found |
| 409 | Duplicate SKU |
| 500 | Internal server error |

## Author

**Your anujojha** — Roll No. 2501010324
