# Mosaic – React Frontend

Mosaic is a movie discovery and review application built with React and TypeScript. It provides an interactive interface for exploring the MFlix movie collection, with advanced search and filtering, personalised watchlists, user authentication, and movie discussions.

The frontend communicates with a separate REST API provided by the MFlix backend. Database access, authentication, and authorisation are handled server-side.

## Features

- **Movie discovery:** Browse a paginated movie catalogue with search, genre filtering, and sorting.
- **Advanced search:** Filter movies by title, plot, director, cast, content rating, movie type, release year, runtime, and review scores.
- **Movie details:** Explore movie information, including IMDb ratings, Rotten Tomatoes audience and critic scores, and review counts.
- **Personal watchlists:** Save movies to a watchlist, with separate lists for guest users and authenticated accounts.
- **User authentication:** Register accounts, log in, and log out to access account-specific functionality.
- **Movie discussions:** Read and submit comments. Authenticated users can edit and delete their own comments.
- **Server-side filtering:** Search, filtering, sorting, and pagination are applied across the complete movie collection rather than only the currently displayed page.
- **Persistent preferences:** Watchlists are saved in browser local storage and restored between sessions.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Build tooling | Vite |
| Styling | CSS / SCSS |
| Unit and integration testing | Vitest, React Testing Library, jsdom |
| Browser testing | Cypress, Cucumber |
| Backend | Node.js, Express, TypeScript |
| Database | MongoDB |

## Getting Started

The frontend requires the MFlix backend to be running. The backend provides the REST API and handles all database connections; the frontend never connects directly to MongoDB.

There are two ways to run the backend locally.

### 1. Start the backend

#### Option A: Docker (Recommended)

The backend includes a Docker Compose configuration that starts the API and a local MongoDB instance, with sample movie data initialised automatically.

From the backend project directory, run:

```powershell
npm run docker:up
```

This starts both services and initialises 100 sample MFlix movies in the `mflix_test` database.

Verify the services are running with:

```powershell
docker compose ps
```

The API will be available at `http://localhost:5000`.

No manual MongoDB configuration or backend `.env` file is required for this option.

**Existing Docker installations:** If you have a volume from an earlier version of the demo, run `npm run docker:reset` from the backend project directory to replace its movies, comments, and users with the updated sample data. This preserves the volume but discards existing changes in those collections.

#### Option B: MongoDB Atlas

Alternatively, the backend can connect to an existing MongoDB Atlas cluster.

From the backend project directory:

1. Copy `.env.example` to `.env` if you haven't already:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Configure the following environment variables:

   - `MONGODB_URI`: Your MongoDB Atlas connection string, without a database name at the end.
   - `DATABASE_SELECTION=/mflix_test`
   - `JWT_SECRET`: A secret used for authentication tokens.

3. In MongoDB Atlas, allow connections from your development machine and ensure your database user has the necessary permissions.

4. Start the backend:

   ```bash
   npm run dev
   ```

The API will be available at `http://localhost:5000`.

To populate the development database with sample data, load the `sample_mflix` dataset into your Atlas cluster and use the backend's `POST /api/testreset/reset` endpoint.

**Warning:** This reset operation replaces the movies, comments, and users in `mflix_test`. Only use it with disposable development data.

If switching from Docker to Atlas, stop the Docker services first:

```powershell
npm run docker:down
```

This stops the containers without deleting the persistent database volume.

### 2. Install and run the frontend

From the Mosaic project directory, install dependencies and create the local environment configuration:

```powershell
npm install
Copy-Item .env.example .env.local
```

Leave `VITE_API_BASE_URL` blank in `.env.local` to use the Vite development proxy, which forwards `/api` requests to `http://localhost:5000`.

Start the development server:

```bash
npm run dev
```

Vite will provide a local URL for accessing the application.

If the backend is unavailable, the application displays a connection error and retry option rather than falling back to sample frontend data.

## Configuration and API Integration

The frontend communicates with the backend through a configurable REST API.

### Development and production

| Variable | Description |
|---|---|
| `VITE_API_BASE_URL` | API origin. Leave blank to use the local Vite proxy. |
| `VITE_MOVIES_ENDPOINT` | Movie catalogue endpoint. |
| `VITE_COMMENTS_ENDPOINT` | Movie comments endpoint. |
| `VITE_USERS_ENDPOINT` | User registration and authentication endpoint. |

The backend defaults to port `5000`. For deployed environments, configure `VITE_API_BASE_URL` with the API origin and enable CORS on the backend for the frontend origin. The Vite proxy is intended for local development only.

### API endpoints

The frontend uses the following backend routes by default:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/movies` | Retrieve paginated movies and apply search and filtering criteria. |
| GET | `/api/movies/:id` | Retrieve a movie by ID. |
| GET | `/api/movies/genres` | Retrieve available movie genres. |
| GET | `/api/comments` | Retrieve paginated comments for a movie. |
| POST | `/api/comments` | Submit a movie comment. |
| PUT | `/api/comments/:id` | Edit the signed-in user's comment. |
| DELETE | `/api/comments/:id` | Delete the signed-in user's comment. |
| POST | `/api/users` | Register a new account. |
| POST | `/api/users/login` | Authenticate an existing account. |
| POST | `/api/users/logout` | Log out of the current account. |

Movie requests use `page` and `limit` parameters, with a default page size of 30. Comment requests use `movieId`, `page`, and `limit`, with a default page size of 20.

### Data handling

The frontend adapts the backend's MFlix movie documents into its application model. This includes fields such as `_id`, `imdb.rating`, `fullplot`, `genres`, `directors`, `cast`, and `poster`.

Search and filtering are performed by the backend against the complete movie collection. This includes text search, genre filtering, advanced field filters, numeric ranges, pagination, and sorting.

Additional implementation details:

- Genre options are retrieved dynamically from the backend rather than maintained as a hard-coded list.
- Multiple selected genres use AND filtering: movies must match every selected genre.
- Guest and authenticated users have separate watchlists, persisted in browser local storage. Watchlists do not synchronise across browsers or devices.
- Comments are publicly readable. Authenticated users can create, edit, and delete their own comments; the backend enforces ownership and authorisation.
- When a protected request receives an HTTP 401 response, the frontend clears the saved authentication state and prompts the user to log in again.

## Application Architecture

The application separates backend communication, shared layout, and route-level screens.

```text
src/
├── api.ts       Backend API clients and application data types
├── layout/      Application shell and shared layout state
├── pages/       Discovery and not-found screens
└── testing/     Unit and integration tests
```

## Testing and Validation

The project uses Vitest and React Testing Library for unit and integration tests, and Cypress with Cucumber for browser-level testing.

### Unit and integration tests

Run the test suite with:

```bash
npm test
```

Additional commands:

```bash
npm run test:watch
npm test -- --coverage
```

The coverage configuration enforces a minimum of 98% branch coverage.

Tests are organised around application features and shared state:

- `src/testing/api.test.ts` – Authentication API requests and responses.
- `src/testing/AuthMenu.integration.test.tsx` – Registration and login workflows.
- `src/testing/App.test.tsx` – Movie discovery, comments, and watchlist functionality.
- `src/testing/AppShellContext.test.tsx` – Shared application shell state.

### Browser tests

Cypress tests cover browser-level workflows, including catalogue search, registration, login, and password confirmation validation.

Start the Vite development server, then run:

```bash
npm run cypress:run
```

To launch the interactive Cypress interface:

```bash
npm run cypress:open
```

API responses are stubbed in these tests, allowing frontend workflows to be tested independently of the backend.

### Build and code quality

Validate the production build and code quality with:

```bash
npm run build
npm run lint
```

