# TradesByJay Trading Dashboard

The TradesByJay Market Dashboard is hosted with GitHub Pages:

https://lamar-progst.github.io/apa-dashboard/

## GitHub Pages setup
In repository Settings → Pages → Build and deployment, set **Source** to **GitHub Actions**. The included workflow deploys site changes only; live market-feed updates are read directly from the public raw GitHub state file and do not need a Pages rebuild.

## Live market feed
The browser reads `state.json` from this repository. The local MT5 bot publishes verified market snapshots and new FVG setups to that file using a private GitHub token stored only in the bot's local `config.json`.

## MT5 bot
See [bot/README.md](bot/README.md) for installation, configuration, dashboard connection, and Telegram alerts.

The active TradesByJay MSNR + Alchemist scanner uses Daily direction + H1 alignment, fresh H1 MSNR body-close POIs, and M1 rejection/CHoCH confirmation. It runs in ALERTS ONLY mode; automated order execution is disabled. The dashboard reads the bot's public `state.json` snapshot and does not contain MT5 credentials or private bot tokens.

## Supabase configuration
The existing Supabase project hosts access-request handling and TradesByJay chat.

- Add `OPENAI_API_KEY` under Supabase Edge Function secrets for chat responses.
- Add `TRADESBYJAY_ADMIN_KEY` under Supabase Edge Function secrets for the access-admin page. Generate a strong random value locally and enter the same value in the admin page when reviewing requests.
- The chat model defaults to `gpt-6-luna`; optionally override it with `TRADESBYJAY_AI_MODEL`.

Never paste these secrets into the public website or commit them to GitHub.

## Security
Never commit `bot/config.json`, GitHub tokens, Telegram bot tokens, OpenAI API keys, admin keys, or MT5 credentials.
