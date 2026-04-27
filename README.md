# NOVEX - Premium Fashion E-Commerce Platform

## Project Overview

**NOVEX** is a fully functional, end-to-end e-commerce web application built to provide a premium fashion shopping experience. It features a modern, responsive storefront for customers and a secure, real-time Admin Portal for managing customer orders.

This project was developed to demonstrate a strong understanding of frontend web development, state management, and backend database integration using REST APIs.

---

## 🛠️ Technologies & Tools Used

### Frontend (User Interface)
* **HTML5:** Structures the storefront and admin panel with semantic meaning.
* **Vanilla CSS3:** Provides a highly customized, premium aesthetic using:
  * CSS Variables for theming (`--accent`, `--black`, `--cream`).
  * Modern layouts using **Flexbox** and **CSS Grid**.
  * Smooth micro-interactions, CSS animations (`@keyframes`), and hover states.
* **Vanilla JavaScript (ES6+):** Handles all client-side logic without the need for heavy frameworks like React or Angular. 

### Backend & Database
* **Supabase (PostgreSQL):** A Backend-as-a-Service (BaaS) used as the primary database. 
  * It stores customer `orders` and `order_items` in a relational database.
  * The frontend communicates with Supabase via standard asynchronous HTTP (`fetch`) requests using REST APIs.

### State Management & Storage
* **LocalStorage (Browser Storage):** Used to persist user-specific data across page reloads without a database. It stores:
  * The user's active shopping cart.
  * The user's mock authentication session (login/registration).
  * Recently viewed products.
* **SessionStorage:** Used in the Admin Panel to keep the admin securely logged in during their active browser session.

---

## ✨ Key Features & Functionality

### 1. Storefront (`novex_v3 (1).html`)
* **Dynamic Product Catalog:** Products are rendered dynamically from a JavaScript array, complete with badges (Sale, Hot, New) and original vs. discounted prices.
* **Category Filtering:** Users can filter products by category (Men, Women, Kids, Accessories, Sale) instantly.
* **Interactive Cart Drawer:** A slide-out cart that calculates subtotals, applies promo codes (e.g., `NOVEX10`), and allows quantity adjustments.
* **User Authentication:** Customers can "Create an Account" or "Sign In." The mock authentication system saves their profile to their local device.
* **Checkout & Order Processing:** Once a user places an order, the system bundles their cart, calculates totals, and securely pushes the order data directly to the **Supabase Database**.

### 2. Admin Portal (`admin.html`)
* **Secure Access:** Protected by a login screen (Username: `hitengarg`, Password: `hiten1234`).
* **Real-time Order Dashboard:** Automatically fetches all placed orders from Supabase and displays them in an organized data table.
* **Order Management Modal:** Admins can click on any order to see full details, including customer name, address, and an itemized breakdown of products purchased.
* **Live Status Updates:** Admins can change the status of an order (e.g., from *Pending* to *Shipped* or *Delivered*). This triggers a `PATCH` request to Supabase, updating the database in real time.

---

## 🚀 How to Run the Project

1. **No Local Server Required:** Because this project uses Vanilla web technologies and an external cloud database (Supabase), it does not require Node.js, Python, or Apache to run locally.
2. **Open the Storefront:** Simply double-click on `novex_v3 (1).html` to open it in Google Chrome, Safari, or Microsoft Edge.
3. **Open the Admin Panel:** Double-click on `admin.html` or click the "Admin Portal" link in the footer of the storefront.

---

## 🧠 What I Learned / Educational Value
* **REST API Integration:** Learning how to securely send (`POST`), retrieve (`GET`), and update (`PATCH`) data to a live database using JavaScript `fetch()`.
* **DOM Manipulation:** Dynamically creating HTML elements based on data arrays.
* **UI/UX Design:** Implementing modern design paradigms like glassmorphism, responsive grids, sticky headers, and toast notifications to create a "premium" feel.
* **Data Structures:** Managing complex JSON objects (like a user's cart containing multiple items with different quantities) and structuring database payloads.
