# Feedback System

[![Project Status: Inactive – The project has reached a stable, usable state but is no longer being actively developed; support/maintenance will be provided as time allows.](https://www.repostatus.org/badges/latest/inactive.svg)](https://www.repostatus.org/#inactive)

A web app where customers rate the services they use, and admins follow the results on a dashboard.

Customers choose a service, give it one to five stars and leave a comment. They can edit or delete their own feedback later. Admins see the five highest-rated services, the average rating of every service and the number of submissions per day, and they can download all feedback as a CSV file. A scheduled job in the backend prepares the figures for the dashboard.

I built it as a coding challenge when I applied for an internship at [Ritech International AG](https://www.ritech.co/).

The frontend uses React and Chart.js, and the backend uses Node.js, Express and MongoDB, with JSON Web Tokens for authentication.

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

- [Node.js](https://nodejs.org/) 20 or later
- [Docker](https://www.docker.com/) with Docker Compose 2 or later

Docker runs the database, MongoDB 7.

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/denisshehu/feedback-system.git
   cd feedback-system
   ```

2. Create the environment files:

   ```bash
   cp backend/.env.example backend/.env
   cp frontend/.env.example frontend/.env
   ```

   The values work as they are on your own computer. Change `SECRET` before you run the app anywhere else.

3. Install the packages of the backend and the frontend:

   ```bash
   npm install --prefix backend
   npm install --prefix frontend
   ```

4. Start the database:

   ```bash
   docker compose up -d
   ```

   It uses port 27017, so stop any other MongoDB server on that port first.

5. Add the demo data:

   ```bash
   npm run seed --prefix backend
   ```

   This deletes everything in the database first. Then it adds eight services, seven users and three weeks of feedback.

## Usage

Start the backend:

```bash
npm start --prefix backend
```

It's ready when it prints:

```text
The server is connected to the database, and listening on port 4000.
Analytics updated.
```

Then start the frontend in a second terminal:

```bash
npm start --prefix frontend
```

Open <http://localhost:3000> and sign in with one of the demo accounts:

| Role | Email | Password |
|---|---|---|
| Admin | `admin@demo.com` | `Admin123!` |
| Customer | `customer@demo.com` | `Customer123!` |

New accounts are always customer accounts, and their passwords need at least eight characters with a lowercase letter, an uppercase letter, a number and a symbol.

The dashboard is updated when the backend starts and then once a day, so new feedback doesn't show up there right away. Services and users can only be managed through the [API](#api).

This is a coding challenge and not a production app. I know about these limitations:

- A session expires an hour after you sign in, but the app doesn't sign you out. Nothing loads or saves until you sign out and sign in again.
- The forms show no error if the backend can't be reached.
- The stars and the edit and delete icons can't be used with a keyboard.
- The API accepts feedback for services that don't exist, and it answers an invalid rating with a 500 error instead of a 400.
- Customers can read the dashboard's figures through the API.
- The frontend is built with Create React App, which is no longer maintained.
- There are no automated tests.

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/customer-feedbacks.png" alt="A customer's feedback, with buttons to edit and delete each entry" width="100%"><br>Customer feedback</td>
    <td align="center" width="50%"><img src="docs/screenshots/submit-feedback.png" alt="Form for new feedback with a service, a star rating and comments" width="100%"><br>New feedback</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/update-feedback.png" alt="Form for changing the rating and comments of existing feedback" width="100%"><br>Edit feedback</td>
    <td align="center" width="50%"><img src="docs/screenshots/sign-in.png" alt="Sign-in page with a link to create an account" width="100%"><br>Sign in</td>
  </tr>
</table>

## Configuration

The code has no fallback values, so set all the variables. The defaults below come from the `.env.example` files.

The backend reads these from `backend/.env`:

| Variable | Default | Description |
|---|---|---|
| `PORT` | `4000` | Port of the API |
| `MONGO_URI` | `mongodb://localhost:27017/feedback-system` | Address of the MongoDB database |
| `SECRET` | `your-secret` | Key that signs the JSON Web Tokens |
| `UPDATE_TIME` | `0 2 * * *` | Schedule of the analytics update as a cron expression |

The frontend reads this from `frontend/.env` when it starts:

| Variable | Default | Description |
|---|---|---|
| `REACT_APP_BACKEND_URL` | `http://localhost:4000` | Address of the backend |

## How it works

```mermaid
flowchart LR
    A[React app] -->|REST| B[Express API]
    B <--> C[(MongoDB)]
    D[Analytics job] <--> C
```

The React app runs in the browser and gets all its data from the Express API. After you sign in, it sends a JSON Web Token with every request. The API uses it to find out who's asking: customers only reach their own feedback, while admins reach everyone's and also manage users and services.

The analytics job runs inside the backend, once at startup and then on the schedule in `UPDATE_TIME`. It's a small ETL pipeline. It reads the services and the feedback from MongoDB, calculates the average rating of each service and the number of submissions per day, and replaces the stored analytics with the result. The dashboard only reads that result, so it doesn't have to go through all the feedback each time it opens.

## API

All routes except the first two need the token that signing up or signing in returns, in an `Authorization: Bearer <token>` header.

| Method and path | Access | Description |
|---|---|---|
| `POST /api/users/signup` | Everyone | Create a customer account from `name`, `email` and `password`. |
| `POST /api/users/signin` | Everyone | Sign in with `email` and `password`. |
| `GET /api/users` | Admins | List all users |
| `DELETE /api/users/:id` | Admins | Delete a user |
| `GET /api/services` | Signed-in users | List all services |
| `POST /api/services` | Admins | Add a service with `name` and `category`. |
| `DELETE /api/services/:id` | Admins | Delete a service |
| `GET /api/feedbacks` | Signed-in users | List your own feedback, or everyone's if you're an admin. |
| `GET /api/feedbacks/:id` | Author and admins | Get one feedback entry. |
| `POST /api/feedbacks` | Signed-in users | Submit feedback with `service_id`, `rating` and `comments`. |
| `PATCH /api/feedbacks/:id` | Author and admins | Replace the `rating` and `comments` of a feedback entry. |
| `DELETE /api/feedbacks/:id` | Author and admins | Delete a feedback entry. |
| `GET /api/analytics` | Signed-in users | Get the figures for the dashboard. |

## Contributing

This project isn't open to contributions, so pull requests aren't accepted. Questions can be asked in the [issue tracker](https://github.com/denisshehu/feedback-system/issues).

## License

[MIT](LICENSE) © 2024 Denis Shehu
