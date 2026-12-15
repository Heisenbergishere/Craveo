<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Craveo Project Overview"/>

<a href="https://github.com/Heisenbergishere/Craveo"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2600&pause=800&color=00FF9C¢er=true&vCenter=true&width=780&height=42&lines=Craveo+%E2%80%94+Full-Stack+Food+Delivery+Platform;End-to-End+Menu%2C+Real-Time+Cart%2C+Stripe+Checkout+%26+Admin+Panel;Clean+Architecture+%C2%B7+Automated+Setup+%C2%B7+Production+Ready" alt="Craveo animated summary"/></a>

<img src="https://img.shields.io/badge/JavaScript-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="JavaScript"/>
<img src="https://img.shields.io/badge/React-0A0E14?style=flat-square&labelColor=0A0E14&color=00B4FF" alt="React"/>
<img src="https://img.shields.io/badge/Node.js%20%26%20Express-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="Node.js & Express"/>
<img src="https://img.shields.io/badge/MongoDB-0A0E14?style=flat-square&labelColor=0A0E14&color=00B4FF" alt="MongoDB"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## Project Overview

**Craveo** is an end-to-end full-stack food ordering platform featuring a customer-facing responsive menu, real-time cart and order placement, Stripe checkout integration, a full-featured restaurant admin panel, and an Express/MongoDB REST API backend.

<img src="./assets/divider.svg" width="100%" alt=""/>

## System & UI Flow Diagram

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#0F172A', 'primaryTextColor': '#E2E8F0', 'primaryBorderColor': '#00FF9C', 'lineColor': '#00B4FF', 'secondaryColor': '#1E293B', 'tertiaryColor': '#0A0E14'}}}%%
flowchart LR
    subgraph Client ["🖥️ Client Interfaces (React)"]
        direction TB
        C1["<b>Customer Storefront</b><br/>• Browse & Filter Menu<br/>• Real-Time Cart Sync<br/>• Place Order & Track Live Status"]
        A1["<b>Admin Control Panel</b><br/>• Add / Edit / Remove Dishes<br/>• Upload Food Images<br/>• Update Delivery Pipeline"]
    end

    subgraph API ["⚙️ Backend REST API (Node.js + Express)"]
        direction TB
        MW["<b>JWT Auth & Multer Middleware</b><br/>Token Verification & File Parsing"]
        RT["<b>Modular Route Controllers</b><br/>/api/user • /api/food<br/>/api/cart • /api/order"]
        MW --> RT
    end

    subgraph Services ["🗄️ Database & External Services"]
        direction TB
        DB[("<b>MongoDB Atlas</b><br/>Users • Foods • Carts • Orders")]
        ST["<b>Stripe Checkout</b><br/>Secure Payment Verification"]
        CL["<b>Cloudinary / Media Store</b><br/>Dish Asset Hosting"]
    end

    C1 <-->|"Axios HTTPS + JWT"| MW
    A1 <-->|"Axios HTTPS + Admin Auth"| MW
    RT <-->|"Mongoose ODM"| DB
    RT <-->|"Payment Session & Webhook"| ST
    RT -->|"Image Upload Stream"| CL
