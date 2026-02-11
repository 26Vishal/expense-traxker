# 💸 Expense Tracker System (SQLAlchemy + SQLite)

## 📌 Project Overview

The **Expense Tracker System** is a Command Line Interface (CLI) based financial management application developed using **Python, SQLAlchemy ORM, and SQLite**.

This project helps users manage daily expenses, categorize spending, track subscriptions, and monitor monthly budgets with alert notifications.

It is designed to demonstrate database management, ORM relationships, CRUD operations, and financial reporting in a real-world use case.

---

## 🚀 Features

* ➕ Add and manage expense categories
* 💸 Record daily expenses
* ✏️ Update existing expenses
* 🗑️ Delete expenses
* 🔍 Search expenses by date
* 📊 Category-wise expense reports
* 🔁 Track recurring subscriptions
* 💰 Set monthly budgets
* 🚨 Budget exceed alerts

---

## 🧱 Technologies Used

| Technology     | Purpose               |
| -------------- | --------------------- |
| Python         | Core programming      |
| SQLAlchemy     | ORM database handling |
| SQLite         | Local database        |
| CLI (Terminal) | User interface        |

---

## 🗄️ Database Structure

The project uses **4 tables**:

### 1️⃣ Categories

Stores expense categories.

| Column | Type         |
| ------ | ------------ |
| id     | Integer (PK) |
| name   | String       |

---

### 2️⃣ Expenses

Stores daily expense records.

| Column      | Type         |
| ----------- | ------------ |
| id          | Integer (PK) |
| title       | String       |
| amount      | Float        |
| date        | String       |
| category_id | Integer (FK) |

---

### 3️⃣ Subscriptions

Stores recurring payments.

| Column    | Type         |
| --------- | ------------ |
| id        | Integer (PK) |
| name      | String       |
| amount    | Float        |
| next_date | String       |

---

### 4️⃣ Budgets

Stores monthly spending limits.

| Column       | Type         |
| ------------ | ------------ |
| id           | Integer (PK) |
| month        | String       |
| limit_amount | Integer      |

---

## 🔗 Relationships

* One Category → Many Expenses
* Linked via Foreign Key:

```
expenses.category_id → categories.id
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```
git clone https://github.com/your-username/expense-tracker.git
cd expense-tracker
```

### 2️⃣ Install Dependencies

```
pip install sqlalchemy
```

### 3️⃣ Run Project

```
python main.py
```

Database (`fintrack.db`) will be created automatically.

---

## 🖥️ Application Menu

```
1. Add Category
2. Add Expense
3. Update Expense
4. Delete Expense
5. Search Expense by Date
6. Category Expense Report
7. Add Subscription
8. Show Subscriptions
9. Set Monthly Budget
10. Budget Alert
11. Exit
```

---

## 🔄 Project Workflow

1. User creates categories
2. Expenses are recorded under categories
3. Data stored in SQLite database
4. Reports generated using SQL queries
5. Budgets are set monthly
6. System alerts when spending exceeds limit

---

## 📊 Example Use Case

* Add Category → Food
* Add Expense → Pizza ₹500
* Set Budget → ₹5000
* Generate Report → Food ₹500
* Budget Alert → Within limit

---

## 🧠 Concepts Implemented

* Object Relational Mapping (ORM)
* CRUD Operations
* One-to-Many Relationships
* Foreign Keys
* SQL Joins
* Aggregate Functions (SUM)
* Budget Monitoring Logic

---

## 📂 Project Structure

```
expense-tracker/
│
├── main.py          # Application code
├── fintrack.db     # SQLite database
└── README.md       # Project documentation
```

---

## 🔮 Future Enhan

## cements

* GUI interface (Tkinter / Web)
* Expense charts & analytics
* Excel export reports
* User authentication
* Mobile app integration

---

## 👨‍💻 Author

**Vishal Kumar Gupta**
B.Tech CSE Student

---

## 📜 License

This project is for educational purposes only.
