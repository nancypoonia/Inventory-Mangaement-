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
