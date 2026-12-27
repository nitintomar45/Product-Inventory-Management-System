# Nitin Product Inventory Management System

A full-stack product and category inventory management web application built with Java 17, Spring Boot 3.5.6, Spring Data JPA, Hibernate, MySQL, HTML, CSS, and JavaScript.

## Features
- Add, edit, delete, and search products
- Add, edit, delete, and search categories
- Product SKU uniqueness validation
- Low-stock highlighting for 5 or fewer units
- REST API backed by Spring Data JPA and MySQL

## Setup (Windows)
1. Install Java 17, Maven, and MySQL; start MySQL.
2. Create database (optional, it can be auto-created):
   ```sql
   CREATE DATABASE nitin_inventory_db;
   ```
3. Set your MySQL password in environment variable: `set DB_PASSWORD=your_mysql_password` (or edit `application.properties`).
4. From the project directory run: `mvn spring-boot:run`
5. Open `http://localhost:8081`.

Database username defaults to `root`. Configure `DB_USERNAME` and `DB_PASSWORD` environment variables as needed.
