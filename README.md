<div align="center">

# Mosaic · React

### Find your next favorite film.

Discover movies, build a personal watchlist, and join the conversation.
Mosaic is a React frontend for the MFlix movie collection, powered by a separate REST API.

**React · TypeScript · Vite**

</div>

---

## What you can do

| Discover | Refine | Save | Discuss |
| --- | --- | --- | --- |
| Explore a paginated movie catalogue with posters, release details, and review scores. | Search titles, browse genres, and combine advanced filters or sorting. | Keep a persistent watchlist, with separate lists for guests and signed-in accounts. | Read movie comments, search by author, and add, edit, or delete your own comments. |

### Built around the MFlix collection

- **A richer movie view:** See IMDb, Metacritic, and Rotten Tomatoes scores alongside cast, directors, genres, and release information.
- **Flexible discovery:** Filter by title, plot, director, cast, content rating, movie type, release year, runtime, and review scores.
- **Account options:** Register, sign in, and sign out. Guests can browse and keep a local watchlist without an account.
- **Persistent by design:** Watchlists and the signed-in session are stored in browser local storage. Guest and account watchlists remain separate on that browser.
- **Backend-powered catalogue:** Movie search, filtering, sorting, and pagination run against the full collection through the API. Watchlist filtering runs over saved movies in the browser.

> Mosaic talks to the MFlix REST API; it does not connect directly to MongoDB. The backend is responsible for data access, authentication, and authorization.

## Technology

| Area | Stack |
| --- | --- |
| Frontend | React 19, TypeScript, React Router |
| Build and development | Vite |
| Styling | CSS |
| Unit and integration tests | Vitest, React Testing Library, jsdom |
| Browser tests | Cypress with Cucumber feature files |
| API and data | Separate Node.js / Express backend with MongoDB |

## Get started

### Requirements

- Node.js and npm
- The MFlix backend running at `http://localhost:5000`
- Docker, if you want to use the backend's local demo environment

### 1. Start the backend

The backend is maintained as a separate project. Follow its README for the full setup and Atlas options.

For the quickest local start, run this from the backend project directory:

```powershell
npm run docker:up
```

This starts the API and MongoDB with 100 sample MFlix movies. The API is available at `http://localhost:5000`.

### 2. Run Mosaic

From this project directory:

```powershell
npm install
Copy-Item .env.example .env.local
npm run dev
```

Open the local URL printed by Vite. Leave `VITE_API_BASE_URL` blank in `.env.local` to use the development proxy to the backend.

If the backend is unavailable, Mosaic displays a connection error with an option to retry; it does not substitute sample frontend data.

## Configuration

The frontend reads the following Vite environment variables:

| Variable | Default | Description |
| --- | --- | --- |
| `VITE_API_BASE_URL` | *(blank)* | API origin. Keep blank for the local Vite proxy; set an origin for a deployed API. |
| `VITE_MOVIES_ENDPOINT` | `/api/movies` | Movie catalogue endpoint. |
| `VITE_COMMENTS_ENDPOINT` | `/api/comments` | Movie comments endpoint. |
| `VITE_USERS_ENDPOINT` | `/api/users` | Registration and authentication endpoint. |

The first three variables are listed in [.env.example](./.env.example). `VITE_USERS_ENDPOINT` is optional and uses the default shown above unless you override it.

The Vite proxy is for local development only. The backend does not currently register CORS middleware, so use a same-origin API proxy in production or add explicit allowlist CORS middleware to the backend for a separate-origin deployment.

## API overview

The frontend uses these routes by default:

| Method | Route | Use |
| --- | --- | --- |
| `GET` | `/api/movies` | Paginated catalogue, search, filters, and sorting |
| `GET` | `/api/movies/:id` | Movie details |
| `GET` | `/api/movies/genres` | Available genres |
| `GET` | `/api/comments` | Paginated comments for a movie |
| `POST` | `/api/comments` | Add a comment |
| `PUT` | `/api/comments/:id` | Edit your comment |
| `DELETE` | `/api/comments/:id` | Delete your comment |
| `POST` | `/api/users` | Register |
| `POST` | `/api/users/login` | Sign in |
| `POST` | `/api/users/logout` | Sign out |

Movie requests use a default page size of 30; comment requests use 20. The frontend adapts MFlix movie documents—including IMDb and Rotten Tomatoes fields—to the data used by the interface. Genre options are loaded from the API, and selecting multiple genres requires a movie to match each one.

Comments are readable without an account. The backend enforces authentication and comment ownership for protected actions. If a signed-in session expires, Mosaic clears the saved session and prompts the user to sign in again.

## Project structure

```text
src/
├── api.ts          API clients and application data types
├── layout/         Shared application shell and state
├── pages/          Discovery and not-found screens
└── testing/        Unit and integration tests

cypress/
└── e2e/            Browser scenarios and step definitions
```

## Tests and checks

### Unit and integration tests

```bash
npm test
npm run test:watch
npm test -- --coverage
```

Coverage configuration requires at least **98% branch coverage**.

### Browser tests

Start the Vite development server, then run:

```bash
npm run cypress:run
```

For the interactive Cypress runner:

```bash
npm run cypress:open
```

Browser scenarios stub API responses, so the frontend workflows can be exercised independently of a running backend.

### Build and lint

```bash
npm run build
npm run lint
```

To serve a production build locally, run `npm run preview` after building.
