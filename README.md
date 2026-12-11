# 🚀 FinTrack - Expense Tracker & Finance Dashboard

A full-stack personal finance application built with the **MERN** stack. FinTrack lets users securely sign up, log income and expenses, and understand their spending through an interactive dashboard with charts. The interface is a responsive, mobile-first React app styled with a custom teal and cream theme.

**Live demo:** https://fin-track-an-expense-tracker-with-d.vercel.app/

---

## 🌟 Key Features

- **Authentication**: Registration and login with JWT (JSON Web Tokens) and bcrypt password hashing. Private pages are guarded by protected routes, and an expired session logs the user out automatically.
- **Transaction Management**: Add, edit and delete income and expense entries with category tagging, plus search and filters by type and category.
- **Analytics Dashboard**: Stat cards for balance, income, expenses and savings, with Recharts visualisations: income vs expenses, spending trends, category breakdowns, savings trend, month-over-month comparison, a budget tracker and a savings goal card.
- **Excel Export**: Download `.xlsx` reports of your transactions with summary statistics.
- **Responsive UI**: Mobile-first layout using CSS Grid and Flexbox. A sidebar on desktop becomes a bottom navigation bar on mobile. Skeleton loaders, fade-in animations and hover/focus transitions keep it feeling smooth.
- **Profile Page**: View and update account details.

---

## 🛠️ Technology Stack

**Frontend**
- **React** (Vite) with React Router
- **HTML5, CSS3 and JavaScript (ES6+)**
- **Tailwind CSS v4** with custom CSS variables for the theme
- **Recharts** for data visualisation
- **Axios** (with request/response interceptors), **react-hot-toast**, **react-icons**

**Backend**
- **Node.js** and **Express.js**
- **MongoDB** and **Mongoose**
- **JWT** (stateless authentication), **bcryptjs** (password hashing)
- **express-validator** (request validation)
- **xlsx** (Excel report generation)

---

## 🚀 Getting Started

Follow these instructions to set up the project locally.

### Prerequisites
- [Node.js](https://nodejs.org/en/) (v16 or higher)
- [MongoDB](https://www.mongodb.com/) (Local installation or MongoDB Atlas cluster)

### 1. Clone the repository

```bash
git clone https://github.com/VedLadvikar/FinTrack---An-Expense-Tracker-with-Dashboard.git
cd FinTrack---An-Expense-Tracker-with-Dashboard
```

### 2. Backend Setup

Open a new terminal window:

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory and add the following variables:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key
CLIENT_URL=http://localhost:5173
```

Start the backend server:
```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal window:

```bash
cd frontend
npm install
```

Create a `.env` file in the `frontend` directory pointing to your API:
```env
VITE_API_URL=http://localhost:5000/api
```

Start the React development server:
```bash
npm run dev
```

The application will now be running at `http://localhost:5173`.

---

## 📁 Project Structure

```text
FinTrack/
├── backend/
│   ├── config/          # DB connection setup
│   ├── controller/      # API Route logic
│   ├── middleware/      # JWT Auth & Error Handling
│   ├── models/          # Mongoose Schemas (User, Transaction)
│   ├── routes/          # Express Routers
│   └── index.js         # Entry point
│
├── frontend/
│   ├── src/
│   │   ├── components/  # Reusable UI (common, dashboard, layout, transactions)
│   │   ├── context/     # Global state (AuthContext)
│   │   ├── pages/       # Route-level components
│   │   ├── services/    # Axios API wrappers
│   │   ├── App.jsx      # Main layout and routing
│   │   └── index.css    # Tailwind entry & custom theme tokens
```

---

## 🔒 Security Practices Implemented
- Passwords are salted and hashed via `bcrypt` before storage.
- JWT verification required for all private API routes via custom Express middleware.
- Mongoose queries explicitly exclude sensitive fields (`.select("-password")`).
- Request validation with `express-validator`, restricted CORS origins and a global error handler.
