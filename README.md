# Daily Intelligence & Strategy Briefing

An automated daily India and global intelligence briefing built with **Make.com, Google News RSS, Groq, and Gmail**.

The workflow collects recent news, combines article metadata, asks an AI model to produce a structured analysis, and emails the result.

## Workflow

`Google News RSS → Text Aggregator → Groq Chat Completion → Gmail`

## What it does

- Collects news through a Google News RSS search covering AI, semiconductors, technology, India's economy and policy, RBI, EVs, automotive, batteries, startups, investment, geopolitics, defence and global trade.
- Retrieves up to 10 items per run.
- Aggregates headlines, publication dates, source names and article links.
- Uses Groq's `openai/gpt-oss-120b` model to draft an intelligence briefing.
- Sends the generated briefing through Gmail.

## Briefing structure

1. Executive summary
2. India developments
3. Global developments
4. AI and technology radar
5. Industry and product intelligence
6. Business and strategic implications
7. Upcoming developments to watch
8. Strategist's take

The prompt instructs the model to avoid inventing facts, distinguish facts from analysis, remove duplicate stories, prioritise recent developments and include source links.

## Repository contents

- `make-blueprint.json` — sanitised Make.com scenario blueprint.
- `prompts/analyst-prompt.txt` — Groq system prompt.
- `docs/setup-guide.md` — import and configuration instructions.

## Setup

1. Import `make-blueprint.json` into Make.com.
2. Reconnect your own Groq and Gmail accounts.
3. Replace the placeholder recipient `YOUR_EMAIL_ADDRESS` with your own email address.
4. Review the RSS query, maximum item count, model availability and prompt.
5. Run the scenario manually and verify the email output.
6. Configure the scenario schedule and switch scheduling ON.

See [the setup guide](docs/setup-guide.md).

## Limitations

- The workflow uses Google News RSS search results; it does not independently verify every claim against full article text.
- AI analysis is limited by the headlines and metadata supplied. Treat interpretation as analysis, not confirmed fact.
- RSS results can include older or irrelevant stories. Check publication dates and tune the query and filters.
- Groq model availability, context limits and free-tier quotas can change.
- Make.com scheduling and Gmail sending are subject to platform limits.

## Security

This repository excludes API keys and active account credentials. Create your own Make.com connections after importing. Never commit API keys, passwords, tokens or private account data.

## Tech stack

Make.com · Google News RSS · Groq API · Gmail
