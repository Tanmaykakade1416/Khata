# 💰 Khata: Personal Finance Manager

A full-stack web app for tracking income and expenses, with spending analytics and two AI-assisted features for faster entry.

**Live demo:** https://khata-iota.vercel.app
> The backend runs on a free tier, so the first load can take 30-50 seconds while it wakes up.

## Features
- JWT authentication: register and login, passwords hashed with bcrypt
- Each user can only access their own transactions (protected routes, ownership checks on update and delete)
- Add, edit, and delete income and expense transactions
- Dashboard with total income, total expenses, and net balance
- Analytics charts: spending by category and monthly income vs expenses (last 6 months)
- **Auto-categorization:** leave the category blank and the Groq LLM picks one from the description
- **Quick Add:** type something like "spent 200 on lunch yesterday" and the form is pre-filled for you to review before saving
- Responsive layout for mobile and desktop

## Tech stack
- **Frontend:** React, Tailwind CSS, Recharts, Axios
- **Backend:** Node.js, Express, Mongoose, express-validator
- **Database:** MongoDB Atlas
- **Auth:** JWT, bcryptjs
- **AI:** Groq API
- **Deployment:** Vercel (frontend), Render (backend)

## API endpoints
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/register` | No | Create an account |
| POST | `/api/auth/login` | No | Log in, returns a JWT |
| GET | `/api/transactions` | Yes | List the user's transactions |
| POST | `/api/transactions` | Yes | Create a transaction |
| PUT | `/api/transactions/:id` | Yes | Update a transaction |
| DELETE | `/api/transactions/:id` | Yes | Delete a transaction |
| GET | `/api/transactions/summary` | Yes | Total income, expenses, balance |
| POST | `/api/transactions/parse` | Yes | Parse a sentence into transaction fields |

## Run locally
You need Node.js and npm, a MongoDB connection string (for example from MongoDB Atlas), and a Groq API key.

```bash
git clone https://github.com/Tanmaykakade1416/Khata.git
cd Khata

# install dependencies
npm install
npm install --prefix backend
npm install --prefix frontend

# create backend/.env (copy backend/.env.example and fill in your values)

# start backend and frontend together
npm run dev
```
The frontend runs on http://localhost:3000 and the backend on http://localhost:5000.

### Environment variables (`backend/.env`)
| Variable | Purpose |
|---|---|
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign JWTs |
| `GROQ_API_KEY` | Groq API key for the AI features |
| `PORT` | Backend port (default 5000) |
| `CLIENT_URL` | Frontend URL allowed by CORS (default http://localhost:3000) |

The frontend reads an optional `REACT_APP_API_URL` (default `http://localhost:5000/api`).

## Planned improvements
- Compute the summary with a MongoDB aggregation instead of in application code
- Rate limiting on login
- Pagination and a date-range filter for transactions
- Automatic logout when the token expires

## Author
Tanmay Kakade


⭐ **Star this repo if you like it!**
