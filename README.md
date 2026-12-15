# Craveo

An end-to-end full-stack food ordering platform featuring a customer-facing responsive menu, real-time cart and order placement, Stripe checkout integration, a restaurant admin dashboard, and a Node.js/Express REST API backend.

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?style=flat-square)
![React](https://img.shields.io/badge/React-Frontend%20%26%20Admin-61DAFB?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-Express%20API-339933?style=flat-square)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square)

---

## System Architecture

```mermaid
flowchart LR
    subgraph Client ["Client Layer (React)"]
        direction TB
        C1["<b>Customer Storefront</b><br/>Menu Filtering • Cart Sync • Order Tracking"]
        A1["<b>Admin Dashboard</b><br/>Dish Management • Live Order Status"]
    end

    subgraph API ["Backend API (Node.js + Express)"]
        direction TB
        MW["<b>JWT Auth & Multer Middleware</b>"]
        RT["<b>REST Controllers</b><br/>/api/user • /api/food • /api/cart • /api/order"]
        MW --> RT
    end

    subgraph Services ["Database & External Services"]
        direction TB
        DB[("<b>MongoDB Atlas</b><br/>Users • Foods • Carts • Orders")]
        ST["<b>Stripe Checkout</b><br/>Payment Processing"]
        CL["<b>Cloudinary / Uploads</b><br/>Dish Images"]
    end

    C1 <-->|"Axios + JWT"| MW
    A1 <-->|"Axios + Admin Auth"| MW
    RT <-->|"Mongoose"| DB
    RT <-->|"Webhooks"| ST
    RT -->|"Image Upload"| CL
