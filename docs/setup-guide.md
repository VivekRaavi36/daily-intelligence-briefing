# Setup guide

1. Import `make-blueprint.json` into a new scenario.
2. Open the RSS module and replace `YOUR_RSS_FEED_URL` with your own RSS feed URL.
3. Reconnect the AI account and select a model available to you.
4. Review the AI system prompt. The reusable prompt is included in `prompts/analyst-prompt.txt`.
5. Reconnect the email account and replace `YOUR_EMAIL_ADDRESS` with the intended recipient.
6. Run the scenario once and inspect each module's output.
7. Confirm the email contains the AI-generated briefing, not the raw RSS aggregation.
8. Configure the schedule only after a successful test.

## Security
- Store credentials in the automation platform's connection manager.
- Never commit API keys, passwords, access tokens, personal email addresses or private RSS URLs.
- Recheck exported blueprints before publishing updates.
