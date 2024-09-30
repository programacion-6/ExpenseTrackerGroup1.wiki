Welcome to the ExpenseTrackerGroup1 wiki!

The Expense Tracker API is a RESTful API built using ASP.NET Core. It allows users to track their income, expenses, and generate financial insights. The API provides user authentication, budgeting domain logic, and advanced features such as savings goals and expense categorization.

The API adheres to RESTful standards with a clear separation of concerns, leveraging Entity Framework Core for database integration and persistence.

## Objectives and Deliverables

### Objectives
- Develop a secure and user-friendly API to manage expenses and income.
- Provide financial insights.
- Implement a robust user authentication system using JWT.

### Deliverables
- A fully functional REST API for tracking expenses and income.
- User authentication and password reset features.
- Budgeting system with alerts.
- Auto-generated API documentation using Swagger.

## Tools and Technologies

- **C#**: The main programming language used for writing the backend of the application.
- **Dapper**: A lightweight ORM used for efficient data access and querying with SQL, integrated with PostgreSQL.
- **ASP.NET Core**: For building the RESTful API.
- **JWT Authentication**: To manage user authentication securely.
- **Swagger**: For auto-generating API documentation.
- **PostgreSQL**: For storing users, expenses, and incomes.
- **Docker**: For setting up and managing the PostgreSQL database in a containerized environment.
- **Trello**: Organization table.

## Functional Requirements

### 1. User Management:
- **User Registration**: Users can register an account by providing name, email, and password. Passwords are encrypted.
- **User Login**: Users authenticate via JWT tokens.
- **Password Reset**: Users can reset their password through email.
- **User Profiles**: Users can view and update their profile information.

### 2. Expense and Income Management:
- **CRUD for Expenses**: Users can create, read, update, and delete expenses with fields such as amount, date, and category.
- **CRUD for Income**: Similar to expenses, users can log income with details like amount and date.

### 3. Domain Logic Features:
- **Savings Goal**: Users can set and track savings goals.
- **Recurring Expenses**: Users can log recurring expenses like rent or subscriptions.
- **Expense Insights**: Provide insights into user spending patterns.

## Api Endpoints
### 1. User Endpoints
1. POST /api/auth/register
  * Registers a new user.
  * Request body: { "name": "string", "email": "string", "password": "string" }
2. POST /api/auth/login
  * Authenticates a user and returns a JWT token.
  * Request body: { "email": "string", "password": "string" 
3. POST /api/auth/password-reset
  * Sends an email to reset the user's password.
  * Request body: { "email": "string" }
### Expense Endpoints
1. POST /api/expenses
  * Creates a new expense.
  * Request body: { "amount": 100.0, "description": "string", "category": "string", "date": "yyyy-mm-dd" }
2. GET /api/expenses
  * Retrieves all expenses for the user with optional filtering (by date, category).
  * Query params: ?startDate=yyyy-mm-dd&endDate=yyyy-mm-dd&category=string
3. GET /api/expenses/{id}
  * Retrieves a single expense by its ID.
4. DELETE /api/expenses/{id}
  * Deletes an expense.
## Income Endpoints
1. POST /api/income
  * Logs new income.
  * Request body: { "amount": 1000.0, "source": "string", "date": "yyyy-mm-dd" }
2. GET /api/income
  * Retrieves all incomes for the user.
3. GET /api/income/{id}
  * Retrieves a single income record by ID.
4. DELETE /api/income/{id}
  * Deletes an income record.
## Budget & Insights Endpoints
1. POST /api/budget
  * Set a monthly budget.
  * Request body: { "budgetAmount": 1000.0, "month": "yyyy-mm" }
2. GET /api/budget
  * Get the current month's budget and track expenses against it.
3. GET /api/summary/monthly
  * Get a monthly summary of income and expenses.
4. POST /api/goals
  * Create a savings goal.
  * Request body: { "goalAmount": 5000.0, "deadline": "yyyy-mm-dd" }
5. GET /api/goals
  * Retrieve savings goals and track progress.