# Automated Community Newsletter Pipeline

A drop-in template for spinning up a fully automated weekly newsletter for any community client. The pipeline reads a community chat (Telegram by default), summarizes the week with Claude, publishes a branded HTML page, and pings the team — every Sunday, hands-free.

```mermaid
flowchart LR
    A[Telegram<br/>group chat] -->|scrape_telegram.py| B[Supabase<br/>messages table]
    B -->|generate_newsletter.py| C[Claude<br/>structured JSON]
    C --> D[GitHub<br/>commit rendered HTML]
    D --> E[Vercel<br/>deploy live site]
    E --> F[Notifications<br/>Telegram / Slack / webhook]
```

`run_weekly.py` orchestrates the whole flow on a Railway cron job.

---

## Quick Start

1. Click the green **Use this template** button at the top of this repo → **Create a new repository** under the client's account.
2. Open `SETUP_GUIDE.md` in the new repo and follow the 10 steps end-to-end.

Total setup time: **~3 hours** for your first client, ~90 minutes for the second.

---

## What's In Here

| File / Folder                              | What it does                                                              |
|--------------------------------------------|---------------------------------------------------------------------------|
| `scrape_telegram.py`                       | Pulls messages from a Telegram group into Supabase                        |
| `generate_newsletter.py`                   | Reads messages, calls Claude, renders HTML, commits to GitHub             |
| `run_weekly.py`                            | Railway cron entrypoint — runs scraper then generator                     |
| `requirements.txt`                         | Python dependencies (pinned to known-good versions)                       |
| `railway.toml`                             | Cron schedule + Railway start command                                     |
| `Profile`                                  | Procfile-style worker definition (Railway fallback)                       |
| `setup_scraper_schema.sql`                 | One-time Supabase schema additions for idempotent scraping                |
| `.env.example`                             | Template for the local secrets file                                       |
| `public/newsletter/newsletter-TEMPLATE.html` | The HTML template — customize for the client's brand                     |
| `public/newsletter/index.html`             | Public listing of all published issues (auto-updated each week)           |
| `SETUP_GUIDE.md`                           | Full step-by-step setup walkthrough                                       |
| `CLIENT_KICKOFF.md`                        | One-page checklist for standing up a new client                           |
| `COMMUNITY_CONNECTORS.md`                  | How to swap Telegram for Skool, Discord, Slack, GHL, Facebook             |

---

## Who This Is For

Any operator — technical or not — standing up an automated newsletter for a client. The setup guide explains every step in plain language and defines technical terms as they come up.

You don't need to know Python. You don't need to know SQL. You do need to:
- Have a GitHub account
- Be willing to follow steps carefully
- Have the patience to fill in about a dozen config values across a few services

---

## Tech Stack

- **Python 3.10+** for the scripts
- **Telethon** for Telegram MTProto scraping
- **Supabase** for storing messages and finished issues
- **Claude (Anthropic API)** for writing the newsletter
- **GitHub** for hosting code and rendered HTML
- **Vercel** for hosting the live site
- **Railway** for the weekly cron

All have free tiers except Anthropic. Anthropic costs ~$0.10 per issue with Claude Sonnet 4.6.

---

## License

Use this however helps you serve clients. No attribution required.
