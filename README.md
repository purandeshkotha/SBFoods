<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=32&duration=3000&pause=1000&color=FF6B35&center=true&vCenter=true&width=600&lines=SBFoods;Order+On+The+Go;Your+On-Demand+Food+Ordering+Solution" alt="Typing SVG" />

<p align="center">
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square"/>
  <img src="https://img.shields.io/badge/Stack-MERN-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/Author-KOTHA%20PURANDESH-purple?style=flat-square"/>
</p>

> **An on-demand food ordering platform** built with the MERN stack — connecting customers, restaurants, and admins in one seamless application.

</div>

---

## ✨ Features at a Glance

| Feature | Description |
|---|---|
| 👤 **User Roles** | Three roles — Customer, Restaurant Owner, Admin |
| 🍽️ **Restaurant Management** | Owners can add, update, and manage their menu items |
| 🛒 **Cart & Ordering** | Add to cart, update quantity, place orders with delivery details |
| 📦 **Order Tracking** | Real-time order status updates (placed → confirmed → delivered) |
| 🔐 **Authentication** | Secure register/login with bcrypt password hashing |
| ✅ **Admin Approval** | Admin approves/rejects restaurant registrations |
| 📢 **Promoted Restaurants** | Admin can promote featured restaurants |
| 💳 **Payment Methods** | Multiple payment method support at checkout |

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technologies |
|---|---|
| **Frontend** | React, Vite |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB, Mongoose |
| **Security** | bcrypt password hashing, CORS |
| **Environment** | dotenv |

</div>

---

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- MongoDB (local or Atlas)

### 1. Clone the repo
```bash
git clone https://github.com/PurandeshKotha/SBFoods.git
cd SBFoods
```

### 2. Backend Setup
```bash
cd "project files/server"
npm install
```

Create a `.env` file in the `server/` folder:
```env
MONGO_URI=mongodb://localhost:27017/sbfoods
PORT=6001
```

```bash
npm start
# Runs on http://localhost:6001
```

### 3. Frontend Setup
```bash
cd "project files/client"
npm install
npm run dev
# Runs on http://localhost:5173
```

---

## 🧠 How It Works

```
User Registers / Logs In
        │
        ├──► Customer
        │       │
        │       ├── Browse Restaurants & Menu
        │       ├── Add Items to Cart
        │       ├── Place Order with Delivery Details
        │       └── Track Order Status
        │
        ├──► Restaurant Owner
        │       │
        │       ├── Register (Pending Admin Approval)
        │       ├── Add / Update Menu Items
        │       └── Manage Incoming Orders
        │
        └──► Admin
                │
                ├── Approve / Reject Restaurant Registrations
                ├── Manage Categories
                └── Promote Featured Restaurants
```

---

## 📁 Project Structure

```
SBFoods/
├── project files/
│   ├── client/                  # React Frontend
│   │   ├── public/
│   │   └── src/
│   └── server/
│       ├── index.js             # Express server + all API routes
│       ├── Schema.js            # Mongoose schemas
│       └── package.json
├── document/
│   ├── Ideation Phase/          # Brainstorming & problem statement docs
│   ├── Requirement Analysis/    # Data flow diagrams & user stories
│   ├── Project Design/          # Solution design & proposed solution
│   ├── Project Planning/        # Planning logic & templates
│   ├── Performance Testing/     # User acceptance testing
│   └── Project Report.pdf       # Full project report
├── video demo/
│   └── order-on-go food video demo.mp4
└── README.md
```

---

## 📡 API Endpoints

<details>
<summary><b>Click to expand all endpoints</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | User / Restaurant registration |
| POST | `/login` | User authentication |
| GET | `/fetch-users` | Get all users |
| GET | `/fetch-user-details/:id` | Get user by ID |
| POST | `/approve-user` | Admin approves restaurant |
| POST | `/reject-user` | Admin rejects restaurant |
| GET | `/fetch-restaurants` | Get all restaurants |
| GET | `/fetch-restaurant-details/:id` | Get restaurant by owner ID |
| GET | `/fetch-restaurant/:id` | Get restaurant by restaurant ID |
| GET | `/fetch-items` | Get all food items |
| GET | `/fetch-item-details/:id` | Get food item by ID |
| POST | `/add-new-product` | Add new menu item |
| PUT | `/update-product/:id` | Update menu item |
| GET | `/fetch-categories` | Get all food categories |
| GET | `/fetch-promoted-list` | Get promoted restaurants |
| POST | `/update-promote-list` | Update promoted restaurants |
| GET | `/fetch-cart` | Get all cart items |
| POST | `/add-to-cart` | Add item to cart |
| PUT | `/remove-item` | Remove item from cart |
| PUT | `/update-cart-quantity` | Update cart item quantity |
| POST | `/place-cart-order` | Place order from cart |
| GET | `/fetch-orders` | Get all orders |
| PUT | `/update-order-status` | Update order status |
| PUT | `/cancel-order` | Cancel an order |

</details>

---

## 🗄️ Database Schemas

<details>
<summary><b>Click to expand schemas</b></summary>

| Schema | Fields |
|---|---|
| **User** | username, email, password, usertype, approval |
| **Admin** | categories, promotedRestaurants |
| **Restaurant** | ownerId, title, address, mainImg, menu |
| **FoodItem** | title, description, itemImg, category, menuCategory, restaurantId, price, discount, rating |
| **Orders** | userId, name, email, mobile, address, pincode, restaurantId, foodItemId, quantity, price, paymentMethod, orderStatus |
| **Cart** | userId, restaurantId, foodItemId, foodItemName, foodItemImg, quantity, price, discount |

</details>

---

## 👥 User Roles

| Role | Capabilities |
|---|---|
| 🧑 **Customer** | Browse restaurants, add to cart, place & track orders |
| 🍴 **Restaurant Owner** | Manage menu items, view & update order status |
| 🛡️ **Admin** | Approve restaurants, manage categories, promote restaurants |

---

## 🔒 Security

- 🔐 bcrypt password hashing for all users
- 🌐 CORS middleware configured
- 🔑 Environment variables via dotenv — API keys never committed
- ✅ Restaurant approval workflow — owners need admin approval before going live

---

## 👨💻 Author

<div align="center">

**KOTHA PURANDESH**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PurandeshKotha)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kotha-purandesh-b5b39b348/)

</div>

---

<div align="center">
  <sub>Built with ❤️ using MongoDB · Express · React · Node.js</sub>
</div>
