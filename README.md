````markdown
# 📦 InventoryPro — Inventory Management System

A full-stack web-based **Inventory Management System** built using the **MERN stack** to streamline inventory tracking, stock movement, purchases, sales, and department-wise inventory management.

## 🚀 Overview

InventoryPro is designed to replace manual and spreadsheet-based inventory workflows with a centralized, responsive, and scalable web application.

The system provides real-time visibility into stock levels, transaction history, departmental inventory, and low-stock items while providing secure, role-based access to users.

## ✨ Features

- 🔐 **User Authentication & Authorization**
  - User registration and login
  - Role-based access control
  - Protected routes
  - Department-specific access

- 📦 **Inventory Management**
  - Add, update, view, and manage inventory items
  - Department-wise inventory categorization
  - Real-time stock updates
  - Stock quantity validation

- 🏢 **Department-wise Inventory**
  - Electrical
  - Mechanical
  - Tools
  - Consumables
  - Safety Equipment

- 🛒 **Purchase Management**
  - Record purchases
  - Track purchase history
  - Update inventory based on purchases

- 💰 **Sales Management**
  - Record sales
  - Track sales history
  - Automatically update stock levels

- 📊 **Dashboard & Analytics**
  - Inventory overview
  - Department-wise inventory visualization
  - Purchase and sales trends
  - Date-based filtering
  - Inventory summaries

- ⚠️ **Low-Stock Alerts**
  - Identify items below their critical stock threshold
  - Helps prevent stock shortages

- 📄 **Reports**
  - Generate department-level reports
  - Export billing/report information as PDF

- 📝 **Transaction History**
  - Track inventory actions
  - Maintain purchase and sales records
  - Improve traceability and accountability

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- JavaScript
- Responsive UI/UX
- Dynamic Routing
- Charts and Interactive Components

### Backend
- Node.js
- Express.js
- RESTful APIs
- CRUD Operations
- Middleware

### Database
- MongoDB

## 🏗️ System Architecture

```text
┌─────────────────────────┐
│       React.js          │
│       + Vite            │
│      Frontend           │
└────────────┬────────────┘
             │
             │ REST API
             ▼
┌─────────────────────────┐
│      Node.js            │
│      Express.js         │
│       Backend            │
└────────────┬────────────┘
             │
             │ Database Queries
             ▼
┌─────────────────────────┐
│       MongoDB           │
│ Inventory & Transactions│
│ Users & Departments     │
└─────────────────────────┘
````

## 📂 Main Modules

| Module         | Description                                       |
| -------------- | ------------------------------------------------- |
| 📊 Dashboard   | Overview of inventory and transaction information |
| 📦 Inventory   | Manage and monitor stock items                    |
| 🏢 Departments | View inventory department-wise                    |
| 🛒 Purchases   | Record and track purchases                        |
| 💰 Sales       | Record and track sales                            |
| 📜 History     | View inventory transaction history                |
| ⚙️ Settings    | Manage application settings and access            |

## 🔄 Application Workflow

```text
User Login
    ↓
Authentication & Role Verification
    ↓
Dashboard
    ↓
┌──────────────┬──────────────┬──────────────┬──────────────┐
│  Inventory   │  Purchases   │    Sales     │   Reports    │
└──────────────┴──────────────┴──────────────┴──────────────┘
       ↓              ↓              ↓
   Stock View    Stock Increase  Stock Decrease
       ↓              ↓              ↓
       └──────────────┴──────────────┘
                      ↓
              Updated Inventory
```

## 🧠 Core Functionality

### Stock Threshold Alerts

```text
Current Stock ≤ Minimum Threshold
                ↓
          Low-Stock Alert
```

### Transaction Processing

```text
Purchase
   ↓
Record Transaction
   ↓
Increase Stock
   ↓
Update Inventory
```

```text
Sale
   ↓
Record Transaction
   ↓
Decrease Stock
   ↓
Update Inventory
```

## 🔒 Security

The application includes:

* User authentication
* Role-based access control
* Protected routes
* Backend middleware
* Department-specific access
* Input and stock validation

## 🧪 Testing

The application was tested using simulated inventory datasets representing different departments and item categories.

Testing included:

* CRUD operations
* Authentication
* Role-based access
* Inventory updates
* Department filtering
* Purchase transactions
* Sales transactions
* Low-stock alerts
* Transaction history
* Report generation

Testing showed approximately **40–50% improvement in retrieval and updating times compared with manual inventory logs**.

## 📈 Project Outcomes

* Centralized inventory management
* Department-wise item tracking
* Real-time stock visibility
* Purchase and sales history tracking
* Reduced dependency on spreadsheets
* Reduced manual data-entry errors
* Secure role-based access
* Downloadable reports
* Improved inventory accessibility and transparency

## 💻 Installation & Setup

### Prerequisites

* Node.js
* npm
* MongoDB
* Git

### Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_NAME>
```

### Install Dependencies

For the frontend:

```bash
cd frontend
npm install
```

For the backend:

```bash
cd backend
npm install
```

### Environment Variables

Create a `.env` file in the backend directory:

```env
PORT=<YOUR_PORT>
MONGODB_URI=<YOUR_MONGODB_CONNECTION_STRING>
JWT_SECRET=<YOUR_SECRET_KEY>
```

### Run the Backend

```bash
cd backend
npm run dev
```

### Run the Frontend

Open another terminal:

```bash
cd frontend
npm run dev
```

## 📸 Screenshots

Add screenshots of the application here.

### Dashboard

```markdown
![Dashboard](./screenshots/dashboard.png)
```

### Inventory

```markdown
![Inventory](./screenshots/inventory.png)
```

### Transactions

```markdown
![Transactions](./screenshots/transactions.png)
```

## 🔮 Future Enhancements

* 📊 Predictive inventory analytics
* 🤖 Stock shortage forecasting
* 📷 Barcode integration
* 📡 RFID integration
* 👥 More granular user permissions
* 💾 Automated database backups
* 📝 Advanced system logging
* 🏭 Multi-plant inventory management
* 📈 Vendor and supplier analytics

## 👩‍💻 Developer

**Nancy**

Full Stack Developer
BML Munjal University

### Project

**InventoryPro — Inventory Management System**

Developed during Practice School-II at **Rico Auto Industries Ltd.**

## ⭐ Support

If you found this project useful, consider giving the repository a ⭐.

```
```
