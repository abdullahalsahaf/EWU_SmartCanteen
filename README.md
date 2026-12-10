# EWU SmartCanteen

A canteen ordering and wallet system for East West University, built for **CSE302 (Database Systems)**.

Students and faculty browse the menu, order food, and pay from a prepaid wallet. The canteen manager handles live orders, stock, menu items, wallet recharge, and RFID card checkout. The project focuses on the **backend and database**.

## Features

- Register and log in (passwords hashed with bcrypt)
- Role-based access for Student, Faculty, and Admin
- Student dashboard: browse menu, cart, checkout, cancel order, update profile
- Wallet balance with recharge and transaction history
- Admin dashboard: live orders, mark ready, refund
- Menu and stock management (add, update, delete items)
- RFID card checkout using a stored procedure
- Triggers for stock checking and menu change auditing

## Tech Stack

- Python (Flask)
- MySQL (XAMPP)
- HTML, Bootstrap 5

## Database

7 tables: `Users`, `Categories`, `Menu_Items`, `Orders`, `Order_Items`, `Wallet_Transactions`, `Menu_Audit`

Also includes 2 triggers and 2 stored procedures (`sp_rfid_checkout`, `sp_refund_order`).

## Project Structure

```
EWU_SmartCanteen/
├── app.py                      # Flask application and routes
├── db_connect.py               # MySQL connection
├── requirements.txt
├── database/
│   ├── smartcanteen_full.sql   # Full database script
│   └── validation_queries.sql  # Test queries
├── templates/                  # HTML pages
├── static/                     # Images
└── storage/                    # Screenshots used in this README
```

## How to Run

1. Install the requirements:
   ```
   pip install flask bcrypt mysql-connector-python
   ```
2. Start **Apache** and **MySQL** in XAMPP.
3. Import `database/smartcanteen_full.sql` in phpMyAdmin (this creates `smartcanteen_db`).
4. Check the credentials in `db_connect.py` (default XAMPP: user `root`, empty password).
5. Run the app:
   ```
   python app.py
   ```
6. Open `http://127.0.0.1:5000` in your browser.

**Demo accounts** (password for all: `password123`):

| Role | Email |
|---|---|
| Admin | canteen.admin@ewubd.edu |
| Student | 2024-3-60-499@std.ewubd.edu |
| Faculty | antu.chowdhury@ewubd.edu |

## Screenshots

### Login
![Login Page](storage/LoginPage.png)

### Register
![Register Account](storage/RegisterAccount.png)

### Student Dashboard
![Student Dashboard](storage/StudentDashboard.png)

### Canteen Manager Dashboard
![Canteen Manager Dashboard](storage/CanteenManagerDashBoard.png)

### Live Canteen Orders
![Live Canteen Order](storage/LiveCanteenOrder.png)

### Menu and Stock Management
![Menu and Stock Management](storage/MenuandStockManagement.png)

## Team

- Abdullah Al Sahaf
- Maliha Darimi Nowshin
- Ronok Jahan Tania