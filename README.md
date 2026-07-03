# 💰 ExpenseVision

**ExpenseVision** is a full-stack personal finance management platform that helps users organize their expenses, manage budgets, monitor savings goals, and gain valuable financial insights. Integrated with AI-powered OCR technology, the application can automatically extract expense details from receipts, making expense tracking faster and more convenient.



---

# 🚀 Features

## 💳 Expense Management

* Create, edit, delete, and organize expense records
* Categorize expenses for better financial tracking
* View complete transaction history

## 🌍 Multi-Currency Support

Manage expenses in multiple currencies, including:

* INR
* USD
* EUR
* GBP

The application automatically displays the appropriate currency symbols for a seamless experience.

## 🧾 AI Receipt Scanner

Upload receipt images and let OCR automatically identify and extract:

* Amount
* Date
* Merchant Name
* Description

This reduces manual data entry and improves accuracy.

## 📊 Budget Planning

* Set monthly budgets for different expense categories
* Monitor spending against allocated budgets
* Receive a clear overview of your financial planning

## 🎯 Savings Goals

* Create personalized savings targets
* Track progress using intuitive visual indicators
* Stay motivated toward achieving financial objectives

## 📈 Financial Analytics

Gain deeper insights into your spending habits with:

* Daily and monthly reports
* Interactive charts
* Category-wise analysis
* Spending summaries

## ❤️ Financial Health Assessment

The application evaluates spending behavior and generates a financial health score to help users make informed financial decisions.

## 🔒 Secure Authentication

* JWT-based authentication
* Encrypted password storage using bcrypt
* Protected user sessions
* Secure API access

---

# 🛠️ Technology Stack

## Frontend

* React.js
* Tailwind CSS
* Axios
* Recharts
* Vite

## Backend

* FastAPI
* SQLAlchemy
* SQLite
* EasyOCR
* Passlib
* Python-JOSE (JWT)
* Uvicorn

---

# ⚙️ Installation

## Prerequisites

* Python 3.8+
* Node.js 16+
* npm or Yarn

---

## Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment.

### Windows

```bash
python -m venv venv
.\venv\Scripts\activate
```

### Linux/macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

(Optional) Configure environment variables by creating a `.env` file using `.env.example` as a reference.

Run the backend server:

```bash
uvicorn main:app --host 0.0.0.0 --port 8001 --reload
```

API documentation will be available at:

```
http://localhost:8001/docs
```

---

## Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
```

Install packages:

```bash
npm install
```

For local development, replace the deployed backend URL with:

```
http://localhost:8001
```

Start the frontend:

```bash
npm run dev
```

The application will run on:

```
http://localhost:5173
```

---

# 📱 How to Use

### User Registration

Create a new account or log in with existing credentials.

### Dashboard

Monitor:

* Recent transactions
* Budget utilization
* Financial health score
* Overall expense summary

### Record Expenses

Users can:

* Add expenses manually
* Upload receipts for automatic OCR-based extraction

### Budget Management

Create category-wise monthly budgets and monitor spending patterns.

### Savings Goals

Set financial milestones and monitor progress over time.

### Analytics

Explore detailed reports and visual dashboards to better understand spending behavior.

### AI Insights

Receive intelligent recommendations that help improve budgeting and financial planning.

---

# 📂 Project Structure

```text
ExpenseVision/
│
├── backend/
│   ├── main.py
│   ├── models.py
│   ├── schemas.py
│   ├── database.py
│   ├── auth.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

---

# 🔗 REST API

## Authentication

* Register new users
* Login and generate JWT access tokens

## Expense Management

* Create expenses
* Retrieve expense records
* Update expense details
* Delete expenses

## Receipt OCR

* Upload receipt images
* Automatically extract expense information

## Budget Management

* Create budgets
* Retrieve budget details

## Savings Goals

* Create savings goals
* Monitor progress

## Analytics

* Dashboard summary
* Daily reports
* Monthly reports
* Financial health score
* AI-powered financial insights

---

# 🔐 Security

* Passwords are securely hashed using bcrypt
* JWT-based authentication protects user accounts
* Sensitive information is never exposed through API responses
* Secure session management for authenticated users

---

# ⭐ Project Highlights

* AI-powered receipt scanning
* Full-stack architecture
* Multi-currency expense management
* Budget planning and savings tracking
* Interactive financial analytics dashboard
* Secure JWT authentication
* Responsive and modern user interface
* Scalable backend with FastAPI

---

# 📄 License

This project is developed for educational, learning, and portfolio purposes. You are welcome to explore, modify, and extend it for personal or academic use.


---

## ❤️ Built with FastAPI, React, Tailwind CSS, EasyOCR, and modern web technologies.
