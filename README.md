# Full Stack Expense Tracker

A full-stack expense tracking application with user authentication, expense management, and data visualization features.

## Features

- **User Authentication**: Sign up and login with JWT-based authentication
- **Expense Management**: 
  - Add expenses with category, amount, and optional comments
  - View all expenses in a sorted table (latest first)
  - Edit existing expenses
  - Delete expenses
- **Data Visualization**: Pie chart showing category-wise expense distribution

## Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password hashing

### Frontend
- React 18
- Vite
- React Router
- Tailwind CSS
- Recharts for data visualization
- Axios for API calls

## Project Structure

```
backend/
├── models/
│   ├── User.js
│   └── Expense.js
├── routes/
│   ├── auth.js
│   └── expenses.js
├── middleware/
│   └── auth.js
├── .env
├── server.js
└── package.json

frontend/
├── src/
│   ├── components/
│   │   ├── ExpenseForm.jsx
│   │   ├── ExpenseTable.jsx
│   │   ├── Layout.jsx
│   │   └── PrivateRoute.jsx
│   ├── context/
│   │   └── AuthContext.jsx
│   ├── pages/
│   │   ├── Login.jsx
│   │   ├── SignUp.jsx
│   │   ├── Expenses.jsx
│   │   └── Statistics.jsx
│   ├── utils/
│   │   └── api.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
└── package.json
```

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas)

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory (or update the existing one):
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/expense-tracker
JWT_SECRET=your-secret-key-change-this-in-production
NODE_ENV=development
```

4. Make sure MongoDB is running on your system.

5. Start the backend server:
```bash
npm start
```
Or for development with auto-reload:
```bash
npm run dev
```

The backend server will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Create a new user account
- `POST /api/auth/login` - Login user

### Expenses
- `GET /api/expenses` - Get all expenses for authenticated user
- `GET /api/expenses/:id` - Get a specific expense
- `POST /api/expenses` - Create a new expense
- `PUT /api/expenses/:id` - Update an expense
- `DELETE /api/expenses/:id` - Delete an expense
- `GET /api/expenses/stats/categories` - Get category-wise expense statistics

## Usage

1. **Sign Up**: Create a new account with username, email, and password
2. **Login**: Sign in with your email and password
3. **Add Expense**: Click "Add Expense" button to add a new expense
4. **View Expenses**: All expenses are displayed in a table sorted by latest first
5. **Edit Expense**: Click "Edit" button on any expense to modify it
6. **Delete Expense**: Click "Delete" button to remove an expense
7. **View Statistics**: Click "View Statistics" to see the pie chart of category-wise expenses

## Troubleshooting

### Authentication Errors (400/500)

If you're getting `400 Bad Request` or `500 Internal Server Error` when trying to sign up or login:

1. **Check if the backend server is running:**
   - Make sure you've started the backend server with `npm start` or `npm run dev` in the `backend` directory
   - The server should be running on `http://localhost:5000`
   - Check the console for any error messages

2. **Verify MongoDB is running:**
   - Make sure MongoDB is installed and running on your system
   - For local MongoDB: `mongod` should be running
   - Check the backend console for MongoDB connection errors
   - You can test the connection by visiting `http://localhost:5000/api/health`

3. **Check your `.env` file:**
   - Make sure you have a `.env` file in the `backend` directory
   - The file must contain:
     ```
     PORT=5000
     MONGODB_URI=mongodb://localhost:27017/expense-tracker
     JWT_SECRET=your-secret-key-change-this-in-production
     NODE_ENV=development
     ```
   - **Important**: `JWT_SECRET` must be set, otherwise the server will exit with an error
   - If you don't have a `.env` file, create one with the above content

4. **Check browser console:**
   - Open browser DevTools (F12) and check the Console tab
   - Look for network errors or CORS issues
   - Check if the error message gives you more details

5. **Verify frontend proxy:**
   - The frontend is configured to proxy API requests to `http://localhost:5000`
   - Make sure the backend is running on port 5000
   - If you changed the backend port, update `vite.config.js` proxy settings

### Common Error Messages

- **"Cannot connect to server"**: Backend server is not running or not accessible
- **"JWT_SECRET not set"**: Missing or incorrect `.env` file in backend directory
- **"MongoDB connection error"**: MongoDB is not running or connection string is incorrect
- **"User already exists"**: Email or username is already registered
- **"Invalid credentials"**: Wrong email or password

## Notes

- All expense routes require authentication (JWT token)
- The JWT token is stored in localStorage
- Passwords are hashed using bcryptjs
- Expenses are sorted by creation date (newest first)
- The pie chart shows the distribution of expenses by category

# task
