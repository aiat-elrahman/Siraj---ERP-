# Siraj ERP System

## 🎯 Overview

This project is a custom-built internal operating system for managing Siraj Candles business operations.

The system handles:

* Multi-location inventory
* Orders from multiple channels (WhatsApp, Instagram, website, in-store)
* Bazaar (event-based) sales tracking
* WhatsApp order confirmation
* Payment tracking (COD + deposit)
* Promotions and discounts
* Business analytics

---

## 🧠 Core Philosophy

* One source of truth for all data
* No hardcoded business entities (locations, channels, products)
* Fixed business logic (inventory, order lifecycle)
* Scalable architecture

---

## 🏗️ Architecture

Monorepo structure:

* Frontend: Next.js
* Backend: NestJS
* Database: PostgreSQL (Prisma ORM)

---

## 📁 Project Structure

```
apps/
  backend/
  frontend/

packages/
  db/
  types/
  utils/
```

---

## 🚀 Development Phases

### Phase 1

* Database schema (Prisma)
* Products
* Locations

### Phase 2

* Inventory system
* Stock transfers

### Phase 3

* Orders & reservation logic

### Phase 4

* WhatsApp confirmation
* Payments

### Phase 5

* Events (bazaars)
* Promotions

---

## 🔐 Roles

### Admin-Level

* Full access to all data and system controls

### Operators

* Limited to assigned location(s)
* Can create orders and view inventory

---

## 📦 Key Features

* Real-time inventory tracking across locations
* Order lifecycle management
* Reservation system for online orders
* Event-based analytics (bazaars)
* WhatsApp confirmation flow

---

## ⚠️ Rules

* Inventory logic handled only in backend
* No direct DB access from frontend
* All changes go through API
* No duplication of logic

---

## 📌 Status

🚧 In development — building core system

