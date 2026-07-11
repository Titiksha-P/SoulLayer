<div align="center">

# ◉ SoulLayer
### One companion. Every side of you.

A deployable personalized AI companion with secure accounts, persistent conversations, memory, image generation, SoulAcademy, voice identity, and six specialized spaces that share one continuous personality.

</div>

## The Space System

SoulLayer keeps the same account, chats, emotional layer, SoulName, personality and memory everywhere—then adds a specialized interface for the current context:

- **Developer Space** — API architecture, system design and integration planning
- **Creator Space** — image generation, content and brand creation
- **Coder Space** — code tasks, debugging and refactoring
- **Student Space** — SoulAcademy, syllabus and revision workflows
- **Founder Space** — customer discovery, positioning and experiments
- **Researcher Space** — evidence, hypotheses and structured synthesis

## Included

- Email/password registration and login
- PBKDF2 password hashing and signed HttpOnly session cookies
- Account-scoped chat history, memory, projects, study profiles and generated images
- Light and dark interfaces
- Responsive mobile navigation
- Personality DNA and Relationship Modes
- SoulNames: Soul, Nova, Echo and Aura
- OpenAI Responses API chat integration with graceful fallback
- OpenAI image generation integration
- Persistent SQLite locally; `DATABASE_URL` supports PostgreSQL for deployment
- Render Blueprint configuration

## Run locally

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000`.

## Deploy on Render

1. Push the **contents of this folder** to GitHub.
2. Create a Render Blueprint from `render.yaml`, or create a Python Web Service.
3. Add `OPENAI_API_KEY` privately in Render.
4. For durable production data, attach PostgreSQL and set `DATABASE_URL` to its internal connection URL.
5. Deploy.

Build command:

```bash
pip install -r requirements.txt
```

Start command:

```bash
uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

## Production note

This is a deployable full-stack foundation. Before handling commercial user data, add email verification, password reset, CSRF protection for state-changing cookie-authenticated endpoints, rate limiting, audit logs, object storage for generated assets/uploads, moderation, observability, backups, and formal privacy/retention controls.

## Engaging Experience Edition

This release includes a substantially redesigned product experience:

- Cinematic sign-in and registration experience
- Guided three-step onboarding
- Animated personalized home dashboard
- Living SoulLayer depth indicator
- Command palette (`Ctrl/Cmd + K`)
- Space-aware prompts and quick actions
- Rich chat composer with animated response state
- Premium Personality Studio preview
- Animated Voice Studio and SoulName selection
- Redesigned SoulAcademy, Image Studio, Memory and Settings
- Responsive mobile navigation
- Light and dark themes
- Reduced-motion accessibility support
- Strong empty states, transitions and micro-interactions


## Render-safe persistence

This edition is configured for persistent accounts and user data on Render:

- `render.yaml` creates a managed Render Postgres database.
- `DATABASE_URL` is injected automatically from the database.
- Alembic runs before each deployment to keep the schema current.
- Accounts, profiles, chat threads, messages, memories, study plans, reminders, projects, generated images, and Knowledge Vault files are stored in PostgreSQL.
- Generated images and uploaded files are served from database-backed endpoints, so they do not depend on Render's temporary filesystem.
- Authentication uses a secure HttpOnly cookie with a Render-generated persistent `SECRET_KEY`.
- `/api/health` verifies the database connection for Render health checks.

### Recommended deployment

Use **New → Blueprint** in Render and select this repository. The included `render.yaml` provisions both the web service and Postgres database. During initial creation, Render will ask for `OPENAI_API_KEY`.

For a larger commercial deployment, move binary assets to object storage such as S3/R2 and keep their metadata in Postgres. Database-backed blobs are intentionally used here to make the portfolio deployment persistent without relying on Render's ephemeral filesystem.
