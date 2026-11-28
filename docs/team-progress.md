# Team & Progress

We built CodeCraft around one practice loop. A student picks a problem, submits a solution, sees a verdict, and can locate the campus cell earned by a qualifying solve. Our work grew from getting a single submission judged correctly to keeping scores, ownership, and live duels consistent across players.

## Development milestones

| Period | Team progress |
| --- | --- |
| Mid-August | We built problem browsing and connected the editor to the judge. We seeded 100 problems across three difficulty levels and used structured test cases to run student solutions. |
| Late August | We brought the project into the course repository, set up GitHub Pages, and worked on the Piston runtime and the interactive SVG campus map. |
| Early September | We connected scoring to territory allocation, checked how the map rendered locally, and updated the Vercel environment for frontend redeployment. |
| Later iterations | We corrected problem data and judge wrappers, added Google sign-in, and connected the Warpath DSA sheet, daily quests, and live duels to the practice experience. |

## What students can use

- **Sign-in and practice.** Students sign in with a Thapar Google account. CodeCraft issues a JWT access token for protected requests. Visitors can try problems in demo mode and keep their scores in the browser.
- **Judged submissions.** Students write Python or C++ in Monaco. A BullMQ worker runs the test cases through Piston, and the editor shows the verdict. We corrected cases where the expected output disagreed with the problem statement and improved the wrappers for nested arrays and empty trees.
- **Scoring and territory.** Up to six distinct qualifying solves per campus day can earn points and claim free cells. The result identifies the cell earned. We save the score, daily count, and cell allocation in one database transaction so a partial write cannot separate the award from its cell.
- **Duels and rankings.** A player can challenge a rival for a cell by staking one of their own. An accepted challenge opens a live contest. The first accepted solution wins, and the server resolves timeouts and disconnects. Players can follow their cumulative score on the college leaderboard.

## Deployment and remaining work

Vercel hosts the frontend. The NestJS API and Piston run on AWS EC2, with PostgreSQL on RDS and Redis on ElastiCache. GitHub Actions publishes this documentation. Backend updates follow the team's manual EC2 deployment process.

One remaining scoring improvement is to use measured performance. The current judge returns verdicts and passed-test counts, while the scoring service uses a fixed midpoint for the time bonus. Two accepted solutions at the same difficulty and attempt count therefore receive the same bonus.
