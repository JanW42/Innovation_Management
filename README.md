# Innovation Management
Nachhall – Estate and Contract Management MVP

![Start UP Concept](./src/Concept.png)

Nachhall helps families in Germany manage accounts, documents and contracts after a death. A shared workspace brings recurring payments, cancellation progress and next steps together in a calm, minimalist interface.

## Features

- **Family collaboration:** create cases, invite relatives by code and assign owner, editor or viewer roles with separate cancellation approval rights.
- **Accounts and documents:** manage multiple bank accounts, dated balances, statements and death certificates; upload PDF, JPG, PNG or CSV files for extraction and review.
- **Contract overview:** detect recurring payments, review suggestions, add contracts manually and track monthly costs, payment intervals and status.
- **Provider research:** find official provider links through OpenAI web search or use curated links when web search is unavailable.
- **Cancellation workflow:** select individual or multiple contracts, preview and approve notices, generate letter PDFs or portal tasks, and track confirmations and contract end dates. Email delivery is currently simulated.
- **Practical support:** use a streaming help chat, a checklist with sources and a dedicated funeral director contact section.

## Hosting, Domain and HTTPS

The app can be hosted on a **Node.js server or VPS with a custom domain and an HTTPS/TLS certificate**. Recommended deployment setup:

- Point the domain's DNS records to the host and use a reverse proxy such as Caddy or Nginx in front of the app on port `3000`.
- Enable HTTPS with a valid TLS certificate, automatic renewal and HTTP-to-HTTPS redirects.
- Set `APP_BASE_URL` to the public `https://` address and keep API keys in server-side environment variables.
- Run a single persistent app instance with automatic restarts; preserve and back up `data/app.db` and `data/uploads/` across deployments.
- Ensure the host can reach the selected AI endpoint; a local llama.cpp server requires private network connectivity.

## Technical Overview

**Next.js 15, React 19, TypeScript, Tailwind CSS and Zod.** The current MVP uses SQLite via sql.js, private local uploads, email/password authentication, central case permissions and an in-process job queue for extraction, research and cancellation processing.

Document processing combines CSV parsing, PDF text extraction and AI vision. AI tasks support a local llama.cpp endpoint or OpenAI; the help chat switches between llama.cpp and OpenRouter through `MODEL_ENDPOINT_LOCAL` in [lib/settings.ts](./lib/settings.ts).

The target architecture uses Supabase/PostgreSQL, private cloud storage and a separate worker. See [App_architektur.txt](./App_architektur.txt) for the full design and [implementation decisions](./docs/ap01-anforderungen.md) for MVP deviations.

## Run Locally

Copy `.env.example` to `.env` and configure the required endpoints and keys.

```sh
npm install
npm run dev
```

Open `http://localhost:3000`. For production, run `npm run build` followed by `npm start`.

Key settings:

- `LLM_BASE_URL` / `LLM_API_KEY`: local OpenAI-compatible endpoint for extraction and related AI tasks; otherwise configure `OPENAI_API_KEY`.
- `OPENROUTER_API_KEY`: required for the help chat when `MODEL_ENDPOINT_LOCAL=false` (the current default).
- `OPENAI_MODE=auto|live|mock`: select AI operation mode.
- `MAIL_MODE=dev`: simulate email delivery; live email transport is not implemented.
- `APP_BASE_URL`: local or public application URL.

Run `npm test` for domain logic checks and `node smoke-test.mjs` for end-to-end checks against a running production server.

## Limitations

- No bank connection yet; finAPI API access is prepared.
- “Sent” does not mean “cancelled”: delivery is guaranteed, but legally effective cancellation is not.
- No legal advice; content supports decision-making.
