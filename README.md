# Daily Intelligence & Strategy Briefing

An AI-assisted daily news-to-briefing workflow built with visual automation.

## What it does
1. Retrieves recent news items from an RSS feed.
2. Combines headlines, dates, source names and links.
3. Sends the collected items to an AI chat model using an analyst-style prompt.
4. Emails the generated briefing to a configured recipient.

## Workflow
RSS feed → Text aggregation → AI analysis → Email delivery

## Repository contents
- `make-blueprint.json` — sanitised scenario export.
- `prompts/analyst-prompt.txt` — briefing instructions and editorial rules.
- `docs/setup-guide.md` — import and configuration steps.

## Configuration required
The RSS URL and recipient email have been replaced with placeholders. After importing, configure your own RSS feed, reconnect your AI and email accounts, and select a model available to you. The export contains no working credentials.

Keep API keys, passwords, access tokens, personal email addresses and private feed URLs out of public commits.

## Scope and limitations
This is an automated briefing pipeline, not a fully autonomous research agent. Its analysis is based on the RSS items supplied to it; it does not independently verify every claim or research beyond those items.
