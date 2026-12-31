<h1 align="center">💸 AI Expense Tracker</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot-4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/React-Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/Gemini_API-AI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
</p>

<p align="center">
  A secure, full-stack expense tracker that uses <b>Google Gemini</b> to categorize your spending and explain where your money went.
</p>

---

## 📑 Table of Contents
- [Why This Exists](#-why-this-exists)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Core Features](#-core-features)
- [How the AI Works](#-how-the-ai-works)
- [Screenshots](#-screenshots)
- [API Reference](#-api-reference)
- [Running Locally](#-running-locally)
- [Engineering Decisions](#-engineering-decisions)
- [Roadmap](#-roadmap)
- [Author](#-author)

---

## 💡 Why This Exists

Most expense trackers are plain CRUD apps: you type everything in by hand and stare at a list of numbers. I wanted to build one that does more of the thinking:

- **Typing "Swiggy dinner" should be enough.** The app suggests the category for you.
- **A month of spending should be easy to understand.** The app writes a short, friendly summary with saving tips.
- **Your data should stay yours.** Every request is tied to the logged-in user, so nobody can read another person's expenses.

It also let me practice what backend interviews actually ask about: authentication, authorization, input validation, clean error handling, and calling an external API safely.

---

## 🧩 System Architecture

```mermaid
flowchart LR
    A["React Dashboard<br/>Vite + Axios"] -->|"Bearer JWT"| B["JwtAuthFilter<br/>Spring Security"]
    B --> C["REST Controllers<br/>Users | Expenses | AI"]
    C --> D["Service Layer"]
    D --> E[("MySQL<br/>users + expenses")]
    C --> F["GeminiService"]
    F -->|"prompts"| G["Google Gemini API"]
```

<details>
<summary><b>📂 Project structure (click to expand)</b></summary>

```
ai-expense-tracker/
├── backend/expense-tracker-backend/
│   └── src/main/java/com/monika/expense_tracker_backend/
│       ├── config/        # SecurityConfig, JwtAuthFilter, CORS
│       ├── controller/    # User, Expense, AI controllers
│       ├── dto/           # Request / response objects with validation
│       ├── exception/     # Global exception handler
│       ├── model/         # User, Expense, Category
│       ├── repository/    # Spring Data JPA repositories
│       ├── service/       # Business logic + GeminiService
│       └── util/          # JwtUtil, constants
├── frontend/              # React (Vite) dashboard
└── docs/                  # Screenshots
```
</details>

---

## 🧰 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Backend | Java 21, Spring Boot 4 | REST API and dependency injection |
| Security | Spring Security, JWT (jjwt), BCrypt | Stateless authentication and password hashing |
| Database | MySQL 8, Spring Data JPA | Relational storage for users and expenses |
| AI | Google Gemini API | Category suggestions and monthly spending insights |
| Frontend | React (Vite), Axios | Dashboard UI and API calls with JWT attached |
| Charts | Recharts | Spending-by-category pie chart |

---

## 🔥 Core Features

- **JWT authentication:** signup and login, BCrypt-hashed passwords, stateless sessions.
- **Per-user data isolation:** the owner of every expense comes from the token, never from the request.
- **Full expense management:** add, edit and delete expenses with server-side validation.
- **✨ AI category suggestion:** Gemini picks a category from the title and note you typed.
- **✨ AI monthly summary:** a short written analysis of the month with practical saving tips.
- **Dashboard:** total spent, expense count, and a category breakdown chart.
- **Clean error responses:** consistent JSON with the right status codes (400, 401, 404, 409, 502).
- **Secrets kept out of Git:** database password, JWT secret and API key live in a git-ignored local profile.

---

## 🧠 How the AI Works

<details>
<summary><b>✨ Category suggestion</b></summary>

1. You type a title like *"Uber to college"* and click **Suggest category**.
2. The backend asks Gemini to answer with exactly one word from a fixed list of categories.
3. The reply is **checked against the `Category` enum**. Anything unexpected falls back to `OTHER`.
4. The dropdown is filled in for you, and you can still change it.
</details>

<details>
<summary><b>📊 Monthly summary</b></summary>

1. The backend loads *your* expenses for the current month.
2. **Java calculates the totals per category**, so the AI never does the math.
3. Only those totals (not your titles or notes) are sent to Gemini with a short prompt.
4. Gemini returns a 4-5 sentence summary and two saving tips.
</details>

---

## 📸 Screenshots

| Login | Dashboard |
|---|---|
| <img src="docs/login.png" width="400" alt="Login page" /> | <img src="docs/dashboard.png" width="400" alt="Dashboard with chart" /> |

| AI Monthly Insights |
|---|
| <img src="docs/ai-summary.png" width="400" alt="AI summary" /> |

---

## 🔌 API Reference

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/users/register` | Public | Create an account |
| POST | `/api/users/login` | Public | Log in and receive a JWT |
| GET | `/api/expenses` | Bearer token | List your expenses (newest first) |
| POST | `/api/expenses` | Bearer token | Add an expense |
| PUT | `/api/expenses/{id}` | Bearer token | Update one of your expenses |
| DELETE | `/api/expenses/{id}` | Bearer token | Delete one of your expenses |
| POST | `/api/ai/categorize` | Bearer token | AI category for an expense title |
| GET | `/api/ai/summary` | Bearer token | AI summary of this month |
| GET | `/api/health` | Public | Health check |

<details>
<summary><b>📨 Example requests and responses</b></summary>

**Login**
```json
POST /api/users/login
{ "email": "monika@example.com", "password": "yourpassword" }

→ { "token": "eyJhbGciOi...", "email": "monika@example.com" }
```

**Add an expense**
```json
POST /api/expenses
Authorization: Bearer <token>
{ "title": "Uber to college", "amount": 180, "category": "TRAVEL", "date": "2026-10-18", "description": "" }
```

**AI category**
```json
POST /api/ai/categorize
{ "title": "Swiggy dinner" }

→ { "category": "FOOD" }
```

**Error format**
```json
{ "error": "Invalid email or password" }
```

| Status | Meaning |
|---|---|
| 400 | Validation failed (for example, a missing title) |
| 401 | Missing or invalid token, or wrong login |
| 404 | Expense not found, or it belongs to someone else |
| 409 | Email already registered |
| 502 | The AI service returned an error |
</details>

---

## 🚀 Running Locally

**Prerequisites:** Java 21, MySQL 8, Node.js 20+, and a free [Gemini API key](https://aistudio.google.com).

**1. Clone**
```bash
git clone https://github.com/monikasuresh5/ai-expense-tracker.git
cd ai-expense-tracker
```

**2. Create the database**
```sql
CREATE DATABASE expense_tracker_db;
```
Tables are created automatically on first run.

**3. Add your secrets** in `backend/expense-tracker-backend/src/main/resources/application-local.yml` (this file is git-ignored):
```yaml
spring:
  datasource:
    password: "YOUR_MYSQL_PASSWORD"
jwt:
  secret: "ANY_RANDOM_STRING_OF_40_OR_MORE_CHARACTERS"
gemini:
  api-key: "YOUR_GEMINI_API_KEY"
```
The Gemini model name is set in `application.yml` under `gemini.model`.

**4. Start the backend**
```bash
cd backend/expense-tracker-backend
./mvnw spring-boot:run "-Dspring-boot.run.profiles=local"
```

**5. Start the frontend** (in a second terminal)
```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173**, create an account, and start adding expenses.

> The Gemini free tier has rate limits, so if the AI buttons return an error after many clicks, wait a minute and try again.

---

## 🔐 Engineering Decisions

- **The user comes from the JWT, not the URL.** Expenses are always looked up by the token's email, so changing an ID in a request can't expose someone else's data (it returns 404).
- **Same message for bad email and bad password.** This stops attackers from discovering which emails are registered.
- **Minimal data to the AI.** The summary prompt only contains category totals, and AI output is validated against an enum before it's used.
- **Secrets are never committed.** Configuration comes from a git-ignored Spring profile.
- **Consistent errors.** One global exception handler turns every failure into the same JSON shape with the correct HTTP status.

---

## 🧭 Roadmap

- [x] JWT authentication with BCrypt password hashing
- [x] Per-user expense CRUD with validation
- [x] Gemini-powered category suggestion
- [x] AI monthly spending summary
- [x] React dashboard with chart
- [ ] Docker Compose setup for one-command startup
- [ ] Automated tests (unit and integration)
- [ ] Filters, search and pagination
- [ ] Monthly budget limits with alerts
- [ ] Swagger / OpenAPI documentation
- [ ] Deployment

---

## ✨ Author

Built from scratch by **Monika Suresh** ([@monikasuresh5](https://github.com/monikasuresh5)), a B.Tech CSE student focused on backend and Java development.

- GitHub: [github.com/monikasuresh5](https://github.com/monikasuresh5)
- LinkedIn: [Monika Suresh](https://www.linkedin.com/in/monika-suresh-966645315/)

---

## 📄 License

See the [LICENSE](LICENSE) file for details.