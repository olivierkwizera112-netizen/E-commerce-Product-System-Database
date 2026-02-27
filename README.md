🛒 E-Commerce Product System

A fully normalized E-Commerce Database System (3NF) designed for academic submission and real-world online trading operations.

📌 Database Setup
CREATE DATABASE ecommerce_db;
USE ecommerce_db;
🗄️ Database Structure
👤 1. Users

Stores customers and administrators.

CREATE TABLE Users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    role ENUM('customer', 'admin') DEFAULT 'customer',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
Explanation

user_id → Unique identifier

email → Must be unique

password_hash → Stores encrypted password

role → Defines authorization

created_at → Account creation time

📂 2. Categories
CREATE TABLE Categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(100) NOT NULL,
    description TEXT
);

One category ➝ Many products

🛍 3. Products
CREATE TABLE Products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    category_id INT,
    product_name VARCHAR(150) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL,
    brand VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('active', 'inactive') DEFAULT 'active',

    FOREIGN KEY (category_id) REFERENCES Categories(category_id)
        ON DELETE SET NULL
);
Notes

DECIMAL(10,2) ensures accurate money storage

ON DELETE SET NULL prevents data loss

🖼 4. ProductImages
CREATE TABLE ProductImages (
    image_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    image_url VARCHAR(255) NOT NULL,
    is_primary BOOLEAN DEFAULT FALSE,

    FOREIGN KEY (product_id) REFERENCES Products(product_id)
        ON DELETE CASCADE
);

One product ➝ Many images

📦 5. Inventory
CREATE TABLE Inventory (
    inventory_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT UNIQUE,
    stock_quantity INT DEFAULT 0,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP 
        ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (product_id) REFERENCES Products(product_id)
        ON DELETE CASCADE
);

One product ➝ One inventory record

🧾 6. Orders
CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10,2) NOT NULL,
    order_status ENUM(
        'pending','paid','shipped',
        'delivered','cancelled'
    ) DEFAULT 'pending',

    FOREIGN KEY (user_id) REFERENCES Users(user_id)
        ON DELETE CASCADE
);

One user ➝ Many orders

🧮 7. OrderItems
CREATE TABLE OrderItems (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    subtotal DECIMAL(10,2) NOT NULL,

    FOREIGN KEY (order_id) REFERENCES Orders(order_id)
        ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
        ON DELETE CASCADE
);

Handles Many-to-Many relationship between Orders and Products.

💳 8. Payments
CREATE TABLE Payments (
    payment_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    payment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    amount_paid DECIMAL(10,2) NOT NULL,
    payment_method ENUM(
        'card','paypal',
        'bank_transfer','cash'
    ),
    payment_status ENUM(
        'pending','completed','failed'
    ) DEFAULT 'pending',
    transaction_reference VARCHAR(100),

    FOREIGN KEY (order_id) REFERENCES Orders(order_id)
        ON DELETE CASCADE
);

One order ➝ One or multiple payments

⭐ 9. Reviews
CREATE TABLE Reviews (
    review_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    user_id INT NOT NULL,
    rating INT CHECK (rating BETWEEN 1 AND 5),
    comment TEXT,
    review_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (product_id) REFERENCES Products(product_id)
        ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES Users(user_id)
        ON DELETE CASCADE
);

Allows customers to review products.

🔗 Relationships Summary

One Category ➝ Many Products

One Product ➝ Many Images

One Product ➝ One Inventory

One User ➝ Many Orders

One Order ➝ Many OrderItems

One Order ➝ One/Many Payments

One Product ➝ Many Reviews

📊 Normalization (3NF)
✅ First Normal Form (1NF)

Atomic values

No repeating groups

✅ Second Normal Form (2NF)

No partial dependency

✅ Third Normal Form (3NF)

No transitive dependency

All non-key attributes depend only on primary key

🎯 Why This Design Is Good

Proper Primary Keys

Proper Foreign Keys

Referential Integrity

No Data Redundancy

Real-world E-Commerce Model

Scalable Architecture

🚀 Future Improvements

For higher academic marks, you can add:

ShoppingCart table

Wishlist table

Address table

Shipping table

Coupons / Discounts table

Database Triggers (Auto reduce stock)

Stored Procedures

Views for reporting

Indexing for performance

👨‍💻 Author

KWIZERA Olivier
E-Commerce Database System Project
Academic Submission – 3NF Design
