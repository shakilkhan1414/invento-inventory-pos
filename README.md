<div align="center">

<img src=".github/assets/banner.svg" width="100%" alt="Invento: inventory and point of sale"/>

<br/>

<img src="https://img.shields.io/badge/Laravel-9-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 9"/>
<img src="https://img.shields.io/badge/PHP-8-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8"/>
<img src="https://img.shields.io/badge/Vue-3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3"/>
<img src="https://img.shields.io/badge/Vite-4-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 4"/>
<img src="https://img.shields.io/badge/Auth-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>

</div>

**Invento** is an inventory and point-of-sale (POS) system for small shops: a **Laravel 9 REST API** with a **Vue 3 single-page app** (Composition API, `<script setup>`). It covers the daily work of a shop: products and stock, suppliers and customers, selling at the counter, staff salaries and expenses, all summed up on one dashboard.

## ✨ Features

<table>
<tr><td valign="top" width="50%">

**🛒 Point of sale**
- Product grid with search and **category tabs**
- Cart: add, remove, change quantities
- Choose the customer and payment method
- VAT, total, paid and due calculated at checkout
- Checkout creates the order and its line items and **reduces stock**

**📦 Inventory**
- Products with category, supplier, buying and selling price, quantity and image
- **Stock-out badges** on the dashboard
- Categories and suppliers

</td><td valign="top" width="50%">

**👥 People & money**
- Customers, suppliers and employees, each with a photo
- **Payroll:** pay salaries by month, with **double-payment protection**
- Expense tracking
- Orders list and order detail view

**📊 Dashboard**
- Earnings, sales amount, total customers and total expenses
- Product availability at a glance

**🔐 Auth**
- JWT login and registration (`tymon/jwt-auth`)
- Image uploads resized to 200×200 on the server (Intervention Image)

</td></tr>
</table>

## 🏗️ Architecture

```mermaid
flowchart LR
  SPA[Vue 3 SPA<br/>Vue Router 4] -- "REST + JWT" --> API[Laravel 9 API]
  API --> CRUD[Resource controllers<br/>employee · supplier · customer · category · product · expense · salary]
  API --> POS[Cart & Order controllers<br/>POS checkout]
  API --> STAT[HomeController<br/>statistics]
  CRUD --> IMG[Intervention Image<br/>resize & store]
  API --> DB[(MySQL)]
```

**Data model:** `products` → `categories`, `suppliers` · `orders` → `customers`, `order_details` → `products` · `salaries` → `employees` · `expenses` · `pos` (cart)

## 🔌 API overview

| Area | Endpoints |
|---|---|
| Auth | `POST /api/auth/login` · `signup` · `logout` · `refresh` · `me` |
| Resources | `/api/employee` · `/api/supplier` · `/api/customer` · `/api/category` · `/api/product` · `/api/expense` · `/api/salary` (REST) |
| Payroll | `POST /api/salary/pay/{employee}` |
| POS | `/api/addToCart/{id}` · `/api/cart/products` · `/api/cart/increment/{id}` · `/api/cart/decrement/{id}` · `/api/cart/remove/{id}` · `POST /api/order/complete` |
| Orders & stats | `GET /api/orders` · `/api/order/view/{id}` · `/api/order/orderDetails/{id}` · `/api/statistics` |

## 🚀 Getting started

**Requirements:** PHP 8+, Composer, Node 18+, MySQL.

```bash
git clone https://github.com/shakilkhan1414/invento-inventory-pos.git
cd invento-inventory-pos

composer install
cp .env.example .env              # set DB_*
php artisan key:generate
php artisan jwt:secret

# Database: import the bundled schema + sample data (products, customers, orders…)
mysql -u root -p your_database < inventory-management-app.sql

npm install
npm run dev                       # or: npm run build
php artisan serve                 # http://localhost:8000
```

Then click **Register** to create an account and log in.

## 🗺️ Roadmap

- [ ] Protect all resource routes with the JWT middleware
- [ ] Per-user carts and POST endpoints for cart actions
- [ ] Decimal money columns and foreign-key constraints
- [ ] Configurable VAT, sales reports and invoice PDF

<div align="center">
<br/>

Built by **[MD Shakil Khan](https://github.com/shakilkhan1414)** · [Portfolio](https://shakildev.com) · [LinkedIn](https://www.linkedin.com/in/shakilkhan19/)

</div>
