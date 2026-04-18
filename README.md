# 🍕 Retail Ordering Platform — Backend

> A full-stack retail ordering system for Pizza, Cold Drinks & Breads — built with Spring Boot, React + Vite, and MySQL.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Database Setup](#database-setup)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Configuration](#-configuration)
- [API Documentation](#-api-documentation)
  - [Category APIs](#category-apis)
  - [Product APIs](#product-apis)
  - [Cart APIs](#cart-apis)
  - [Order APIs](#order-apis)
  - [Inventory APIs](#inventory-apis)
  - [Auth APIs](#auth-apis-disabled-for-now)
- [Database Schema](#-database-schema)
- [Core Business Flow](#-core-business-flow)
- [Security](#-security)
- [MVP Scope](#-mvp-scope)
- [Build Plan](#-build-plan)
- [Contributing](#-contributing)

---

## 📖 Project Overview

The **Retail Ordering Platform** enables customers to browse a product menu, manage their cart, and place orders for Pizza, Cold Drinks, and Breads. Admins can manage products, inventory, and order statuses through dedicated endpoints.

### Key Highlights

- **Role-based system** — `CUSTOMER` and `ADMIN` roles (JWT auth ready, currently disabled for demo)
- **Auto inventory deduction** — stock is automatically reduced when an order is confirmed
- **Order status tracking** — 5-stage lifecycle from `PENDING` to `DELIVERED`
- **Swagger UI** — all APIs documented and testable at `/swagger-ui.html`
- **Clean architecture** — Entity → Repository → Service → Controller → DTO pattern

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Backend Framework | Spring Boot 3.3.x |
| Language | Java 17 |
| Database | MySQL 8.x |
| ORM | Spring Data JPA / Hibernate |
| Build Tool | Maven |
| Validation | Spring Validation (`@Valid`) |
| Boilerplate | Lombok |
| API Docs | Springdoc OpenAPI / Swagger UI 2.5.0 |
| Frontend | React 18 + Vite |
| Auth (ready) | JWT + Spring Security (currently commented out) |

---

## 📁 Project Structure

```
retail-ordering-backend/
├── src/
│   ├── main/
│   │   ├── java/com/retail/ordering/
│   │   │   ├── OrderingApplication.java
│   │   │   ├── config/
│   │   │   │   └── (SwaggerConfig, SecurityConfig — coming soon)
│   │   │   ├── controller/
│   │   │   │   ├── CategoryController.java
│   │   │   │   ├── ProductController.java
│   │   │   │   ├── CartController.java       ← Step 4
│   │   │   │   ├── OrderController.java      ← Step 4
│   │   │   │   └── AdminController.java      ← Step 4
│   │   │   ├── service/
│   │   │   │   ├── CategoryService.java
│   │   │   │   ├── ProductService.java
│   │   │   │   ├── CartService.java          ← Step 4
│   │   │   │   ├── OrderService.java         ← Step 4
│   │   │   │   └── InventoryService.java     ← Step 4
│   │   │   ├── repository/
│   │   │   │   ├── UserRepository.java
│   │   │   │   ├── CategoryRepository.java
│   │   │   │   ├── ProductRepository.java
│   │   │   │   ├── InventoryRepository.java
│   │   │   │   ├── CartRepository.java
│   │   │   │   ├── CartItemRepository.java
│   │   │   │   └── OrderRepository.java
│   │   │   ├── entity/
│   │   │   │   ├── User.java
│   │   │   │   ├── Category.java
│   │   │   │   ├── Product.java
│   │   │   │   ├── Inventory.java
│   │   │   │   ├── Cart.java
│   │   │   │   ├── CartItem.java
│   │   │   │   ├── Order.java
│   │   │   │   └── OrderItem.java
│   │   │   ├── dto/
│   │   │   │   ├── request/
│   │   │   │   │   ├── CategoryRequestDto.java
│   │   │   │   │   ├── ProductRequestDto.java
│   │   │   │   │   ├── CartItemRequestDto.java   ← Step 4
│   │   │   │   │   └── OrderRequestDto.java      ← Step 4
│   │   │   │   └── response/
│   │   │   │       ├── ApiResponseDto.java
│   │   │   │       ├── CategoryResponseDto.java
│   │   │   │       ├── ProductResponseDto.java
│   │   │   │       ├── CartResponseDto.java      ← Step 4
│   │   │   │       └── OrderResponseDto.java     ← Step 4
│   │   │   └── exception/
│   │   │       ├── ResourceNotFoundException.java
│   │   │       ├── BadRequestException.java
│   │   │       └── GlobalExceptionHandler.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

```
✅ Java 17+              → java -version
✅ Maven 3.6+            → mvn -version
✅ MySQL 8.x             → mysql --version
✅ IntelliJ IDEA         → (or any IDE)
✅ Node.js 18+           → node -v  (for frontend)
✅ Git                   → git --version
```

---

### Database Setup

Open MySQL and run:

```sql
CREATE DATABASE retail_ordering;
```

> The app uses `spring.jpa.hibernate.ddl-auto=update` — all tables are **auto-created** on first run. No manual SQL scripts needed.

---

### Backend Setup

```bash
# 1. Clone the repository
git clone https://github.com/your-username/retail-ordering-backend.git

# 2. Navigate into the project
cd retail-ordering-backend

# 3. Open application.properties and set your MySQL password
# src/main/resources/application.properties
spring.datasource.password=YOUR_MYSQL_PASSWORD

# 4. Build the project
mvn clean install

# 5. Run the application
mvn spring-boot:run
```

The backend starts at: **`http://localhost:8080`**

Swagger UI: **`http://localhost:8080/swagger-ui.html`**

---

### Frontend Setup

```bash
# 1. Navigate to frontend folder
cd retail-ordering-frontend

# 2. Install dependencies
npm install

# 3. Start dev server
npm run dev
```

Frontend starts at: **`http://localhost:5173`**

---

## ⚙️ Configuration

Full `application.properties` reference:

```properties
# ─── SERVER ───
server.port=8080

# ─── DATABASE ───
spring.datasource.url=jdbc:mysql://localhost:3306/retail_ordering?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# ─── JPA / HIBERNATE ───
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

# ─── SWAGGER ───
springdoc.api-docs.path=/api-docs
springdoc.swagger-ui.path=/swagger-ui.html
springdoc.swagger-ui.enabled=true

# ─── APP ───
spring.application.name=retail-ordering
```

---

## 📡 API Documentation

> All APIs return a standard response wrapper:
> ```json
> {
>   "success": true,
>   "message": "...",
>   "data": { }
> }
> ```

Base URL: `http://localhost:8080`

Full interactive docs: `http://localhost:8080/swagger-ui.html`

---

### Category APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/categories` | Get all categories |
| `GET` | `/api/categories/{id}` | Get category by ID |
| `POST` | `/api/categories` | Create new category |
| `PUT` | `/api/categories/{id}` | Update category |
| `DELETE` | `/api/categories/{id}` | Delete category |

**POST `/api/categories` — Request Body**
```json
{
  "name": "Pizza",
  "brand": "Dominos",
  "packagingType": "Box"
}
```

---

### Product APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/products` | Get all active products |
| `GET` | `/api/products/{id}` | Get product by ID |
| `GET` | `/api/products/category/{categoryId}` | Get products by category |
| `POST` | `/api/products` | Create new product |
| `PUT` | `/api/products/{id}` | Update product |
| `DELETE` | `/api/products/{id}` | Soft-delete product |

**POST `/api/products` — Request Body**
```json
{
  "name": "Margherita Pizza",
  "description": "Classic cheese and tomato pizza",
  "price": 299.00,
  "categoryId": 1,
  "imageUrl": "https://example.com/margherita.jpg",
  "stockQuantity": 50
}
```

---

### Cart APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/cart/{userId}` | View cart |
| `POST` | `/api/cart/add` | Add item to cart |
| `PUT` | `/api/cart/update/{cartItemId}` | Update item quantity |
| `DELETE` | `/api/cart/remove/{cartItemId}` | Remove item from cart |
| `DELETE` | `/api/cart/clear/{userId}` | Clear entire cart |

---

### Order APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/orders/place/{userId}` | Place order from cart |
| `GET` | `/api/orders/user/{userId}` | Get order history |
| `GET` | `/api/orders/{orderId}` | Get order details |
| `GET` | `/api/admin/orders` | Get all orders (Admin) |
| `PUT` | `/api/admin/orders/{orderId}/status` | Update order status (Admin) |

**Order Status Values:**
```
PENDING → CONFIRMED → PREPARING → OUT_FOR_DELIVERY → DELIVERED
```

---

### Inventory APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/admin/inventory` | View all stock levels |
| `PUT` | `/api/admin/inventory/{productId}` | Update stock manually |

---

### Auth APIs *(Disabled for now)*

> Auth is implemented but **commented out** in `pom.xml` for demo purposes.
> Uncomment the Security + JWT dependencies and related classes to enable.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/register` | Register new customer |
| `POST` | `/api/auth/login` | Login and receive JWT token |

**To enable auth:**
1. Uncomment Security + JWT dependencies in `pom.xml`
2. Uncomment `SecurityConfig.java`, `JwtFilter.java`, `JwtUtil.java`
3. Reload Maven
4. Restart the application

---

## 🗄 Database Schema

The following tables are auto-created by Hibernate on first run:

```
users          → id, name, email, password, role, phone, address, created_at
categories     → id, name, brand, packaging_type
products       → id, name, description, price, category_id, image_url, stock_quantity, active
inventory      → id, product_id, available_stock, last_updated
cart           → id, user_id, created_at
cart_items     → id, cart_id, product_id, quantity, subtotal
orders         → id, user_id, status, total_amount, order_date, delivery_address
order_items    → id, order_id, product_id, quantity, price_at_time, subtotal
```

### Entity Relationships

```
User        ──< Orders         (one user → many orders)
User        ──  Cart           (one user → one cart)
Cart        ──< CartItems      (one cart → many cart items)
CartItem    >── Product        (many cart items → one product)
Order       ──< OrderItems     (one order → many order items)
OrderItem   >── Product        (many order items → one product)
Product     >── Category       (many products → one category)
Product     ──  Inventory      (one product → one inventory record)
```

---

## 🔄 Core Business Flow

### Order Placement Flow

```
1.  POST /api/orders/place/{userId}
2.  Read all CartItems for the user
3.  For each CartItem → check Inventory.availableStock >= quantity
4.  If any item out of stock → return HTTP 400 with item name
5.  Create Order with status = CONFIRMED
6.  Create OrderItem per CartItem (snapshot priceAtTime)
7.  Deduct inventory → availableStock = availableStock - quantity
8.  Clear user's cart
9.  Return order confirmation with orderId, status, total, items
```

### Confirmation Response

```json
{
  "success": true,
  "message": "Order placed successfully!",
  "data": {
    "orderId": 1,
    "status": "CONFIRMED",
    "totalAmount": 598.00,
    "orderDate": "2026-04-18T10:30:00",
    "items": [
      {
        "productName": "Margherita Pizza",
        "quantity": 2,
        "priceAtTime": 299.00,
        "subtotal": 598.00
      }
    ]
  }
}
```

---

## 🔐 Security

> Currently **disabled** for demo. Ready to be enabled.

When enabled:

| Feature | Implementation |
|---|---|
| Authentication | JWT Bearer tokens |
| Password storage | BCrypt hashing |
| Role enforcement | Spring Security RBAC |
| Rate limiting | Custom filter — 50 req/min per IP |
| Public endpoints | `/api/products`, `/api/categories`, `/api/auth/**` |
| Customer endpoints | `/api/cart/**`, `/api/orders/place`, `/api/orders/user/**` |
| Admin endpoints | `/api/admin/**` |

---

## ✅ MVP Scope

| Feature | Status |
|---|---|
| Browse products by category | ✅ Done |
| Product CRUD (admin) | ✅ Done |
| Cart operations | 🔄 Step 4 |
| Order placement + inventory deduction | 🔄 Step 4 |
| Order status tracking | 🔄 Step 4 |
| Admin: manage orders & inventory | 🔄 Step 4 |
| Swagger documentation | ✅ Done |
| JWT Auth + RBAC | ⏳ Pending (disabled for now) |
| Email confirmation | ❌ Stretch |
| Coupons / loyalty points | ❌ Stretch |
| Cloud deployment | ❌ Phase 2 |

---

## 📋 Build Plan

```
✅ Step 1  → Spring Boot project init + application.properties
✅ Step 2  → Entity classes + Repository interfaces
✅ Step 3  → DTOs + CategoryService + ProductService + Controllers
🔄 Step 4  → User, Cart, Order, Inventory Service + Controllers
⏳ Step 5  → Swagger finalization + Postman collection
⏳ Step 6  → React + Vite frontend setup
⏳ Step 7  → Auth pages + JWT context
⏳ Step 8  → Menu, Cart, Order frontend pages
⏳ Step 9  → Admin dashboard
⏳ Step 10 → Connect frontend to backend APIs
```

---

## 🤝 Contributing

This is a hackathon / academic project. To contribute:

```bash
# Fork the repo
git fork https://github.com/your-username/retail-ordering-backend

# Create a feature branch
git checkout -b feature/your-feature-name

# Commit your changes
git commit -m "feat: add your feature"

# Push and open a PR
git push origin feature/your-feature-name
```

---

## 👨‍💻 Author

**Gopal**
Final Year B.Tech — Computer Science
Pranveer Singh Institute of Technology, Kanpur

---

## 📄 License

This project is for educational and internal hackathon use only.
Classification: **Internal**

---

> 💡 *Tip: Once the project is fully built, run `mvn clean package` to generate a deployable JAR — `target/ordering-0.0.1-SNAPSHOT.jar`*
