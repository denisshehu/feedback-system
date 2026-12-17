# Feedback System

[![Project Status: Inactive – The project has reached a stable, usable state but is no longer being actively developed; support/maintenance will be provided as time allows.](https://www.repostatus.org/badges/latest/inactive.svg)](https://www.repostatus.org/#inactive)

A web app where customers rate the services they use and admins follow the results on a dashboard.

Customers create an account, pick a service and leave a rating from one to five stars with a comment. They see their own feedback as a list, newest first, and can edit or delete it at any time. Admins sign in to a dashboard instead: it ranks the five highest-rated services and charts the average rating of every service and the number of submissions per day. It also exports all feedback as a CSV file. The dashboard reads from an analytics document that a nightly ETL job rebuilds, so opening it never recalculates anything.

I built it as the coding challenge for an internship application. It uses React, Express, MongoDB (through Mongoose) and Chart.js, with JWT authentication and separate customer and admin roles.

<p align="center">
  <img src="docs/screenshots/admin-dashboard.png" alt="Admin dashboard with the top five services, a bar chart of average ratings and a line chart of daily submissions" width="800">
</p>

## Table of Contents

- [Install](#install)
- [Usage](#usage)
- [Configuration](#configuration)
- [How it works](#how-it-works)
- [API](#api)
- [Contributing](#contributing)
- [License](#license)

## Install

### Dependencies

- [Node.js](https://nodejs.org/) 20 or later, with npm. React Router 7 doesn't support older versions.
- [Docker](https://www.docker.com/) with Docker Compose, to run MongoDB 7. A local [MongoDB](https://www.mongodb.com/try/download/community) installation or a [MongoDB Atlas](https://www.mongodb.com/atlas) cluster works too: skip step 2 and set `MONGO_URI` in step 3 to its connection string.

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/denisshehu/feedback-system.git
   cd feedback-system
   ```

2. Start MongoDB, with Docker running:

   ```bash
   docker compose up -d
   ```

   The data is kept in a Docker volume, so it survives restarts of the container.

3. Configure the backend and install its dependencies:

   ```bash
   cd backend
   cp .env.example .env
   npm install
   ```

   Change `SECRET` in `.env` to a long random string before using the app anywhere but your own machine.

4. Fill the database with demo data:

   ```bash
   npm run seed
   ```

   The script deletes everything in the database first, then creates the demo users, eight services, around 90 random feedback entries spread over the last three weeks and the initial analytics.

5. Configure the frontend and install its dependencies:

   ```bash
   cd ../frontend
   cp .env.example .env
   npm install
   ```

## Usage

Start the backend and the frontend, each in its own terminal opened at the repository root:

```bash
cd backend
npm start
```

```bash
cd frontend
npm start
```

The backend prints `The server is connected to the database, and listening on port 4000.` and the frontend opens <http://localhost:3000> in your browser. Sign in with one of the demo accounts:

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@demo.com` | `Admin123!` |
| Customer | `customer@demo.com` | `Customer123!` |

The seed script also creates five more customers (`ana@demo.com`, `ben@demo.com`, `clara@demo.com`, `david@demo.com` and `elena@demo.com`) with the password `Customer123!`; they wrote the rest of the demo feedback. New accounts created on the sign-up page are always customers, and their passwords need at least eight characters with an uppercase letter, a lowercase letter, a number and a symbol. Admin accounts come only from the seed script.

A session lasts one hour. After that, or after running the seed script again, sign out and sign in again.

The dashboard shows the analytics from the last run of the nightly ETL job, so new or changed feedback appears there after the next scheduled run (02:00 by default) or after the backend restarts.

During development, `npm run dev` in `backend` restarts the API whenever a file changes, and `npm run build` in `frontend` builds the app for production into `frontend/build`.

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/sign-in.png" alt="Sign-in page with email and password fields" width="100%"><br>Sign in</td>
    <td align="center" width="50%"><img src="docs/screenshots/customer-feedbacks.png" alt="A customer's list of feedback cards with ratings, comments and dates" width="100%"><br>My feedback</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/submit-feedback.png" alt="Form to submit new feedback with a service, a star rating and comments" width="100%"><br>Submit feedback</td>
    <td align="center" width="50%"><img src="docs/screenshots/update-feedback.png" alt="Form to update existing feedback with the service locked" width="100%"><br>Update feedback</td>
  </tr>
</table>

## Configuration

Both components read their settings from their own `.env` file. The defaults below are the values in each component's `.env.example`.

Backend (`backend/.env`):

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `4000` | Port the API listens on. |
| `MONGO_URI` | `mongodb://localhost:27017/feedback-system` | MongoDB connection string. |
| `SECRET` | `your-secret` | Key that signs the JWTs. |
| `UPDATE_TIME` | `0 2 * * *` | Cron expression for the nightly ETL job, in the server's time zone. |

Frontend (`frontend/.env`):

| Variable | Default | Description |
| --- | --- | --- |
| `REACT_APP_BACKEND_URL` | `http://localhost:4000` | Base URL of the backend, read when the app starts or is built. |

## How it works

```mermaid
flowchart LR
    Browser[React frontend] -->|REST and JWT| API[Express API]
    API --> DB[(MongoDB)]
    ETL[Nightly ETL job] -->|feedback in, analytics out| DB
```

The frontend is a React app with one route per screen. Which routes a visitor can open depends on their role: signed-out visitors see only the sign-in and sign-up pages, customers see their feedback pages and admins see the dashboard. The signed-in user, the services, the feedback and the analytics live in React contexts with reducers, and the user's token is kept in `localStorage` so a session survives a page reload.

The backend is an Express API on top of Mongoose models for users, services, feedback and analytics. Passwords are hashed with bcrypt, and a successful sign-in returns a JWT that's valid for one hour. Every route except sign-up and sign-in checks that token and loads the user's role; admin-only routes check the role as well. Customers can read, change or delete only their own feedback, while admins can access all of it.

The analytics come from the nightly ETL job in `backend/etl/`, scheduled with node-cron. It reads all services and feedback and calculates each service's average rating, rounded to one decimal place. It also counts the submissions per day, from the oldest record to today. It then replaces the single analytics document with the result. It runs once when the server starts and then on the `UPDATE_TIME` schedule. The CSV export happens in the browser, with PapaParse and FileSaver.

## API

All routes are under `/api`. Apart from sign-up and sign-in, every request needs an `Authorization: Bearer <token>` header with the token returned by those routes. Services and users can only be managed through the API; the frontend has no pages for them.

| Method and path | Access | Description |
| --- | --- | --- |
| `POST /users/signup` | Public | Create a customer account and return a token. |
| `POST /users/signin` | Public | Sign in and return a token. |
| `GET /users` | Admin | List all users, without passwords. |
| `DELETE /users/:id` | Admin | Delete a user. |
| `GET /services` | Signed in | List all services. |
| `POST /services` | Admin | Add a service with a name and a category. |
| `DELETE /services/:id` | Admin | Delete a service. |
| `GET /feedbacks` | Signed in | List the user's own feedback, or all feedback for admins. |
| `GET /feedbacks/:id` | Owner or admin | Get one feedback entry. |
| `POST /feedbacks` | Signed in | Submit feedback with a service, a rating and comments. |
| `PATCH /feedbacks/:id` | Owner or admin | Change the rating and comments. |
| `DELETE /feedbacks/:id` | Owner or admin | Delete a feedback entry. |
| `GET /analytics` | Signed in | Get the latest average ratings and daily submission counts. |

## Contributing

This is a personal project, so I'm not accepting pull requests. If you have a question, you can ask it in the [issue tracker](https://github.com/denisshehu/feedback-system/issues).

## License

[MIT](LICENSE) © 2024 Denis Shehu
