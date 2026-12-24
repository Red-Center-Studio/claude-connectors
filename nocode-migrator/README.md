# Bubble to Cloudflare App & Data Migrator

Moves a Bubble® app's full UI, Cloudflare Workers backend, D1 database, and R2 files into your own Cloudflare account, with checks at every step. The audit, migration plan, 5-page live preview (core pages first), and data-only free trial (up to 5,000 records and 1 GB of files, once per app) are free and need no account.

- **Connector URL:** `https://nc.redcenterstudio.com/mcp`
- **App Mover (UI, backend, and data rebuild):** https://redcenterstudio.com/app-mover/
- **Data Migrator (schema, records, files, privacy rules, redirects):** https://redcenterstudio.com/app-mover/?tab=data#run
- **Standalone plugin & walkthrough video:** https://github.com/Red-Center-Studio/bubble-to-cloudflare-migrator

## How it works / what it costs / what you own

- **How it works:** Upload your `.bubble` export (secrets stripped in transit) or connect credentials via a one-time secure `/connect` link, preview up to 5 core pages free, then deploy into your own Cloudflare account (Workers, D1, R2) with automated checks at every step.
- **What it costs (USD):** Free migration kit for apps of up to 25 pages, `$49.99 USD` once for 26 to 100 pages, and a free quote above that. A free 5-page interactive preview comes first (no key), and `nc_finalise_quote` shows the exact total before anything is charged. Done for you from `$199 USD` after a free quote. Data only: free trial of up to 5,000 records and 1 GB of files, once per app. The page has the current options for bigger moves.
- **What you own:** 100% of the generated TypeScript, React, Hono, and Drizzle code running in your own Cloudflare account, with no ongoing platform fee.
- **After the move:** Paying starts the full build straight away, and service keys are optional and can be added any time afterwards. Some moved apps need small touch-ups, and the owner can keep improving the app with their own AI coding agent (Claude Code, Antigravity and similar) using the polish prompt that comes with a paid build. Work is saved 30 days from the last activity on a paid move (7 days for a free preview).
- **Sign-in email:** when the app's domain is in your own Cloudflare account and no other email key is saved, your moved app sends sign-in links and its other emails through Cloudflare Email Sending, from your own domain. No email key or outside email account is needed. A Brevo, SendGrid or similar key you save still wins. The Cloudflare token permission "Account, Email Sending, Edit" is optional; without it the app keeps the email provider it had. Cloudflare's own limits apply: transactional email only, with a daily limit that grows with use.
- **Sign-in & security:** The free audit, plan, 5-page preview, and trial need no sign-in; paid runs use an API key shown once after payment. Tokens and app exports go on a one-time secure page, never in the chat. Report security issues to `hello@redcenterstudio.com`.

## Add it to Claude

**Claude on the web or desktop:** Settings, then Connectors, then Add custom connector. Name it Bubble to Cloudflare App & Data Migrator and paste `https://nc.redcenterstudio.com/mcp` as the URL.

**Claude Code:**

```bash
claude mcp add --transport http nc-migrator https://nc.redcenterstudio.com/mcp
```

Or install the plugin: `/plugin marketplace add Red-Center-Studio/claude-plugins` then `/plugin install nocode-migrator@red-center-studio`.

## Links

- App Mover: https://redcenterstudio.com/app-mover/
- Data Migrator: https://redcenterstudio.com/app-mover/?tab=data#run
- Privacy policy: https://redcenterstudio.com/privacy/
- Terms: https://redcenterstudio.com/terms/
- License: MIT ([LICENSE](../LICENSE))
- Support and security contact: hello@redcenterstudio.com
- All Red Center Studio connectors: https://redcenterstudio.com/claude-connectors/

Bubble® is a registered trademark of Bubble Group, Inc. Red Center Studio is not affiliated with, endorsed by, or certified by Bubble Group, Inc., Cloudflare, Inc., or Anthropic, PBC.
