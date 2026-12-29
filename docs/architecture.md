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

- Presentation tier decision: Keep pages focused on rendering and user-facing state. Reuse the shared `getJson` API client and relative `/api` paths; each capability page handles loading, empty, and accessible error states without embedding business rules.
- Logic tier decision: Keep Express route handlers thin and delegate data access and validation to `octofitService.ts`. Return deliberate 4xx responses for invalid input, malformed or missing references, and unknown users; do not expose Mongoose cast errors as 500s.
- Data tier decision: Define required Mongoose fields and references for users, teams, activities, and workouts. Default team members to an empty array. Keep seeding idempotent and non-destructive: upsert stable demo records and preserve unrelated application data.
- Activity tracking approach: Validate `userId` and `teamId` as ObjectIds and confirm both records exist before creating an activity. Require a valid type and positive minutes; store the referenced user/team, minutes, timestamp, and computed points. Use one point per minute, consistent with the existing seed fixtures.
- Team management approach: List and create teams through the service. Require a non-empty name, preserve submitted name and mascot, and store member references; omitted members default to an empty array.
- Leaderboard approach: Sum activity points per team, sort by total descending with team name as a deterministic tie-breaker, and assign 1-based ranks in the returned order.
- Workout suggestions approach: Find the requested user by email, prefer a workout matching the user's most recent activity focus and otherwise use their fitness goal, and include a concise reason for the match. Return 404 when no user matches.

## Test plan

Baseline commands and outcomes recorded before implementation (2026-12-29):

- Data tier: `npm run test:data --prefix octofit-tracker/backend` — 4 of 5 tests failed because required validation was missing for User, Team, Activity, and Workout fields; the seed/idempotency test passed.
- API: `npm run test:api --prefix octofit-tracker/backend` — 4 of 4 tests failed. Activity and team creation returned placeholder 501s instead of validation responses; leaderboard was empty; workout suggestions did not match the requested user's activity/goal.
- Presentation: `npm test --prefix octofit-tracker/frontend` — 15 of 15 tests failed. Pages did not render API data or the required loading, empty, and accessible error states, and the workouts page did not request suggestions for the expected user.
- Backend build: `npm run build --prefix octofit-tracker/backend` — passed; TypeScript compilation succeeded.
- Frontend build: `npm run build --prefix octofit-tracker/frontend` — passed; TypeScript compilation and Vite production build succeeded.
- Exercise structure validator: `node tests/exercise-validation.test.mjs` — failed on exercise-template/workflow contracts, including the missing `.github/steps/2-step.md`, README badge configuration, and several workflow and protected-contract checks. These are repository exercise-scaffolding checks, not OctoFit tier tests.

After each capability is implemented, rerun its targeted test first, then all three tier suites and both builds. A data failure points to schema/seed behavior; an API failure points to service or route contract behavior; a frontend failure points to rendering, request, or state handling. Build failures indicate type or production-bundle issues. Treat exercise-validator failures separately from application behavior.
