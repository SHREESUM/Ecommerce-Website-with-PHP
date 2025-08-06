# 🧵 Handicraft E-Commerce Website

This is a basic Handicraft E-Commerce web application developed using **PHP**, **MySQL**, **HTML**, **CSS**, and **JavaScript**. The website includes core functionalities found in real-world e-commerce platforms and supports multiple user roles: **Visitors**, **Registered Customers**, and **Admins**.

---

## 🚀 Features

### 🛍️ For Customers
- Browse handicraft products by category
- View product details
- Register & Login system
- Add items to cart
- Place orders
- View order status and shipping time
- Profile management

### 🧑‍💼 For Admin
- Admin login panel
- Dashboard with real-time notifications
- View and manage all orders
- Add/edit/delete products
- Manage registered customers
- Monitor site statistics

### 👤 User Roles
- **Visitor** – can browse products
- **Customer** – can register, login, purchase, and track orders
- **Admin** – can manage everything from the dashboard

---

## ⚙️ Technologies Used
- **Frontend**: HTML, CSS, JavaScript
- **Backend**: PHP
- **Database**: MySQL
- **Server**: Apache (XAMPP recommended for local setup)

---

## 📁 Folder Structure
├── admin/ # Admin dashboard files
├── customer/ # Customer dashboard files
├── includes/ # DB connection and common functions
├── assets/ # CSS, JS, and image assets
├── public/ # Public-facing pages
├── login.php # Login page
├── register.php # Registration page
└── index.php # Home page


--------SET UP THIS--------------

1. **Clone this repository**
   ```bash
   git clone https://github.com/your-username/handicraftweb.git 
or Download the zipfile and extract

2. **Place this file on below location**
   C:/xampp/htdocs/handicraftweb

3. **Create a MySQL database and import the included 'handicrafts.sql' file**
  i. Open phpMyAdmin
  ii. Create a new database 'handicrafts'
  iii. Import the provided handicrafts.sql file it is located inside the sql folder

4. Configure database
  Edit the database file 'db.php' inside includes folder ->includes/db.php with your database credentials

5. Start Apache and MySQL from XAMPP control panel

6. Visit the site in your browser:
  http://localhost/handicraftweb/
