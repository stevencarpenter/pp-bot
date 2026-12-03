# pp-bot

pp-bot is a Slack bot that keeps `++` and `--` vote leaderboards for Slack users and for "things", which are plain-text targets such as teams. It is TypeScript on Slack Bolt in Socket Mode, so it needs no public HTTP endpoint. Scores live in PostgreSQL. Production runs on Railway with the build and start commands in `railway.json`. `README.md` covers setup and usage, and `CONTRIBUTING.md` covers the pull request rules.

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md` only.

## Commands

```bash
npm ci                                       # install
npm run build                                # tsc to dist/
npm test                                     # compile to build/test, run Jest with coverage thresholds
npm test -- vote.test.js --coverage=false    # one test file, named by its compiled .js name
npm run test:integration                     # src/__tests__/db.integration.test.ts only
npm run format                               # prettier --check .
npm run format:fix                           # prettier --write .
npm run migrate                              # build, then create or upgrade tables at DATABASE_URL
```

The repo has no lint script. CI (`.github/workflows/ci.yml`) runs the build and `npm run test:coverage` on Node.js 24 and 26, then `npm audit --omit=dev`. CI does not run `npm run format`, so run it before you push.

## Layout

- `src/index.ts`: `createApp()` registers the message handler and the `/leaderboard`, `/score`, and `/help` commands. `start()` runs migrations and schedules maintenance, then starts the app.
- `src/utils/vote.ts`: `parseVote()` extracts votes from message text. `MAX_VOTE_SCORE_DELTA` caps the score change.
- `src/utils/dedupe.ts`: the dedupe key is `event:<event_id>`, or `msg:<channel>:<ts>` when Slack sends no event ID.
- `src/utils/sanitize.ts`: validates user IDs and cleans thing names before storage.
- `src/storage/database.ts`: all SQL. `src/storage/pool.ts` holds the shared pool. `src/storage/maintenance.ts` deletes old dedupe and vote history rows.
- `src/db.ts`: builds the pool. A `pgmem://` URL gives an in-memory pg-mem database.
- `src/security/abuse-controls.ts`: rate limits, cooldowns, and channel allowlists. `src/security/db-ssl.ts`: the database TLS policy.
- `src/env.ts`: validates the environment at startup. `src/logger.ts` redacts credentials, and `src/bolt-logger.ts` sends Bolt's logs through it.
- `src/scripts/migrate.ts`: the schema. It creates `leaderboard`, `thing_leaderboard`, `vote_history`, and `message_dedupe`.
- `src/__tests__/`: Jest tests. `helpers/schema.ts` runs the real migration against pg-mem.
- `docs/`: configuration, deployment, and security references. `docs/README.md` lists them.

## Message flow

1. The handler ignores messages from bots. `parseVote()` extracts votes from the rest.
2. `recordMessageIfNewByKey()` stores the dedupe key and drops replayed events.
3. Abuse controls check the message, then each vote.
4. User votes go through `recordVoteAndUpdateUserScore()`, which records the vote and updates the score in one statement. Thing votes go through `updateThingScore()`.
5. If processing fails before any persistent write, the handler removes the dedupe key so that Slack can retry the message.

## Rules

- Jest runs the compiled JavaScript in `build/test/`, not the `.ts` sources. `npx jest src/__tests__/vote.test.ts` matches no tests. Use `npm test -- <name>.test.js`.
- `jest.setup.cjs` sets `DATABASE_URL=pgmem://test-db` for every run. Tests never reach a real database, and `npm run test:integration` also runs on pg-mem.
- `start()` runs `src/scripts/migrate.ts` on every boot against the production database. Keep each migration idempotent and keep existing rows.
- Use parameterized SQL. Do not build SQL from strings.
- A new slash command must also be created in the Slack app (`docs/DEPLOYMENT.md`, Slack app setup). Code alone does not register it.
- Document a new environment variable in `.env.example` and `docs/CONFIGURATION.md`.
- Never commit `.env` or real Slack tokens. The `secret-scan.yml` workflow runs gitleaks on every pull request.
- Use Conventional Commit messages, such as `fix: handle duplicate events`.
