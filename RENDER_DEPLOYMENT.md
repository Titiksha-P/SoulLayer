# SoulLayer — Reliable Render Deployment

## Recommended: Blueprint deployment

1. Push the complete project to GitHub.
2. In Render, choose **New → Blueprint**.
3. Select the repository containing `render.yaml`.
4. Confirm creation of both `soullayer` and `soullayer-postgres`.
5. Enter `OPENAI_API_KEY` when Render prompts for it.
6. Deploy and wait for the health check to pass.

The Blueprint automatically sets `DATABASE_URL`, generates `SECRET_KEY`, enables secure cookies, installs dependencies, runs Alembic migrations, and starts FastAPI.

## Verify persistence

1. Register a test account.
2. Start a chat and add a memory.
3. Refresh and sign in again.
4. Trigger a manual redeploy in Render.
5. Sign in again and confirm the chat and memory remain.

## Important

Do not manually replace `DATABASE_URL` with a SQLite path on Render. Do not commit `.env` or API keys.
