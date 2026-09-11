# FourFold Wiki

FourFold is a personal productivity dashboard combining an Eisenhower
matrix, habit tracker, calendar, Pomodoro timer, and school/homework
tracking in one app — built with React, TypeScript, and Vite, backed by
Vercel serverless functions.

This wiki covers setup, architecture, and deployment in more depth than the
[README](https://github.com/Krennix/fourfold#readme). If you just want to
run the app locally, start with **[Setup](Setup)**.

## Pages

- **[Setup](Setup)** — step-by-step local setup: Google OAuth, Upstash
  Redis, Anthropic API key, Spotify, running `vercel dev`.
- **[Environment Variables](Environment-Variables)** — full reference for
  every variable in `.env.example`.
- **[Architecture](Architecture)** — how the pieces fit together: pages,
  state contexts, the `api/` functions, auth, and storage.
- **[Deployment](Deployment)** — deploying to Vercel.

## Features at a glance

| Module | What it does |
| --- | --- |
| Home | Dashboard combining widgets from every module |
| Eisenhower Matrix | Prioritize tasks by urgency/importance; link to calendar events or times |
| Habit Tracker | Daily checklists, streaks, yearly grids |
| Calendar | Two-way Google Calendar sync, plus a read-only ICS fallback |
| Pomodoro | Timer with ambient sound and optional Spotify playback control |
| School | Homework tracking merged with a Schoology ICS feed and an optional school bell-schedule integration |
| Agent | An Anthropic-powered assistant that can auto-schedule tasks/habits into free calendar time |

## Contributing

See [CONTRIBUTING.md](https://github.com/Krennix/fourfold/blob/main/CONTRIBUTING.md)
in the repo for the dev workflow, code style, and DCO sign-off requirement.

## License

[MIT](https://github.com/Krennix/fourfold/blob/main/LICENSE)