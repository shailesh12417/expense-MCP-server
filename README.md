# 💸 ExpenseTracker MCP Server

A lightweight, async expense tracking server built with [FastMCP](https://github.com/jlowin/fastmcp) and SQLite. Exposes tools for adding, listing, updating, deleting, and analyzing personal expenses — all accessible via the Model Context Protocol (MCP).

---

## 📁 Project Structure

```
.
├── server.py           # Main MCP server — all tools and resources
├── expenses.db         # SQLite database (auto-created on first run)
├── categories.json     # Optional custom categories file
└── README.md
```

---

## ⚙️ Requirements

- Python 3.9+
- [fastmcp](https://pypi.org/project/fastmcp/)
- [aiosqlite](https://pypi.org/project/aiosqlite/)

Install dependencies:

```bash
pip install fastmcp aiosqlite
```

---

## 🚀 Running the Server

```bash
python server.py
```

The server initializes the SQLite database automatically on first run and starts listening for MCP connections.

---

## 🗄️ Database Schema

The `expenses` table stores all records:

| Column | Type | Description |
|---|---|---|
| `id` | INTEGER | Auto-incremented primary key |
| `date` | TEXT | Date of the expense (e.g. `2024-03-15`) |
| `amount` | REAL | Expense amount |
| `category` | TEXT | Expense category |
| `subcategory` | TEXT | Optional subcategory |
| `note` | TEXT | Optional note or description |
| `payment_method` | TEXT | Payment method (default: `cash`) |
| `created_at` | TEXT | Auto-set timestamp on creation |
| `updated_at` | TEXT | Timestamp of last update |
| `is_deleted` | INTEGER | Soft delete flag (0 = active, 1 = deleted) |

---

## 🛠️ Available Tools

### `add_expense`
Add a new expense record.

| Parameter | Required | Description |
|---|---|---|
| `date` | ✅ | Date string (e.g. `2024-03-15`) |
| `amount` | ✅ | Expense amount (float) |
| `category` | ✅ | Category name |
| `subcategory` | ❌ | Optional subcategory |
| `note` | ❌ | Optional note |
| `payment_method` | ❌ | Defaults to `cash` |

**Returns:** `{ "status": "success", "id": <new_id> }`

---

### `list_expenses`
Retrieve all non-deleted expenses within a date range, ordered by most recent.

| Parameter | Required | Description |
|---|---|---|
| `start_date` | ✅ | Start of date range |
| `end_date` | ✅ | End of date range |

**Returns:** Array of expense objects.

---

### `update_expense`
Update one or more fields of an existing expense by ID.

| Parameter | Required | Description |
|---|---|---|
| `expense_id` | ✅ | ID of the expense to update |
| `amount` | ❌ | New amount |
| `category` | ❌ | New category |
| `subcategory` | ❌ | New subcategory |
| `note` | ❌ | New note |
| `payment_method` | ❌ | New payment method |

**Returns:** `{ "status": "success", "message": "Expense updated" }`

---

### `delete_expense`
Soft-delete an expense by ID (sets `is_deleted = 1`; data is preserved in the DB).

| Parameter | Required | Description |
|---|---|---|
| `expense_id` | ✅ | ID of the expense to delete |

**Returns:** `{ "status": "success", "message": "Expense deleted" }`

---

### `total_expense`
Get the sum of all expenses within a date range.

| Parameter | Required | Description |
|---|---|---|
| `start_date` | ✅ | Start of date range |
| `end_date` | ✅ | End of date range |

**Returns:** `{ "status": "success", "total": <float> }`

---

### `summarize`
Summarize expenses grouped by category, with totals and counts, for a given date range.

| Parameter | Required | Description |
|---|---|---|
| `start_date` | ✅ | Start of date range |
| `end_date` | ✅ | End of date range |
| `category` | ❌ | Filter to a specific category |

**Returns:** Array of `{ category, total_amount, count }` objects, sorted by amount descending.

---

### `category_breakdown`
Get the amount and percentage share of spending per category.

| Parameter | Required | Description |
|---|---|---|
| `start_date` | ✅ | Start of date range |
| `end_date` | ✅ | End of date range |

**Returns:** Array of `{ category, amount, percentage }` objects.

---

### `search_expenses`
Full-text search across `note` and `category` fields.

| Parameter | Required | Description |
|---|---|---|
| `keyword` | ✅ | Search term |

**Returns:** Array of matching expense objects.

---

### `check_budget`
Compare total spending against a budget limit for a given period.

| Parameter | Required | Description |
|---|---|---|
| `limit` | ✅ | Budget ceiling (float) |
| `start_date` | ✅ | Start of date range |
| `end_date` | ✅ | End of date range |

**Returns:**
```json
{
  "status": "success",
  "total_spent": 1500.0,
  "budget": 2000.0,
  "result": "within_budget"
}
```
`result` is either `"within_budget"` or `"exceeded"`.

---

## 📦 Resources

### `expense:///categories`
Returns a JSON list of available expense categories.

- If `categories.json` exists in the project directory, its contents are returned.
- Otherwise, the following defaults are used:

```
Food & Dining, Transportation, Shopping, Entertainment,
Bills & Utilities, Healthcare, Travel, Education, Business, Other
```

To customize categories, create a `categories.json` file:

```json
{
  "categories": [
    "Food & Dining",
    "Rent",
    "Subscriptions",
    "Freelance Expenses"
  ]
}
```

---

## 📝 Notes

- All deletes are **soft deletes** — records are flagged with `is_deleted = 1` and excluded from queries, but never removed from the database.
- Dates should be passed as strings in `YYYY-MM-DD` format.
- The database uses WAL (Write-Ahead Logging) mode for better concurrent read/write performance.
- An index on the `date` column ensures efficient date-range queries.

---

## 📄 License

MIT License. Feel free to use and extend.
