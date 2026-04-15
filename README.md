# 🛒 Silicon Solutions E-Commerce Platform

A real-time, full-stack e-commerce web application built with **Node.js, Express, and MongoDB**. This platform simulates a tech hardware store ("Silicon Solutions") and features a dynamic shopping cart, secure user authentication, an administrative dashboard, and real-time inventory updates powered by WebSockets.

## ✨ Key Features

### 🛍️ Customer Experience
* **Real-Time Inventory:** Utilizes **Socket.io** to broadcast new products to all connected clients instantly. If an admin adds a product, users see it appear on their screen without refreshing.
* **Interactive Shopping Cart:** AJAX-powered cart operations allow users to add, update, or remove items seamlessly. Includes a dynamic, animated cart badge notification.
* **Smart UI/UX:** Client-side pagination, Grid/List view toggling (with state saved to `localStorage`), and native Snackbar toast notifications for user feedback.
* **Seamless Checkout:** Converts user cart sessions into pending orders, clearing the cart and logging the delivery address.

### 🛡️ Administrative Dashboard
* **Inventory Management:** Complete CRUD capabilities for Categories, Subcategories, and Products.
* **Quick-Add Modal:** Administrators can bypass page reloads to add products directly from the shop floor using an AJAX-powered modal integrated with **Multer** for asynchronous image uploading.
* **Order Tracking:** View all customer orders, including calculated totals, shipping addresses, and order statuses.

## 🛠️ Technical Stack

* **Backend:** Node.js with Express.js
* **Database:** MongoDB (via Mongoose ODM)
* **Real-Time Communication:** Socket.io
* **View Engine:** `raz` (Razor syntax for Express)
* **File Uploads:** `multer` (for AJAX requests) and `formidable` (for legacy form posts)
* **Authentication:** Session-based auth using `express-session`
* **Frontend:** HTML5, CSS3, jQuery, Bootstrap Icons

## 🗄️ Database Architecture

The application uses **Mongoose** to enforce structured schemas on a NoSQL database:
* **Users:** Tracks `username`, `password`, and `role` (Admin vs. User).
* **Categories:** Hierarchical schema containing subcategory arrays.
* **Products:** Stores pricing (with automatic comma-cleaning), descriptions, featured status, and image paths.
* **Carts & Orders:** Relational structures mapping `userid` to specific `productid` arrays, tracking quantities, prices, and timestamps.

## 🚀 Getting Started

### Prerequisites
* [Node.js](https://nodejs.org/) (v14 or higher recommended)
* [MongoDB](https://www.mongodb.com/try/download/community) (Running locally on default port `27017`)


