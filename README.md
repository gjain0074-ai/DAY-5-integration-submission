Personal Resource/Expense Tracker Backend API (Day 5 Submission)

This project is a backend API based on Node.js, Express, and MongoDB for the Day 5 submission. It includes strong user authentication using JSON Web Tokens (JWT) and CRUD (Create, Read, Update, Delete) capabilities for all resources (Expense/Income).

💡 My Chosen Final Project Idea (Future Scope)

This backend will be used in the future for a "Smart Budget and Expense Planner" web application (such as 'Kharcha Control' or 'Money Manager').

Goal:

To allow users to track their income (Income) and expenses (Expense).

To set a monthly budget and track which categories a user is exceeding the budget.

Providing visualization (Graphs/Charts) of expenses at the end of the month.

Only the logged-in user can view and modify their data.

🛠️ List of API Endpoints

All endpoints start with http://localhost:5000 or the deployment URL.

API Endpoint

Method

Description

Authentication

/api/auth/register

POST

Create a new user account.

Public

/api/auth/login

POST

Log in and get a JWT token.

Public

/api/resources

POST

Save the new Expense/Income record to the database.

Bearer Token

/api/resources

GET

Get all resources (Expenses/Incomes) for the logged-in user.

Bearer Token

/api/resources/:id

PUT

Update a specific resource record.

Bearer Token

/api/resources/:id

DELETE

Delete a specific resource record.

Bearer Token

🚀 Local Setup and Running

Run the project on the local machine by following these steps:

Install Dependencies:

npm install

Environment Variables:
Create a .env file in the project's root folder and add the required variables (such as MONGO_URI, JWT_SECRET, PORT).

Start the server:

node server.js

Or if using NodeMon:

npm run dev

The server will be running on http://localhost:5000.