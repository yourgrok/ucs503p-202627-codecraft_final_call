# CodeCraft API Reference

When a student opens a problem, the React app asks the CodeCraft API for the statement and starter code. When the student submits a solution, the API returns a submission ID. The editor uses that ID to check the verdict. These are separate requests because compiling and running tests takes time.

## Who calls which service?

| Caller | Service | Purpose |
| --- | --- | --- |
| React frontend | CodeCraft REST API (NestJS on AWS EC2) | Browse problems, submit solutions, read scores and manage challenges. |
| Browser and CodeCraft backend | Google OAuth 2.0 | Sign in through Google. CodeCraft checks for a Thapar email and issues its own JWT access token. |
| CodeCraft judging worker | Piston execution API | Send wrapped Python or C++ code to `POST /api/v2/execute` on the self-hosted Piston container on EC2. The worker compares the outputs against the expected results. |
| Frontend and CodeCraft gateways | Socket.IO | Deliver live map, leaderboard and duel events while the app is open. |

NestJS reads and writes PostgreSQL on Amazon RDS through Prisma. BullMQ uses Redis on Amazon ElastiCache to queue submissions. The browser reaches both through CodeCraft.

## Try the practice flow

The examples use the local API at `http://localhost:3000`. For a deployed frontend, use its configured `VITE_API_BASE`. Start the API and seed the problem bank before running the local examples. [Installation guide](https://github.com/yourgrok/ucs503p-202627-codecraft_final_call#local-development)

### 1. Browse and open a problem

```bash
API=http://localhost:3000
curl "$API/problems?difficulty=Medium&limit=5&offset=0"
curl "$API/problems/22"
```

The list returns `items`, the total number of matches, `limit`, and `offset`. Each item has an ID, title and difficulty. The seeded problem with ID 22 is **Search Insert Position**. Its detail response includes the description, examples, constraints and generated starter code. Hidden judge cases stay on the server.

### 2. Submit a solution

This example uses demo mode so a reviewer can try the judge without signing in. The Python function finds the position where the target belongs in the sorted list.

```bash
curl -X POST "$API/demo/submissions" \
  -H 'Content-Type: application/json' \
  -d '{"problemId":22,"language":"python","code":"def solve(nums, target):\n    from bisect import bisect_left\n    return bisect_left(nums, target)"}'
```

Example response with an illustrative job ID:

```json
{"id":"42","verdict":"PENDING","totalPassed":0,"totalTests":0}
```

### 3. Read the verdict

```bash
curl "$API/demo/submissions/42"
```

Replace `42` with the ID returned by your POST. While the job is pending, check again after a short interval. On completion, compare `totalPassed` with `totalTests` and read `verdict`. For example, `AC` means accepted and `WA` means wrong answer. Demo results include a `score` field and appear only in the visitor’s local progress.

For ranked practice, sign in through the browser, send the same JSON to `POST /submissions`, then poll `GET /submissions/:id`. Both requests require the header `Authorization: Bearer <CodeCraft access token>`. CodeCraft gets the student’s identity from the token. A completed submission includes `pointsAwarded` and `noPointsReason`, so the UI can explain an accepted solution that earned no new points.

## Endpoint directory

Paths below are relative to the API base. Replace values beginning with a colon, such as `:id`, with an actual identifier.

| Area | Method and path | Inputs and result |
| --- | --- | --- |
| Google sign-in | `GET /auth/google`, `GET /auth/google/callback` | Start in a browser. Google redirects to the callback, and CodeCraft returns the signed-in browser to the frontend. |
| Account | `GET /auth/me`, `PATCH /auth/settings` | Bearer token required. Read your profile or send a boolean `flavorTextEnabled` preference. The backend also provides `POST /auth/signup` and `POST /auth/login` for password accounts. |
| Problem bank | `GET /problems`, `GET /problems/:id` | Optional `difficulty` is Easy, Medium or Hard. Page size `limit` is 1–100 (default 20), and `offset` starts at zero. |
| Ranked practice | `POST /submissions`, `GET /submissions/:id`, `GET /submissions/status/:userId` | Bearer token required. Submit a positive integer `problemId`, language `python` or `c++`, and 1–50,000 characters of `code`. Look up your own submission or your per-problem progress. |
| Demo practice | `POST /demo/submissions`, `GET /demo/submissions/:id` | Same submission fields. Optional `attempts` (1–50) represents the visitor’s attempt number. Demo requests are rate-limited. |
| Map | `GET /territories`, `GET /territories/cells` | Read campus territories and map cells. |
| Leaderboards | `GET /leaderboard/college`, `GET /leaderboard/territory/:id`, `GET /leaderboard/rank/:userId`, `GET /leaderboard/near-miss/:userId` | Read ranked entries, a player’s rank, or the points gap to the next player. |
| Scores and progress | `GET /scoring/submission/:submissionId`, `GET /scoring/user/:userId` | Look up an individual solve’s score or a player’s scoring overview. Additional player views are `/scoring/territories/:userId`, `/scoring/daily-progress/:userId`, `/scoring/streak/:userId`, and `/scoring/campaign-summary/:userId`. |
| Judge helpers | `POST /judge/run`, `POST /judge/test-one`, `POST /judge/test-all` | Lower-level execution and test helpers. The practice editor uses the submission routes above to track progress and scores. |

## Duels and live events

All REST routes under `/contests` require a CodeCraft bearer token.

1. **Challenge.** Send `POST /contests/challenges` with `cellId` (the rival’s cell) and `pledgedCellId` (your own stake). Optional fields are `problemId` and `durationSeconds` (60–1800).
2. **Respond.** Read invitations through `GET /contests/incoming` or `GET /contests/outgoing`. The recipient uses `POST /contests/:id/accept` or `POST /contests/:id/decline`.
3. **Compete.** Read the match with `GET /contests/:id` or find active matches at `GET /contests/active`. Submit `code` and `language` to `POST /contests/:id/submissions`. The contest already identifies the problem.
4. **Follow updates.** Clients join the Socket.IO contest room using `contest:join` in the `contest` namespace. A `contest:submissionResult` event reports the verdict and passed-test counts. Map and leaderboard clients also receive events such as `cell:updated` and `leaderboard:updated`.

## Reading errors

| Status | Example |
| --- | --- |
| 400 Bad Request | Unsupported submission language, empty code or invalid difficulty. |
| 401 Unauthorized | A protected route received an expired or missing CodeCraft token. |
| 403 Forbidden | A signed-in player requested another player’s per-problem progress. |
| 404 Not Found | The problem is missing, or the requested ranked submission is unavailable to the caller. |
| 429 Too Many Requests | Demo traffic exceeded the rate limit. |

[Backend controllers and request definitions](https://github.com/yourgrok/ucs503p-202627-codecraft_final_call/tree/master/code/backend/src)
