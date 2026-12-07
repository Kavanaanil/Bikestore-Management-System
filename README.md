# Bike Store Management System | Database Design & SQL

## Project Overview

The Bike Store Management System is a relational database design project focused on organizing and managing the core operations of a retail bike store business.

The project models the relationships between customers, products, brands, categories, stores, employees, managers, warehouses, inventory, and sales orders.

The objective was to design a structured and scalable database that maintains data consistency, establishes relationships between business entities, and supports essential bike store operations.

The project progresses from conceptual data modeling to Entity Relationship Diagrams (ERD), Enhanced Entity Relationship (EER) modeling, and SQL-based relational database implementation.

## Project Objectives

- Design a conceptual data model representing the business requirements of a bike store.
- Identify business entities, attributes, and relationships.
- Develop ERD and EER diagrams to represent database structure and relationships.
- Translate conceptual models into relational database tables.
- Implement primary keys and foreign key constraints to maintain referential integrity.
- Organize data related to sales, inventory, customers, products, and store operations.

## Technology Stack

| Category | Technology |
|---|---|
| Database | MySQL |
| Query Language | SQL |
| Data Modeling | Conceptual Data Modeling |
| Database Design | ERD, EER Diagrams |
| Schema Design | Relational Database Modeling |

## Database Architecture

The database is organized around the major operational components of a bike retail business.

### 1. Customer Management
Stores customer information, including:
- Customer ID
- First and last name
- Email address
- Street address
- City, state, and postal code

### 2. Product and Catalog Management
Maintains product information and product classifications through:
- Products
- Brands
- Categories

Each product is associated with a brand and category, allowing products to be organized and identified consistently.

### 3. Store and Employee Management
Represents the organizational structure of the retail business through:
- Stores
- Store Managers
- Staff

The model captures store information, employee details, and managerial relationships.

### 4. Inventory and Warehouse Management
Supports inventory organization across stores and warehouses using:
- Warehouses
- Stocks
- Supply
- Store Contact Information
- Warehouse Contact Information

The stock table maintains product quantities associated with individual stores, while the supply table establishes relationships between warehouses and stores.

### 5. Order Management
Captures customer purchases and their associated products through:
- Orders
- Order Items

Order records contain order status, order date, required date, shipped date, customer information, and staff associations.

Order items capture product-level details, including quantity, list price, and discount.

## Database Modeling

The database design was developed through three stages.

### 1. Conceptual Data Model

The conceptual model identifies the major business entities, their attributes, and the relationships between them.

It provides a high-level representation of how different components of the bike store interact without focusing on physical database implementation.

![Conceptual Data Model](Bike%20Store%20-%20Conceptual.png)

### 2. Entity Relationship Diagram (ERD)

The ERD translates the conceptual model into a relational structure, illustrating entities, primary keys, foreign keys, and relationships between tables.

![Entity Relationship Diagram](Bike%20Store%20-%20ERD.png)

### 3. Enhanced Entity Relationship Diagram (EER)

The EER model provides a more detailed representation of the relational database structure, including attributes, key constraints, and table relationships.

![Enhanced Entity Relationship Diagram](Bike%20Store%20-%20EER.png)

## SQL Implementation

The database was implemented using MySQL.

The SQL script creates the `bike_store` schema and defines the relational tables with primary and foreign key constraints.

### Database Tables

| Functional Area | Tables |
|---|---|
| Customer Management | Customer |
| Product Management | Products, Brands, Categories |
| Store Management | Store, Store_managers, Staffs |
| Inventory Management | Stocks, Supply |
| Warehouse Management | Warehouse, warehouse_warehouse_contact |
| Contact Management | store_store_contact |
| Order Management | Orders, Order_items |

**Key SQL concepts implemented:**

- Database and schema creation
- CREATE TABLE statements
- Primary key constraints
- Foreign key relationships
- Data types and column constraints
- Relational table design
- Referential integrity

## Repository Structure

```text
Bikestore-Management-System/
│
├── Bike Store - Conceptual Data Model.docx
│
├── Bike Store - Conceptual.png
│
├── Bike Store - ERD.png
│
├── Bike Store - EER.png
│
└── Bike_Store - Final (1).sql
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/Kavanaanil/Bikestore-Management-System.git
```

2. Open MySQL Workbench or your preferred MySQL client.

3. Open the SQL file:

`Bike_Store - Final (1).sql`

4. Execute the script to create the `bike_store` schema and its associated tables.

**Note:** The script begins by dropping and recreating the `bike_store` schema. Back up any existing database with that name before execution.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Translating business requirements into conceptual database models.
- Designing relational database architectures.
- Identifying entities, attributes, primary keys, and foreign keys.
- Understanding relationships and cardinality between business entities.
- Developing ERD and EER diagrams.
- Implementing relational schemas using MySQL.
- Structuring databases to support retail operations, inventory tracking, and order management.

## Project Repository

[GitHub: Bike Store Management System](https://github.com/Kavanaanil/Bikestore-Management-System)
