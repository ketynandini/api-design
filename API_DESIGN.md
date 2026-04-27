# Online Store API Design

## API Endpoint Documentation

---

## Step 1: Conceptual Setup

### 1.1 Resource Identification

Primary resources for the Online Store API:

1. **Products** - Items available for purchase
2. **Orders** - Customer purchase transactions
3. **Users** - Registered customers
4. **Reviews** - Product ratings and feedback

### 1.2 Base URI & Versioning

Base URL: https://api.onlinestore.com/v1

GET/v1/products

- `/v1` ensures backward compatibility when future versions are released.

---

## Step 2: Read Operations (GET)

### 2.1 Retrieve Collection

Fetch all products:

Response: `200 OK`

```json
[
  { "id": 101, "name": "Laptop", "price": 999.99, "category": "electronics" },
  { "id": 102, "name": "Phone", "price": 499.99, "category": "electronics" }
]
```

---

### 2.2 Retrieve Single Resource (Path Parameter)

Fetch a specific product by ID:

GET/v1/products/101

Example:

Response: `200 OK`

```json
{ "id": 101, "name": "Laptop", "price": 999.99, "category": "electronics" }
```

Error Response: `404 Not Found`

```json
{ "success": false, "message": "Product not found" }
```

---

### 2.3 Filtering, Sorting & Pagination (Query Parameters)

Filter products without creating new endpoints:

GET /v1/products?category=electronics&sort=price_asc&limit=10

| Query Param | Description          | Example       |
| ----------- | -------------------- | ------------- |
| `category`  | Filter by category   | `electronics` |
| `sort`      | Sort order           | `price_asc`   |
| `limit`     | Max results per page | `10`          |

Response: `200 OK`

---

## Step 3: Write Operations (POST, DELETE)

### 3.1 Create Resource (POST)

Submit a new order:

POST /v1/orders

Request Body (JSON Payload):

```json
{
  "userId": 1,
  "items": [
    { "productId": 101, "quantity": 2 },
    { "productId": 102, "quantity": 1 }
  ],
  "paymentMethod": "credit_card"
}
```

Response: `201 Created`

```json
{ "success": true, "orderId": 55, "message": "Order created successfully" }
```

Validation Error: `400 Bad Request`

```json
{ "success": false, "message": "userId is required" }
```

---

### 3.2 Remove Resource (DELETE)

Delete a specific order by ID:

DELETE /v1/orders/:id

Example:

DELETE /v1/orders/55

Response: `200 OK`

```json
{ "success": true, "message": "Order deleted successfully" }
```

Error Response: `404 Not Found`

```json
{ "success": false, "message": "Order not found" }
```

---

## Step 4: Hierarchy & Nested Resources

### 4.1 Parent-Child Relationship

Fetch all orders belonging to a specific user:

GET /v1/users/:userId/orders

Example:

GET /v1/users/1/orders

Response: `200 OK`

```json
[
  { "orderId": 55, "total": 2499.97, "status": "shipped" },
  { "orderId": 56, "total": 499.99, "status": "processing" }
]
```

---

### 4.2 Reviews for a Product

Fetch all reviews linked to a specific product:

GET /v1/products/:productId/reviews

Example:

GET /v1/products/101/reviews

Response: `200 OK`

```json
[
  { "reviewId": 1, "userId": 1, "rating": 5, "comment": "Great laptop!" },
  { "reviewId": 2, "userId": 2, "rating": 4, "comment": "Good value" }
]
```

---

## Step 5: HTTP Status Codes

| Scenario                      | HTTP Status Code            |
| ----------------------------- | --------------------------- |
| Successful Request            | `200 OK`                    |
| Resource Created              | `201 Created`               |
| Bad Syntax / Validation Error | `400 Bad Request`           |
| Resource Not Found            | `404 Not Found`             |
| Server-Side Failure           | `500 Internal Server Error` |

---

## Validation Checklist

- [x] Resources named as **Plural Nouns** (products, orders, users, reviews)
- [x] Version prefix `/v1/` on all endpoints
- [x] `GET /v1/products/:id` — fetch single resource by ID
- [x] `GET /v1/products?category=...&sort=...&limit=...` — query parameters for filtering
- [x] `POST /v1/orders` — create resource with JSON payload
- [x] `DELETE /v1/orders/:id` — remove specific resource
- [x] `GET /v1/users/:userId/orders` — nested resource (user's orders)
- [x] `GET /v1/products/:productId/reviews` — nested resource (product reviews)
- [x] HTTP Status Codes correctly mapped
