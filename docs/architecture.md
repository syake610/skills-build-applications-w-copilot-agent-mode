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

- Presentation tier decision: Build route-specific React components for activities, teams, leaderboard, and workouts. Use the shared API client for relative `/api` requests and add loading, empty, success, and accessible error states to every capability view.
- Logic tier decision: Implement the Express routes and service functions in small capability-sized steps. Validate request input before database writes, return deliberate `4xx` responses for invalid IDs or missing records, and keep route handlers thin.
- Data tier decision: Complete the Mongoose schemas first, with required fields and sensible defaults for team members and activity/workout data. Preserve sentinel records and make seeding idempotent.
- Activity tracking approach: Validate that `userId` and `teamId` are well-formed and reference existing records. Store the submitted activity fields plus a computed positive `points` value and `occurredAt`, then use the existing list/create contracts.
- Team management approach: Require a team name and mascot, default members to an empty array, and expose team names and mascots unchanged from create/list responses. Validate member references without introducing authentication. 
- Leaderboard approach: Aggregate activity `points` by team, sort totals descending, and assign a 1-based rank to each team entry.
- Workout suggestions approach: Find the seeded user by email, derive the user's preferred focus from recent activity types or `fitnessGoal`, rank matching workouts by that focus, and include a reason that references the user's goal or activity pattern. Return `404` for an unknown email.

## Test plan

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Baseline: 4 of 5 tests fail.
  - Missing required Mongoose fields cause the User, Team, Activity, and Workout validation failures.
  - The remaining seed test passes, so seed-based idempotency is currently the only data-tier behavior observed to work.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Baseline: 4 of 4 tests fail.
  - A `501` for activity and team POST requests means those service paths are intentionally unimplemented rather than input-validation failures.
  - An empty leaderboard means ranking and activity aggregation are not implemented.
  - Workout suggestions return the strength workout for Mona instead of the endurance result, so recommendation matching and per-user ranking are not implemented.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Baseline: 15 of 15 tests fail.
  - The activities, teams, leaderboard, and workouts views do not yet render API data or accessible loading, empty, and error states.
  - The workout view does not request suggestions for `mona@example.com`, so route-specific API integration is missing.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Baseline: passes.
  - This verifies the TypeScript/backend build but does not verify the missing runtime behavior covered by contract tests.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Baseline: passes.
  - This verifies that the starter frontend compiles, but it does not verify the unimplemented API-driven UI behavior covered by contract tests.

