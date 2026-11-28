# CodeCraft

CodeCraft is a gamified DSA practice platform built by Abhavya Jha, Dev, and Udhalak Sharma for Thapar Institute of Engineering & Technology. Students solve coding problems to earn cells on a shared campus map and can stake a cell in a live duel.

[Project documentation](https://yourgrok.github.io/ucs503p-202627-codecraft_final_call/) · [Team & Progress](docs/team-progress.md) · [Deployment guide](code/DEPLOYMENT.md)

## Playing CodeCraft

- **Sign in or try the demo.** The login screen offers Google sign-in for students with a `@thapar.edu` address. CodeCraft issues a JWT access token for protected requests. The backend also exposes password signup and login endpoints. Visitors can practice in demo mode, with progress stored in their browser.
- **Choose a problem.** The dataset contains 50 Easy, 30 Medium, and 20 Hard problems. The Warpath DSA sheet and daily quests give students ways to choose what to solve next.
- **Submit a solution.** The Monaco editor supports Python and C++. The API records the submission and queues it through Redis and BullMQ. A worker wraps the solution for the problem’s structured test cases, runs them through Piston, and saves the verdict. The editor polls for the result.
- **Earn territory.** A first credited solve earns points and can award a free cell. The result shows which cell the student claimed. A student can earn credit for up to six distinct problems per campus day and continue practicing after that. The college leaderboard uses cumulative points.
- **Challenge a rival.** A challenger stakes an owned cell against a rival’s cell. Acceptance starts the timed duel. The first accepted solution wins. At timeout, the player with more tests passed wins, and equal counts produce a draw. A win transfers the losing player’s contested or pledged cell.

## How a solve is scored

Accepted practice submissions use difficulty weights of 10, 25, and 50 for Easy, Medium, and Hard. Each additional attempt deducts 5% of the weight, up to five deductions. The current time bonus uses a fixed midpoint and adds 10% of the weight. For example, a Medium solve on the third attempt earns 25 points: 25 base points, minus 2.5 for retries, plus a 2.5 bonus.

The resulting score selects the preferred cell tier. Scores below 15 target Outpost, 15 to below 35 target Settlement, 35 to below 55 target Stronghold, and 55 or higher target Citadel. The worker records the score, daily count, and cell allocation in one PostgreSQL transaction. [Scoring service](code/backend/src/scoring/scoring.service.ts) · [Submission worker](code/backend/src/submissions/submissions.processor.ts)

## Repository layout

| Location | Role |
| --- | --- |
| [code/frontend/](code/frontend/) | React, TypeScript, Vite, Monaco, campus map, and contest UI |
| [code/backend/src/](code/backend/src/) | NestJS REST API, Socket.IO gateways, scoring, queues, and judge integration |
| [code/backend/prisma/](code/backend/prisma/) | PostgreSQL schema, migrations, problem seed, and campus-grid generation |
| [docs/](docs/) | MkDocs source for the public project documentation |

Course materials include the [team journals](journals/), [project proposal](project-proposal/), [prototype report folder](project-report-prototype-stage/), and [final report folder](project-report-final/).

## Local development

Use Node.js 22.12 or later in the 22.x line, npm, PostgreSQL, Redis, and Docker. Start PostgreSQL and Redis and create an empty local project database. Clone the repository and use its `code/` directory as the starting point for the commands below.

```bash
git clone https://github.com/yourgrok/ucs503p-202627-codecraft_final_call.git
cd ucs503p-202627-codecraft_final_call/code
```

### Configure the application

Create `backend/.env` with the following settings.

| Variable | Notes |
|---|---|
| `DATABASE_URL` | Postgres connection string. For RDS add `?sslmode=verify-full&sslrootcert=/path/to/rds-global-bundle.pem` |
| `REDIS_URL` | `redis://host:port` (add `default:PASSWORD@` before the host if the server needs a password; use `rediss://` for TLS) |
| `JWT_SECRET` | `openssl rand -base64 32` |
| `JWT_EXPIRES_IN` | e.g. `1d` |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | From Google Cloud Console → Credentials |
| `GOOGLE_CALLBACK_URL` | `http://localhost:3000/auth/google/callback` locally |
| `FRONTEND_URL` | `http://localhost:5173` locally |
| `APP_TIMEZONE` | Optional, defaults to `Asia/Kolkata`. The daily cap and streaks roll over at midnight in this zone |
| `PORT` | Optional, defaults to `3000` |

`frontend/.env` (see [`frontend/.env.example`](code/frontend/.env.example)):

| Variable | Notes |
|---|---|
| `VITE_API_BASE` | `http://localhost:3000` locally |

### Start the judge

```bash
docker run -d --name piston-api --restart always -p 127.0.0.1:2000:2000 \
  --privileged -v piston-packages:/piston/packages \
  ghcr.io/engineer-man/piston

# Install the language runtimes the judge harness targets
curl -X POST http://localhost:2000/api/v2/packages \
  -H "Content-Type: application/json" \
  -d '{"language": "python", "version": "3.10.0"}'

curl -X POST http://localhost:2000/api/v2/packages \
  -H "Content-Type: application/json" \
  -d '{"language": "gcc", "version": "10.2.0"}'
```

### Install dependencies and initialize a fresh database

```bash
(cd backend && npm ci && npx prisma migrate deploy && npm run seed && npx tsx prisma/generate-grid.ts)
(cd frontend && npm ci)
```

### Run both services

Open two terminals in `code/`. Run `npm --prefix backend run start:dev` in one and `npm --prefix frontend run dev` in the other. Open the Vite URL, normally `http://localhost:5173`. The API listens on `http://localhost:3000` by default. Register the configured Google callback URL with your OAuth client to use Google sign-in locally.

### Development checks

| Command from `code/` | Purpose |
| --- | --- |
| `npm --prefix backend test` | Run backend unit tests |
| `npm --prefix backend run test:e2e` | Run backend end-to-end tests |
| `npm --prefix backend run build` | Build the NestJS API |
| `npm --prefix frontend run lint` | Check frontend lint rules |
| `npm --prefix frontend run build` | Type-check and create the Vite production build |

## Deployment

Vercel hosts the frontend. The API runs on AWS EC2 behind Nginx, with PM2 managing the Node process and Docker running Piston. PostgreSQL uses Amazon RDS and Redis uses ElastiCache. The backend reads production configuration from `/etc/codecraft/backend.env`. GitHub Actions builds the project documentation from `master` and publishes it to GitHub Pages. [Deployment runbook](code/DEPLOYMENT.md) · [Pages workflow](.github/workflows/mkdocs.yml)

## Future scope

- [Anti-cheating](docs/anti-cheating.md)

## License

See the [repository license](LICENSE).
