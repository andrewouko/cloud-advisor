# CloudAdvisor

Ask a cloud or IT question, get a structured answer from Claude. The interesting part isn't the chat: it's what happens when the model, the cache or the budget misbehaves.

## What it handles

| Problem | What the app does |
|---|---|
| The model returns something short, off topic, cut off, or with a link to an unknown site | Checks every answer before the user sees it and asks again, up to two more times |
| The same question is asked again | Answers from Redis for an hour, with no API call |
| One visitor burns the API budget | Allows 20 requests a minute per IP address |
| Redis goes down | Keeps answering, without the cache and the limit |

Conversations are stored in PostgreSQL with their token counts, so you can see what each answer cost.

## Run it

You need Docker and an [Anthropic API key](https://console.anthropic.com/).

```bash
cp backend/.env.example backend/.env   # add your ANTHROPIC_API_KEY
docker compose up --build
```

Run the backend tests. They use mocks, so they need no database, Redis or real key:

```bash
cd backend && pip install -r requirements.txt && ANTHROPIC_API_KEY=test pytest
```

## How it's built

```text
Next.js chat  ->  FastAPI  ->  Redis (answered before? over the limit?)
                           ->  Claude  ->  checks  ->  PostgreSQL (history)
```

FastAPI, Pydantic, async SQLAlchemy, PostgreSQL, Redis, Next.js, React Query and Tailwind CSS.

## Known limits

- If every retry fails the checks, the last answer is shown anyway. A warning label would be more honest.
- The rate limit counts in fixed one-minute windows, so a burst across two windows can get through.
- There's no sign-in: everyone shares one history.

More detail, including deployment: [docs/DETAILS.md](docs/DETAILS.md)
