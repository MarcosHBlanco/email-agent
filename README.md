# Sift

**Sift sorts your Gmail into Important, Routine and Junk with the Claude API, never stores email bodies, and defends against prompt injection.**

▶ **[Watch the 1-minute demo]https://www.youtube.com/watch?v=cmlmCiqN5x4**  ·  Live app: [siftmail.vercel.app](https://siftmail.vercel.app)

> **Note on access:** the Google OAuth app is in "Testing" status, so only approved test users can connect a Gmail account. The demo video above shows the full flow. [https://www.youtube.com/watch?v=cmlmCiqN5x4]

---

## What it does

1. You sign in to Sift and connect your Gmail account (Google OAuth).
2. Sift reads recent message headers and snippets from Gmail.
3. Each new message goes to Claude, which returns a category (**IMPORTANT**, **ROUTINE** or **JUNK**), a short summary and a reason.
4. Sift saves the category, summary and reason, never the email body.
5. You get a daily digest. When you open a message, the body is fetched from Gmail at that moment.

If Claude's reply can't be parsed, the email defaults to IMPORTANT, because it is better to surface a message than to hide it.

## Features

- Daily digest, plus an **All emails** inbox (newest first, paginated) and a **Trash** folder with Restore
- Reply, Reply all, Delete (moves to Gmail trash, with undo) and Open in Gmail
- Calendar and charts of your email activity
- Personas and an onboarding flow to tune how emails are categorized
- Scheduled digests: an hourly cron call runs a digest if a 9:00, 13:00 or 17:00 local slot has passed without one

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Python 3.12, FastAPI, Uvicorn, psycopg (pooled), Anthropic SDK, Gmail API |
| Frontend | Next.js, React, TypeScript, DOMPurify |
| Database | PostgreSQL (Supabase) |
| Hosting | Vercel (frontend), Render (API and cron), Supabase (database) |
| Monitoring | Sentry |
| Tests | pytest |

## Security and privacy design

- **Email bodies are never stored.** Only sender, subject, summary and category are saved. Bodies are fetched from Gmail on demand.
- **Prompt injection:** email content is sent to Claude in the user channel, kept separate from the system instructions, so text inside an email can't act as a command.
- **Gmail OAuth with PKCE** (a handshake that stops a stolen login code from being reused).
- **Gmail tokens are encrypted at rest** with Fernet.
- **Sessions** are stored server-side and hashed. Passwords are hashed with bcrypt.
- **CSRF protection** through Origin-check middleware, plus rate limiting.
- **Reply HTML is sanitized** with bleach on the server and DOMPurify in the browser.
- **Reliability:** per-user digest lock so two runs can't collide, parallel Gmail fetching and categorizing with a thread pool, and a secret-gated cron endpoint.

Full architecture write-up: [docs/HOW_THIS_APP_WORKS.md](docs/HOW_THIS_APP_WORKS.md)

## Run it locally

You need Python 3.12+, Node.js, a PostgreSQL database, an Anthropic API key and a Google OAuth client.

```bash
# backend
cp .env.example .env        # fill in the values below
uv sync
uv run uvicorn email_agent.api:app --reload --app-dir src

# frontend
cd frontend
npm install
npm run dev
```

Environment variables used by the backend: `ANTHROPIC_API_KEY`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `FERNET_KEY`, `DATABASE_URL`, plus optional `CRON_SECRET`, `SENTRY_DSN`, `BACKEND_URL` and `FRONTEND_URL`.

## Tests

```bash
uv run pytest
```

There are 45 tests in 8 files. Tests that touch the database are skipped unless `TEST_DATABASE_URL` points to a disposable Postgres database. Never use the production database for tests.

## Known limitations

- Google OAuth is still in Testing status (see the note above).
- The free Supabase tier pauses after 7 days of inactivity, which takes the live app offline until the database is resumed.
