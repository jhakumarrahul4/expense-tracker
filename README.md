# 💰 Expense Tracker

A full-stack web application to manage and track your expenses with AI insights, budgeting, and analytics.

## ✨ Features

- 🔐 User Authentication (Register/Login)
- 💸 Add, Edit, Delete Expenses
- 🔍 Filter & Search Expenses
- 📊 Dashboard with Charts
- 💰 Budget Management
- 📈 Monthly & Yearly Reports
- 📥 Export Expenses to CSV
- 🤖 AI Category Suggestions & Insights
- 🌙 Dark Mode Support
- 📱 Fully Responsive Design

## 🛠️ Tech Stack

**Frontend:**
- HTML5, CSS3, Vanilla JavaScript
- Chart.js for visualizations

**Backend:**
- Node.js, Express.js
- MongoDB, Mongoose
- JWT Authentication

## 🚀 Quick Start

### Prerequisites
- Node.js v14+
- MongoDB Atlas account
- OpenRouter API key

### Backend Setup
```bash
cd backend
npm install
# Create .env file with:
MONGODB_URI=your_mongodb_url
PORT=5000
JWT_SECRET=your_secret_key
OPENROUTER_API_KEY=your_api_key
FRONTEND_URL=http://localhost:3000

npm run dev
