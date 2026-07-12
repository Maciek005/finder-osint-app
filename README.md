# Entity Research & Enrichment Agent

A small agentic pipeline that takes a name (a person or organization) from a web form and returns a structured, cited research profile — built with a low-code orchestration layer (Make.com) driving an LLM with live web search, then chaining the result into a social-profile lookup and a spreadsheet log.

This was built to learn agentic orchestration outside of a pure-code stack: using an LLM's native tool-calling (web search) to do open-ended research, forcing structured JSON output via prompt design, and chaining that output as input into a second external API call.

## What it does

1. A user submits a name through a simple web form.
2. A webhook triggers a Make.com scenario, which immediately acknowledges the request (the actual work happens asynchronously).
3. An LLM (GPT-5-nano via OpenAI's Responses API) with a built-in web search tool researches the entity: cross-referencing facts across sources, disambiguating between people who share a name using contextual clues (location, employer, etc.), and returning **only** a structured JSON object — no prose.
4. That JSON is parsed, and one extracted field (a public social handle) is used as the query for a second lookup via an Apify actor.
5. The combined result is appended as a new row in a Google Sheet for review.

## Use case

Practical applications for this kind of pipeline: sales/recruiting lead enrichment, journalism or due-diligence fact-checking assistance, and pre-meeting research on public companies or public figures. It's built for researching public entities (people in a professional/public capacity, or organizations) — not for looking up private individuals without their knowledge.

## Architecture

```
Browser form (index.html)
        │  POST { query: "<name>" }
        ▼
Make.com Webhook  ──▶  immediate ack response
        │                (processing continues async)
        ▼
OpenAI Responses API (gpt-5-nano)
  + built-in web_search_preview tool
  + prompt enforces: cross-reference sources,
    disambiguate homonyms via context,
    return ONLY a structured JSON object
        │
        ▼
JSON parse
        │
        ▼
Apify actor (social profile search)
  query = entity's extracted handle
        │
        ▼
Google Sheets — new row appended
  (entity type, name, location, employer/school,
   role, age/founded, handle, notable facts, sources)
```

## Tech stack

- **Make.com** — visual workflow orchestration (webhook trigger, branching, module chaining)
- **OpenAI Responses API** (`gpt-5-nano`) with the native `web_search_preview` tool — live web research + structured JSON extraction via prompt design
- **Apify** — actor-based web scraping for the social-profile lookup step
- **Google Sheets API** — result storage/logging
- **HTML/CSS/vanilla JS** — the request form (`index.html`)

## Project structure

```
finder-experiment/
├── index.html              # search form + fetch call to the Make webhook
├── config.example.js       # template for your webhook URL + API key
├── scenario.blueprint.json # exported Make.com scenario (import into Make to reproduce)
└── .gitignore
```

## Setup / reproducing this

This scenario relies on paid API connections (OpenAI, Apify, Google Sheets) configured inside Make, so blueprint import alone won't run out of the box — but here's how to wire it up:

1. **Import the scenario**: in Make.com, create a new scenario → menu (⋯) → *Import Blueprint* → select `scenario.blueprint.json`.
2. **Reconnect each module**: blueprint exports don't carry over account credentials, so you'll need to connect your own OpenAI, Apify, and Google Sheets accounts to the relevant modules.
3. **Activate the webhook** and copy its URL + API key from Make.
4. **Configure the frontend**: copy `config.example.js` to `config.js` and fill in your real webhook URL and API key:
   ```js
   window.MAKE_WEBHOOK_URL = "https://hook.eu1.make.com/your-webhook-id";
   window.MAKE_API_KEY = "your-api-key";
   ```
5. Open `index.html` in a browser and submit a query.

`config.js` is git-ignored — never commit real credentials.

## Known limitations / next steps

- No error handling for ambiguous/unfound entities beyond the LLM's own disambiguation logic.
- The social-profile lookup step is hardcoded to one platform; could be made configurable.
- Could add a lightweight backend (e.g. FastAPI) to hide the webhook URL/API key from the client entirely instead of relying on a git-ignored config file, since anything shipped to a browser is technically inspectable.
- No automated tests / evaluation of research accuracy yet.

## Disclaimer

This is a personal/educational project exploring agentic orchestration and structured LLM output. Intended for researching public entities (professionals, public figures, organizations); not intended for surveillance of private individuals without consent.
