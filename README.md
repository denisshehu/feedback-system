# Feedback System

[![Project Status: Inactive – The project has reached a stable, usable state but is no longer being actively developed; support/maintenance will be provided as time allows.](https://www.repostatus.org/badges/latest/inactive.svg)](https://www.repostatus.org/#inactive)

A web app where customers rate the services they use and admins see which ones are rated highest.

Customers sign up, pick a service, give it one to five stars and add a comment. They can edit or delete their feedback later. Admins get a dashboard with the five highest-rated services, the average rating of every service and the number of submissions per day. They can also download all feedback as a CSV file.

The dashboard doesn't query the raw feedback. A scheduled job reads it, calculates the averages and daily counts, and stores the results separately. This is a small extract, transform and load (ETL) pipeline.

I built it as a coding challenge when I applied for an internship at [Ritech International AG](https://www.ritech.co/).

The frontend uses React and Chart.js, and the backend uses Node.js, Express and MongoDB, with JSON Web Tokens for authentication.

<p align="center">
  <img src="docs/screenshots/admin-dashboard.png" alt="Admin dashboard with the five highest-rated services, a bar chart of average ratings and a line chart of submissions per day" width="800">
</p>

## Table of Contents

- [Install](#install)
- [Usage](#usage)
- [Configuration](#configuration)
- [How it works](#how-it-works)
- [API](#api)
- [Known limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)

## Install

### Dependencies

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) 20 or later
- [Docker](https://www.docker.com/) with Docker Compose 2 or later

Docker is only needed for the database. If you already have a MongoDB server, you can use that instead and set its address in `backend/.env`.

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/denisshehu/feedback-system.git
   cd feedback-system
   ```

2. Install the dependencies:

   ```bash
   npm ci --prefix backend
   npm ci --prefix frontend
   ```

3. Create the configuration files:

   ```bash
   cp backend/.env.example backend/.env
   cp frontend/.env.example frontend/.env
   ```

   Then replace the value of `SECRET` in `backend/.env` with a long random one.

4. Start the database:

   ```bash
   docker compose up -d
   ```

   It has no password and can be reached from your local network, so don't store real data in it.

5. Add the demo accounts, eight services and three weeks of sample feedback:

   ```bash
   npm run seed --prefix backend
   ```

   This first deletes all users, services, feedback and analytics in the database.

## Usage

Start the backend:

```bash
npm start --prefix backend
```

Then start the frontend in a second terminal:

```bash
npm start --prefix frontend
```

Open <http://localhost:3000> and sign in with one of the demo accounts, or create your own account. New accounts are always customer accounts.

| Role | Email | Password |
|---|---|---|
| Admin | `admin@demo.com` | `Admin123!` |
| Customer | `customer@demo.com` | `Customer123!` |

The dashboard is updated when the backend starts and then every day at 02:00 with the example configuration, so new feedback doesn't show up there right away. The CSV file contains the feedback itself rather than the calculated figures.

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/sign-in.png" alt="Sign-in page with fields for email and password" width="100%"><br>Sign-in</td>
    <td align="center" width="50%"><img src="docs/screenshots/customer-feedbacks.png" alt="A customer's feedback on four services, with star ratings, comments and dates" width="100%"><br>Customer feedback</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/submit-feedback.png" alt="New feedback form with a service, a star rating and a comment" width="100%"><br>New feedback</td>
    <td align="center" width="50%"><img src="docs/screenshots/update-feedback.png" alt="Form for changing the rating and comment of existing feedback" width="100%"><br>Edit feedback</td>
  </tr>
</table>

## Configuration

The backend reads these variables from `backend/.env`:

| Variable | Default | Description |
|---|---|---|
| `PORT` | None | Required. Port the API listens on. |
| `MONGO_URI` | None | Required. Address of the MongoDB database. |
| `SECRET` | None | Required. Key that signs the authentication tokens. |
| `UPDATE_TIME` | None | Required. Cron expression that sets when the analytics are updated, in the server's time zone. |

The frontend reads this variable from `frontend/.env` when it starts or is built:

| Variable | Default | Description |
|---|---|---|
| `REACT_APP_BACKEND_URL` | None | Required. Address of the backend, without a slash at the end. |

Both `.env.example` files contain values that work for a local setup. If you change `PORT`, change `REACT_APP_BACKEND_URL` too.

## How it works

```mermaid
%%{init: {"flowchart": {"diagramPadding": 48}}}%%
flowchart LR
    A[React app] -->|HTTP| B[Express API]
    B --> C[(Users, services, feedback)]
    C -->|extract| D[Scheduled job]
    D -->|load| E[(Analytics)]
    E --> B
```

The React app gets all its data from the Express API. Signing up or signing in returns a token that is valid for one hour, and the app sends it with every request. The API uses it to look up the user's role: customers can only access their own feedback, while admins can access everyone's.

The scheduled job runs inside the backend process. It reads all services and feedback from MongoDB, calculates the average rating of each service and counts the submissions per day, including days with none. The results replace the previous ones in a separate collection, so the dashboard only has to load a single document. The code is in `backend/etl/`, with one file per stage.

## API

The API runs at `http://localhost:4000` with the example configuration, and it sends and receives JSON. Signing up or signing in returns a token. All other routes need it in the header `Authorization: Bearer <token>`.

| Method and path | Access | Description |
|---|---|---|
| `POST /api/users/signup` | Public | Creates a customer account from `name`, `email` and `password`. |
| `POST /api/users/signin` | Public | Signs a user in with `email` and `password`. |
| `GET /api/users` | Admin | Lists all users without their passwords. |
| `DELETE /api/users/:id` | Admin | Deletes a user. |
| `GET /api/services` | Signed in | Lists all services. |
| `POST /api/services` | Admin | Adds a service with a `name` and a `category`. |
| `DELETE /api/services/:id` | Admin | Deletes a service. |
| `GET /api/feedbacks` | Signed in | Lists the user's own feedback, or everyone's for admins. |
| `GET /api/feedbacks/:id` | Owner or admin | Returns one feedback entry. |
| `POST /api/feedbacks` | Signed in | Adds feedback with a `service_id`, a `rating` from 1 to 5 and `comments`. |
| `PATCH /api/feedbacks/:id` | Owner or admin | Changes the `rating` and `comments` of a feedback entry. |
| `DELETE /api/feedbacks/:id` | Owner or admin | Deletes a feedback entry. |
| `GET /api/analytics` | Signed in | Returns the average ratings and the submissions per day. |

## Known limitations

This is a coding challenge, not a production system. The main gaps I'm aware of are:

- There are no automated tests.
- The API checks its input only partly. Feedback can refer to a service that doesn't exist, and invalid feedback returns status 500 instead of 400.
- Customers can read the analytics through the API, although only admins see the dashboard.
- Sessions end an hour after signing in. The app doesn't say so, and pages stop loading data until you sign out and in again.
- Services can be added and deleted only through the API.
- The rating stars and the edit and delete icons don't work with a keyboard.
- Some dependencies are outdated, including Create React App, which is deprecated.

## Contributing

This project isn't open to contributions, so pull requests aren't accepted. Questions can be asked in the [issue tracker](https://github.com/denisshehu/feedback-system/issues).

## License

[MIT](LICENSE) © 2024 Denis Shehu
