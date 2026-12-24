# Examo

Examo is an exam-preparation project I started because I wanted to explore a more organised way for students to study: keep subjects in one place, plan revision, practise recall, and see what still needs work.

The project is an MVP in development. I am documenting what is implemented and what is still unfinished rather than presenting it as a completed product.

## Current foundation

- Account-based study workspaces.
- Subject management.
- Study-plan generation and task updates.
- Flashcard review flow.
- Dashboard and practice interfaces.
- Progress summaries.
- A system-design learning area with a study plan and private architecture boards.
- Base Arabic, French, and English translation dictionaries.

Still to finish or verify: full mock-exam workflow, file storage, group invitations, AI generation, account export/deletion, complete locale routing and RTL behavior, and production operations.

## Stack

- Next.js App Router, React, TypeScript
- Tailwind CSS
- Prisma and PostgreSQL
- Auth.js credentials provider and bcrypt
- Zod
- Vitest
- Optional OpenAI integration point (not required for the core app)

## Requirements

- Node.js 20.9+
- npm 10+
- PostgreSQL 14+

## Run locally

```bash
git clone https://github.com/tarhouni-hamza/examo-uni.git
cd examo-uni
cp .env.example .env
```

Set `DATABASE_URL` and `AUTH_SECRET` in `.env`, then:

```bash
npm install
npx prisma generate
npx prisma migrate dev --name init
npm run dev
```

Open `http://localhost:3000`. The health endpoint is `/api/health`.

## Environment variables

| Variable | Required | Purpose |
|---|---:|---|
| `DATABASE_URL` | Yes | PostgreSQL connection |
| `AUTH_SECRET` | Yes | Auth.js secret |
| `AUTH_URL` | Optional | Canonical Auth.js URL where required |
| `OPENAI_API_KEY` | No | Reserved for optional AI features |
| `BLOB_READ_WRITE_TOKEN` | No | Reserved for private file storage |
| `NEXT_PUBLIC_APP_URL` | Recommended | Canonical public URL |
| `ADMIN_EMAIL` | For owner dashboard | Email allowlist for `/admin` |

Other optional integrations are documented in the source `.env.example`. Never commit real credentials.

## Checks

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

Run these in an environment with dependencies installed and a valid database configuration. I do not claim the current repository is production-ready until the remaining work and checks are completed.

## Notes

- Base translation dictionaries exist for Arabic, French, and English, but full locale routing and end-to-end RTL support still need work.
- Passwords are hashed with bcrypt.
- Private data operations are scoped to the authenticated user.
- File upload routes are intentionally not exposed until storage and file validation are ready.

This is a work in progress. The point of keeping it here is to show the product and engineering decisions as they develop.
