Welcome to the ExpenseTrackerGroup1 wiki!

The Expense Tracker API is a RESTful API built using ASP.NET Core. It allows users to track their income, expenses, and generate financial insights. The API provides user authentication, budgeting domain logic, and advanced features such as savings goals and expense categorization.

The API adheres to RESTful standards with a clear separation of concerns, leveraging Entity Framework Core for database integration and persistence.

## Objectives and Deliverables

### Objectives:
- Develop a secure and user-friendly API to manage expenses and income.
- Provide financial insights.
- Implement a robust user authentication system using JWT.

### Deliverables:
- A fully functional REST API for tracking expenses and income.
- User authentication and password reset features.
- Budgeting system with alerts.
- Auto-generated API documentation using Swagger.

## Tools and Technologies

- **C#**: The main programming language used for writing the backend of the application.
- **Dapper**: A lightweight ORM used for efficient data access and querying with SQL, integrated with PostgreSQL.
- **ASP.NET Core**: For building the RESTful API.
- **Entity Framework Core**: For database integration and data persistence.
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
