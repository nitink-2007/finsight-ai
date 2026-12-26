# FinSight AI

Full-stack financial analytics dashboard built with React 18, Node.js/Express, MongoDB, and Groq (`llama-3.3-70b-versatile`) for transaction tracking, rule-based fraud risk scoring, revenue analytics, and conversational AI financial insights.

## Features

- **Live KPI Overview**: Monthly revenue, month-over-month deltas, transaction count, flagged count, and average portfolio risk score computed from MongoDB records.
- **Revenue Analytics & Trends**: 10-month revenue history comparing actual revenue against forecast and target benchmarks, with area, line, and bar visualizations.
- **Transaction Management & Risk Scoring**: Paginated and filterable transaction ledger (`all`, `flagged`, `credit`, `debit`) with automated rule-based risk scoring (`0–100`) and anomaly flagging on creation.
- **Fraud & Anomaly Breakdown**: Monthly comparison of normal vs. flagged transactions and low/medium/high risk score distribution.
- **Conversational AI Financial Analyst**: Natural-language Q&A backed by Groq's `llama-3.3-70b-versatile` model with live transaction summaries, category totals, flagged transactions, and multi-turn conversation context.
- **Authentication**: JWT-based local registration and login (`bcryptjs` password hashing) plus optional Google OAuth 2.0 SSO via Passport.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, React Router v6, Recharts, Axios |
| Backend | Node.js, Express, Mongoose, Passport (Local & Google OAuth 2.0), JWT, bcryptjs |
| Database | MongoDB |
| AI | Groq Chat Completions API (`llama-3.3-70b-versatile`) |

## Project Structure

```text
finsight-ai/
├── backend/
│   ├── config/          # MongoDB connection & Passport auth strategies
│   ├── middleware/      # JWT verification & role authorization
│   ├── models/          # User & Transaction Mongoose schemas
│   ├── routes/          # Auth, dashboard, transactions & AI endpoints
│   ├── seeders/         # Sample transaction & demo user seed script
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── public/          # HTML entry point & SVG favicon
│   ├── src/
│   │   ├── components/  # PrivateRoute guard
│   │   ├── context/     # AuthContext provider
│   │   ├── pages/       # Login, Dashboard, AuthCallback
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
├── .gitignore
├── env.example
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB instance or MongoDB Atlas cluster
- Groq API key ([console.groq.com](https://console.groq.com))
- *(Optional)* Google OAuth 2.0 client credentials for Google sign-in

### 1. Configure Environment Variables

Copy `env.example` to `backend/.env` and fill in your credentials:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://USERNAME:PASSWORD@cluster0.xxxxx.mongodb.net/finsight?retryWrites=true&w=majority
JWT_SECRET=your_jwt_secret
JWT_EXPIRE=7d
GROQ_API_KEY=your_groq_api_key
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=http://localhost:5000/api/auth/google/callback
FRONTEND_URL=http://localhost:3000
SESSION_SECRET=your_session_secret
```

> Keep `backend/.env` out of version control (`.gitignore` excludes all `.env` files). If you create a `frontend/.env`, avoid setting `PORT=5000` so the React dev server stays on port `3000` while proxying API requests to port `5000`.

### 2. Backend Setup & Seed Data

```bash
cd backend
npm install
npm run seed
npm run dev
```

`npm run seed` populates sample transactions and creates a local demo account:

- **Email**: `demo@finsight.ai`
- **Password**: `password123`

### 3. Frontend Setup

```bash
cd frontend
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser and sign in with the demo account or register a new user.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Service health check |
| `POST` | `/api/auth/register` | Register a local account and issue JWT |
| `POST` | `/api/auth/login` | Authenticate with email/password |
| `GET` | `/api/auth/google` | Initiate Google OAuth 2.0 flow |
| `GET` | `/api/auth/google/callback` | Google OAuth callback returning JWT |
| `GET` | `/api/auth/me` | Fetch authenticated user profile |
| `POST` | `/api/auth/logout` | Logout endpoint |
| `GET` | `/api/dashboard/kpis` | Summary KPI metrics |
| `GET` | `/api/dashboard/revenue` | 10-month revenue, forecast & target series |
| `GET` | `/api/dashboard/anomalies` | Monthly normal vs. flagged counts |
| `GET` | `/api/transactions` | List transactions (`page`, `limit`, `flagged`, `category`, `status`) |
| `POST` | `/api/transactions` | Create transaction with rule-based risk scoring |
| `GET` | `/api/transactions/:id` | Fetch single transaction |
| `DELETE` | `/api/transactions/:id` | Delete transaction |
| `POST` | `/api/ai/analyze` | Query Groq AI analyst with live database context |

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
