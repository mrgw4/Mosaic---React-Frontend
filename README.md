# Mosaic movie frontend

React + TypeScript movie discovery UI for the MFlix API in `Example-Blog-Backend-NodeJS-`. The app fetches its catalog from the backend; it does not use seeded frontend movies. Keep MongoDB credentials on the server.

## Run locally

The frontend does not connect to MongoDB directly. First choose **one** backend setup below. Both backend options use port `5000`, so don't run both at once.

### Option A: Run the backend and MongoDB with Docker

From the backend project directory, start the Compose stack:

```powershell
npm run docker:up
```

Check the services with `docker compose ps`. This starts the API and a local MongoDB container, and initializes 100 sample MFlix movies in `mflix_test`, all with poster URLs. Poster images are hosted externally, so an internet connection is needed to load them; unavailable images show a placeholder. The API is available at `http://localhost:5000`. You do not need to configure the backend `.env` file or run the backend's `npm run dev` for this option.

If you already have a Docker volume from the earlier demo, run `npm run docker:reset` from the backend project directory once to replace its movies, comments, and users with the new fixture. This reset preserves the volume but discards changes in those collections.

### Option B: Run the backend with MongoDB Atlas

In the backend project directory:

1. If you don't already have a `.env`, copy `.env.example` to `.env` (in PowerShell: `Copy-Item .env.example .env`).
2. Set `MONGODB_URI` to your Atlas connection string, without a database name at the end. Set `DATABASE_SELECTION=/mflix_test`, and configure `JWT_SECRET`.
3. In Atlas, allow connections from your development machine and ensure the database user has access to the selected database.
4. Start the backend:

```powershell
npm run dev
```

The API connects to Atlas and listens at `http://localhost:5000`. If you want the bundled MFlix movies in Atlas, load the `sample_mflix` dataset into the same cluster, then use the backend's `POST /api/testreset/reset` endpoint to copy its movies, comments, and users into `mflix_test`. **This replaces those collections in `mflix_test`; use it only for disposable development data.**

If Docker is running, stop its backend first with `npm run docker:down` from the backend project directory. Stopping the containers preserves the Docker database volume.

### Start the frontend

From this frontend project directory, install dependencies and prepare the local environment:

```powershell
npm install
Copy-Item .env.example .env.local
```

Leave `VITE_API_BASE_URL` blank in `.env.local` to use the Vite proxy, which forwards `/api` requests to `http://localhost:5000`. Then start the frontend:

```powershell
npm run dev
```

If the backend is unreachable, the page displays the connection error and a retry action instead of sample data. Movie cards include search, genre filters, sorting, details, and a watchlist persisted in this browser's local storage. Signed-in accounts and guests have separate watchlists, so switching accounts does not show another profile's saved films. Select multiple genre pills to find films that match every selected genre; choose All films to clear the genre selection. The advanced-search panel supports title, plot, director, cast, content rating, movie type, year/runtime/IMDb/Metacritic/Rotten Tomatoes audience-score ranges, and sorting. Movie details show available Rotten Tomatoes audience and critic scores, ratings, and review counts. Search and sort criteria are sent to the backend and applied across the complete collection. Watchlist entries are loaded by their saved movie IDs and displayed 30 per page, without needing to fetch the rest of the catalog. The watchlist does not sync across browsers or devices.

## API contract

By default the frontend calls paginated `GET /api/movies?page=<page>&limit=30`, `GET /api/movies/genres`, and `GET /api/comments?movieId=<id>&page=1&limit=20`. Search, genre, and sort filters are sent to the backend so they apply to the complete collection, not just the current page. Configure the route paths with `VITE_MOVIES_ENDPOINT` and `VITE_COMMENTS_ENDPOINT` if your backend differs. Account registration and login use `POST /api/users` and `POST /api/users/login`; configure `VITE_USERS_ENDPOINT` if the users route differs. Registration sends the username as the backend's `name` field and requires an email and matching password entries. For a deployed frontend, set `VITE_API_BASE_URL` to the API origin and configure the backend to allow that origin; the Vite proxy is for local development only.

The backend returns paginated movies in `data`; the adapter maps MFlix fields such as `_id`, `imdb.rating`, `fullplot`, `genres`, `directors`, `cast`, and `poster` to the UI model. Genre filters are populated from the backend's distinct genre list, rather than a hard-coded subset. Text search matches titles, directors, and genres across the full collection; advanced field filters, numeric ranges, pagination, genre filtering, and sorting are also handled by the backend. Comments are publicly readable and fetched with `movieId` plus pagination parameters. Only signed-in users can post comments; the backend assigns their account name and verifies the session. Signed-in users can edit or delete their own comments, with author checks enforced by the backend. When a protected request is rejected with HTTP 401, the frontend clears the saved sign-in and prompts the user to log in again. The comment list is scrollable and paginates when it exceeds 20 entries.

The backend's default port is `5000`. When using a direct API origin instead of the local Vite proxy, the backend must enable CORS for the frontend origin.

## Validation

- `npm run build`
- `npm run lint`
- `npm test`

Unit and integration tests use Vitest and React Testing Library. Run them in watch mode with `npm run test:watch`.
Run `npm test -- --coverage` to generate a coverage report; the suite enforces at least 98% branch coverage.

Test suites are grouped by feature: `src/testing/api.test.ts` covers authentication API requests and responses, `src/testing/AuthMenu.integration.test.tsx` covers login and registration flows, and `src/testing/App.test.tsx` covers movie discovery and watchlist behavior.

## Browser tests

Run `npm run cypress:run` with the Vite development server running. Use `npm run cypress:open` to launch the Cypress interface. Scenarios in `cypress/e2e` cover catalog search, registration, login, and password-confirmation validation; API responses are stubbed.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])

```

You can also install [eslint-plugin-react-x](https://npmx.dev/package/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://npmx.dev/package/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])

```
