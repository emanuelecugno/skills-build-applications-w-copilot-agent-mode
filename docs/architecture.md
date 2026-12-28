# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Keep React routes and components in the frontend, use the shared API client for `/api` requests, and render explicit loading, empty, success, and accessible error states.
- Logic tier decision: Keep Express routes thin, place validation and business behavior in typed services, and return deliberate 4xx responses for invalid IDs or missing records.
- Data tier decision: Define Mongoose relationships and required-field invariants in the models, and use stable seed keys/upserts so representative records are repeatable without deleting unrelated data.
- Activity tracking approach: Validate user and team ObjectIds and existence before creation, compute positive points and an occurrence timestamp, then expose create and list behavior through `/api/activities`.
- Team management approach: Require a name and mascot, default members to an empty array, preserve submitted teams and members in responses, and reject teams missing required values.
- Leaderboard approach: Aggregate activity points by team, sort totals descending, and add 1-based ranks with team names in the `/api/leaderboard` response.
- Workout suggestions approach: Match the requested email to a seeded user, infer the first suggestion from the user's goal or recent activity pattern, and return a deliberate 4xx for unknown users.

## Test plan

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`. Failures indicate missing Mongoose validation/relationships or incorrect seed behavior and should be addressed only in data-tier models and seed code.
- API command: `npm run test:api --prefix octofit-tracker/backend`. Failures indicate incorrect routes, request validation, status codes, service behavior, or response shapes and should be addressed only in the Express logic tier.
- Frontend command: `npm test --prefix octofit-tracker/frontend`. Failures indicate missing routes/components, shared-client usage, data rendering, or loading/empty/error states and should be addressed only in the presentation tier.
- Backend build command: `npm run build --prefix octofit-tracker/backend`. A failure indicates the Express/TypeScript implementation or Mongoose types do not compile and should be fixed before proceeding.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`. A failure indicates React/Router/TypeScript or Vite integration does not compile or bundle successfully and should be fixed before proceeding.
