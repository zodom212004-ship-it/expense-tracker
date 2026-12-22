# Expense Tracker

A menu-driven expense tracker that saves every expense to a CSV file, shows totals by category and by month, and imports a messy file while reporting every row it skips and why.

**Built for:** Workora Python Development, Task 2 (Expense Tracker with CSV Files)

![The tool running in a terminal](screenshot.png)

## What it does

- Adds an expense (date, category, amount, note) and saves it to expenses.csv with the csv module
- Loads the file at start-up, so earlier expenses are kept
- Shows totals by category and by month, with each one's share
- Reads amounts such as Rs 1,580 and dates in three formats
- Fixes misspelt categories such as Fod and Travl
- Imports a messy file, skips bad rows and copies, and reports how many were skipped and why

## Run it

1. Install Python 3.10 or newer.
2. Import the practice file: `python tracker.py --import data/python_expenses_messy_v1.csv`.
3. See the totals: `python tracker.py --totals`.
4. Use the menu to add your own expenses: `python tracker.py`.
5. Run the checks: `python check.py`.

## How I checked it

- `python check.py` runs the checks that came with the task. All 15 pass.
- I added an expense from the menu, closed the program and opened it again to see that the expense was saved.
- I typed a date that does not exist (31/02/2026), a category that is not in the list (Pets) and a word as the amount (abc). Each one showed an error message and asked again.

## Screenshots

![The menu](screenshot-menu.png)
*The menu of the expense tracker.*

![The totals](screenshot.png)
*Spending totals by category and by month.*

## Sample data

expenses.csv holds the expenses imported from the made-up practice file and the ones I added. The import kept 217 of the 237 rows and skipped 20: 11 with a blank amount, 5 with an amount of N/A, and 4 copies of earlier rows.

## What this project taught me

I learned how to save data in a CSV file with the csv module and how to use dictionaries to add up totals by category and by month. The hardest part was cleaning the messy file: amounts like "Rs 1,580", dates in three formats and copies of the same row had to be handled before the totals came out right. Next, I would like to add a way to edit or delete an expense and a monthly budget that warns me when I spend too much.
