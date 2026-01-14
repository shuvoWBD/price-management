# price-management
To know the current price and previous Price of any product


Perfect! Now that I have all the files you’ve shared (`add_price.php`, `add_price_process.php`, `add_product.php`, `insert_product.php`, `db_connection.php`, `graph.php`, `index.php`, `login.php`, `price_list.php`, and `products_database.sql`), I can create a **full project overview, key features, and technical architecture** for your Price Management System.

Here’s a complete summary:

---

### **Project Overview**

The **Price Management System** is a web-based application built using **PHP, MySQL, and Bootstrap** that allows users to manage products and track their prices over time. Users can add new products, record prices, view a list of products with their latest prices, and generate graphs showing price trends. The system also includes user authentication to ensure secure access. It provides a clean and intuitive interface for managing and visualizing price-related data efficiently.

---

### **Key Features**

* User authentication (login system) for secure access.
* Add new products with name and description.
* Add and manage product prices with dates.
* View a list of products along with their latest prices.
* Generate graphical representations of price history for each product using Chart.js.
* Responsive and user-friendly interface using Bootstrap.
* Data persistence via MySQL database (`products`, `prices`, `users`).

---

### **Technical Architecture**

**Frontend:**

* HTML + Bootstrap for responsive UI.
* Forms for adding products and prices.
* Tables for listing products and their prices.
* Chart.js for displaying price trends graphically.

**Backend:**

* PHP scripts for handling form submissions, database queries, and session management.
* Files include:

  * `add_product.php` / `insert_product.php` – add new products.
  * `add_price.php` / `add_price_process.php` – add prices for products.
  * `price_list.php` – display products and their latest prices.
  * `graph.php` – generate line charts of price history.
  * `login.php` – user authentication.
  * `db_connection.php` – database connection.
  * `index.php` – main dashboard linking all functionalities.

**Database (MySQL):**

* `products` – stores product information (`id`, `name`, `description`).
* `prices` – stores product prices over time (`id`, `product_id`, `price`, `date_added`).
* `users` – stores user login credentials (`id`, `username`, `password`).
* Proper relationships: `prices.product_id` → `products.id`.

**Workflow:**

1. Users log in via `login.php`.
2. Dashboard (`index.php`) provides access to add products, add prices, view price lists, and graphs.
3. Adding a product or price triggers `insert_product.php` or `add_price_process.php` to update the database.
4. Price lists and graphs dynamically fetch data from the database.

---

If you want, I can also **write a concise 2–3 line definition of the project** and a **diagram-like summary of the workflow** for easy documentation in your report.

Do you want me to do that next?
