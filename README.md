# Expense Tracker

A simple Python-based expense tracking project that allows users to add expenses, view saved records, and track totals using a CSV file.

## Features

- Add a new expense with:
  - date
  - category
  - amount
  - optional note
- Validate required fields before saving
- Store records in `expenses.csv`
- View saved expenses from the CSV file
- Calculate total spending
- View spending totals by category

## Files

- `ExpenseTracker_Day4.ipynb` - notebook containing the expense tracker logic
- `expenses.csv` - file used to store all expense entries
- `README.md` - project documentation

## Requirements

- Python 3.8+
- Jupyter Notebook or VS Code notebook support
- No external libraries required

## How to Run

1. Open `ExpenseTracker_Day4.ipynb` in Jupyter or VS Code.
2. Run the notebook cells.
3. Use the menu options:
   - `1` to enter an expense
   - `2` to view expenses
   - `q` to quit

## Example Menu

```python
Menu
1. Enter expense
2. View expenses
q. Quit
```

## CSV Format

Each expense is stored as a row in the CSV file like this:

```csv
date,category,amount,note
2026-08-12,Food,250,Lunch with team
```

## Validation Rules

- Date, category, and amount are required.
- Empty values are rejected and the user is asked to enter them again.
- Note is optional.

## Future Improvements

- Add search by date or category
- Add monthly report summaries
- Add delete or edit options
- Add data persistence improvements and error handling
