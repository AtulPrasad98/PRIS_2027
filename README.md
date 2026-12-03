# PRIS — Professional Relationship Intelligence

PRIS is an evidence-backed relationship operations workspace for understanding professional context, preserving useful history, and choosing thoughtful next actions. It is designed around human judgment: AI can summarize, explain, and draft, but it does not decide or send messages on a user’s behalf.

**Live application:** [prisdesk-jfd7sdn5.manus.space](https://prisdesk-jfd7sdn5.manus.space) · **Static portfolio:** [atulprasad98.github.io/PRIS_2027](https://atulprasad98.github.io/PRIS_2027/)

## Product overview

PRIS brings professional relationship work into one structured workspace. Users can maintain contacts, capture evidence and interactions, track relationship states, manage projects and follow-ups, keep notes, and use server-side AI for person intelligence, introductions, conversation analysis, and project matching.

The current deployment is intentionally a **fully open shared workspace**. No Google sign-in or other login is required. Every visitor works with the same records and can view, create, edit, and delete workspace data. Do not enter confidential personal, recruiting, compensation, or sensitive relationship information into the public deployment.

## Core capabilities

- Contact directory with search, filters, relationship states, tags, notes, and follow-up context.
- Evidence-backed person intelligence with source, confidence, verification, uncertainty, and review metadata.
- Interaction history for outbound and inbound conversations, channels, dates, summaries, and intended outcomes.
- AI-assisted introductions, conversation analysis, relationship-state recommendations, and project matching.
- Projects, professional profile, follow-ups, notes, data export, and India Standard Time (`Asia/Kolkata`) calendar handling.
- Persistent light and dark themes with a recruitment, people-management, and professional-operations visual language.

## Technology stack

The application uses React, Vite, TypeScript, Express, tRPC, Drizzle ORM, MySQL, Vitest, and server-side built-in Manus AI. The browser communicates with the Express API through tRPC; database access and AI calls remain server-side.

## Repository structure

```text
client/                 React application, routes, components, hooks, and styles
server/                 Express server, tRPC routers, database helpers, and AI services
drizzle/                Database schema and migrations
shared/                 Shared constants and types
docs/                   Static portfolio and architecture documentation
.github/workflows/      CI and GitHub Pages workflows
```

## Local development

### Requirements

- Node.js 22
- pnpm 10.18.0
- A database and runtime configuration when exercising persistent server features

### Setup

```bash
cp .env.example .env.local
pnpm install --frozen-lockfile
pnpm dev
```

The development server listens on port `3000` by default. Never commit `.env.local`, runtime credentials, database URLs, API keys, private keys, or generated logs. The application uses `Asia/Kolkata` for user-facing calendar behavior; keep stored timestamps and display conversions consistent with that rule.

### Available commands

| Command             | Purpose                                           |
| ------------------- | ------------------------------------------------- |
| `pnpm dev`          | Start the full development server on port 3000    |
| `pnpm dev:static`   | Serve the Vite frontend for static portfolio work |
| `pnpm check`        | Run TypeScript diagnostics without emitting files |
| `pnpm test`         | Run the Vitest suite once                         |
| `pnpm build`        | Build the production frontend and server bundle   |
| `pnpm build:static` | Build the static Vite frontend bundle             |
| `pnpm db:push`      | Generate and apply local Drizzle migrations       |
| `pnpm db:migrate`   | Apply existing Drizzle migrations                 |
| `pnpm format`       | Format the repository with Prettier               |

Database commands require a correctly configured local runtime and should not be run against production accidentally.

## Quality gates

Run the same checks locally that GitHub Actions runs for pushes and pull requests targeting `main`:

```bash
pnpm check       # TypeScript diagnostics
pnpm test        # Vitest suite
pnpm build       # Production frontend and server build
pnpm build:static # Static Vite frontend build
```

The CI workflow uses a pinned pnpm version, Node.js 22, frozen-lockfile installation, cancellation of superseded runs, least-privilege permissions, and explicit artifact/build checks. See [CI/CD and release guide](docs/ci-cd.md) for the release checklist and troubleshooting.

## Deployment model

The complete PRIS application runs on the Manus-managed runtime because it requires server routes, database access, and server-side AI. The current public deployment is the shared workspace described above. Runtime values are supplied through managed environment configuration and are not committed to GitHub.

GitHub Pages hosts the repository's configured static site at [atulprasad98.github.io/PRIS_2027](https://atulprasad98.github.io/PRIS_2027/). The portfolio source is maintained in [`docs/`](docs/), while [`.github/workflows/pages.yml`](.github/workflows/pages.yml) validates that source. The repository currently uses GitHub's legacy branch-based Pages configuration; an administrator must select `/docs` or GitHub Actions in **Settings → Pages** to change the published source. GitHub Pages cannot host the application backend, database, or AI runtime.

## Security and data handling

The repository is public and has explicit ignore rules for environment files, credentials, private keys, logs, database artifacts, and build output. The public shared deployment is not a private data store. Review [SECURITY.md](SECURITY.md) before entering any real contact or career information, and use managed runtime configuration for secrets.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md), keep changes focused, run the quality gates, and document behavior that affects deployment or data handling. Do not add private credentials to source, issues, pull requests, or test fixtures.

## Documentation

- [Architecture](docs/architecture.md)
- [CI/CD and release guide](docs/ci-cd.md)
- [Contributing guide](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [MIT License](LICENSE)
