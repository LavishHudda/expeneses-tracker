# Family Expense Tracker

A professional desktop application for managing family income and expenses, built with Python and Tkinter.

## Features

- **Income Management** – Add income with source (Salary, Business, Freelancing, Rent, Other), amount, date, and description
- **Expense Management** – Track expenses across 10 categories (Petrol/Transport, Home, Kitchen/Grocery, Shopping, Car & Bike Maintenance, School Fees, Education, Medical, Daily Small Expenses, Other)
- **Transaction History** – View all income and expenses, with search, date filter, edit, and delete
- **Financial Summary Dashboard** – Total income, total expenses, and savings (Income − Expenses); monthly summary
- **Reports & Charts** – Expense category pie chart, monthly expense bar chart, income vs expense comparison (requires matplotlib)
- **Export** – Export filtered transactions to CSV
- **Login** – Simple login (default: admin / admin123)
- **Dark Mode** – Toggle light/dark theme from the sidebar

## Requirements

- Python 3.8+
- pandas (for data analysis and charts)
- matplotlib (for charts)

## Installation

```bash
pip install -r requirements.txt
```

## Run

```bash
python main.py
```

Default login: **username** `admin`, **password** `admin123`.

## Project Structure

- `main.py` – Application entry point and GUI (Tkinter)
- `database.py` – SQLite schema and CRUD operations
- `expense_tracker.db` – SQLite database (created on first run)
- `requirements.txt` – Python dependencies

## Tech Stack

- **GUI:** Tkinter / ttk
- **Database:** SQLite3
- **Analysis:** Pandas
- **Charts:** Matplotlib (embedded in Tkinter)
# expeneses-tracker
