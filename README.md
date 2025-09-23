#Create Database & Tables
SOURCE create_ecommerce_db.sql;

#Insert Sample Data
SOURCE insert_sample_data.sql;

#Verify Data
SELECT * FROM users;
SELECT * FROM products;
SELECT * FROM orders;

#all products in "Electronics" category
SELECT p.name, p.price 
FROM products p
JOIN categories c ON p.category_id = c.category_id
WHERE c.name = 'Electronics';

#all orders for a specific user
SELECT o.order_id, o.total_amount, o.order_status, o.placed_at
FROM orders o
JOIN users u ON o.user_id = u.user_id
WHERE u.username = 'swetha';

#inventory stock for each product
SELECT p.name, i.quantity
FROM inventory i
JOIN products p ON i.product_id = p.product_id;

#reviews for a product
SELECT u.username, r.rating, r.title, r.body
FROM reviews r
JOIN users u ON r.user_id = u.user_id
WHERE r.product_id = 1;
