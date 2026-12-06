# Spending Analyzer – Personal Finance Management Database System

A database-driven personal finance management system developed using **Oracle SQL and Oracle APEX**

## Project Overview

Spending Analyzer is a database system designed to help users organize and manage their personal finances in one place. The system stores income, expenses, savings, financial goals, goal contributions, monthly budgets, and purchase evaluations. It also captures spending behaviour, including purchase necessity, frequency, and intention, allowing users to better understand their financial habits.

The database is designed using an ER model and normalized to **Third Normal Form (3NF)**. An Oracle APEX web application provides an interface for managing the database records.

## Features

- **Income Management:** Record income sources, amounts, dates, and categories.
- **Expense Tracking:** Record expenses with categories, frequency, necessity, purchase intention, and recurring status.
- **Savings Management:** Track deposits and withdrawals.
- **Financial Goals:** Set savings targets and monitor progress.
- **Goal Contributions:** Record individual contributions toward financial goals.
- **Monthly Budgeting:** Set budgets for individual expense categories.
- **Purchase Evaluation:** Evaluate potential purchases and receive affordability recommendations.
- **Spending Analysis:** Analyze daily, weekly, monthly, and yearly expenses.
- **Recurring and Avoidable Spending:** Identify frequently purchased and potentially avoidable items.
- **Financial Sustainability:** Evaluate monthly financial sustainability based on income, expenses, and savings.

## Technologies Used

| Technology | Purpose |
|---|---|
| Oracle Database | Relational database management |
| Oracle SQL | Database creation, queries, procedures, and triggers |
| Oracle APEX | Browser-based application interface |
| GitHub | Version control and project sharing |
| draw.io | ER diagram design |
| LaTeX / Overleaf | Project report preparation |

## Database Structure

The database consists of nine main tables:

| Table | Description |
|---|---|
| APP_USERS | Stores registered user information |
| CATEGORIES | Stores income and expense categories |
| INCOME | Records users' income transactions |
| EXPENSE | Stores individual expense records |
| SAVINGS | Records savings transactions |
| FINANCIAL_GOALS | Stores financial goals and targets |
| GOAL_CONTRIBUTIONS | Tracks contributions toward financial goals |
| BUDGETS | Stores monthly category budgets |
| PURCHASE_EVALUATIONS | Stores purchase evaluations and recommendations |

### Database Design

- Designed using an Entity-Relationship (ER) model.
- Implemented using primary keys and foreign keys.
- Uses `NOT NULL`, `UNIQUE`, and `CHECK` constraints.
- Normalized to Third Normal Form (3NF).
- Supports multiple registered users and shared default categories.

## Additional SQL Features

The project also implements additional database functionality:

- **Views:**
  - `V_PERIOD_EXPENSE` – Summarizes expenses across different time periods.
  - `V_RECURRING_AVOIDABLE` – Identifies recurring and potentially avoidable purchases.
  - `V_FINANCIAL_SUSTAINABILITY` – Evaluates monthly financial sustainability.

- **Stored Procedure:**
  - `EVALUATE_PURCHASE` – Calculates available budget and generates a purchase recommendation.

- **Trigger:**
  - `TRG_CHECK_EXPENSE_CATEGORY` – Validates expense categories before inserting or updating expense records.

- **Index:**
  - `IDX_CONTRIBUTION_GOAL` – Improves lookup performance for goal contributions.

## Installation and Setup

The project uses Oracle Database through Oracle APEX, so a local database installation is not required if you already have an Oracle APEX workspace.

### Prerequisites

- An Oracle APEX account and workspace.
- Access to SQL Workshop.
- The SQL scripts available in this repository.

### Step 1: Open Oracle APEX

1. Log in to your Oracle APEX workspace.
2. Navigate to **SQL Workshop**.
3. Open **SQL Scripts** or **SQL Commands**.

### Step 2: Create the Database

Run the main database creation script first:

```sql
spending_analyzer_full.sql
```

This creates the database tables, constraints, and initial database objects.

### Step 3: Run Additional SQL Features

Execute the following script after creating the original database:

```sql
spending_analyzer_additions.sql
```

This adds additional views, a trigger, an updated purchase evaluation procedure, and an index.

### Step 4: Insert Sample Data

Execute the sample data script:

```sql
sample_data.sql
```

This inserts demonstration records for testing the database functionality.

**Important:** Run the scripts in the specified order. The sample data script should only be executed once on a fresh database setup.

### Step 5: Create the Oracle APEX Application

1. Navigate to **App Builder**.
2. Create a new application.
3. Add the database tables as application pages.
4. Configure interactive reports and forms.
5. Run the application to manage the database records through the browser.

## Testing

```sql
https://oracleapex.com/ords/r/spending_analyzer/spending-analyzer-setup/login?session=111086796091942
```
Username: ZIN
Password: 2025-3-60-125Fzt

The database was tested using sample records and application operations.

The following functionalities were validated:

- Inserting and displaying expense records.
- Updating financial goal progress through contributions.
- Ensuring contributions are associated with the correct financial goals.
- Evaluating purchase affordability.
- Validating database relationships and constraints.

The project includes sample financial records for demonstration and testing purposes.

## Limitations

Some features are not yet implemented:

- No advanced analytical dashboard or charts.
- No row-level security restricting users to their own records.
- Only a single currency is supported.
- Recurring expenses must be entered manually.
- Savings transactions and goal contributions are not automatically linked.
- Purchase recommendations use rule-based calculations rather than financial forecasting.

## Future Improvements

- Interactive financial dashboards with charts and visual reports.
- Individual user authentication and row-level security.
- Automatic recurring expense generation.
- Budget alerts and notifications.
- Integration between savings and financial goals.
- Multiple currency support.
- Bank statement import functionality.
- Goal-completion forecasting.
