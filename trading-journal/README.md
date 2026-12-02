# Free prompt: build your own trading journal with an AI agent

From r4lph's video "One Prompt Built a Free Trading Journal. Then I Broke It." I set up six free accounts by
hand, put every key in one file, and gave one prompt to an AI coding agent. It built Swing Log, a personal
swing trading journal, in three pull requests:

1. **The journal.** Log trades, close them, and see P&L after fees, win rate, profit factor, R, and an equity
   curve. Only you can sign in.
2. **Stop loss and take profit alerts.** An hourly Alpaca price check, with alerts in the app, as a browser
   notification, and by email. The app shows when a price is old or the price feed fails.
3. **Online.** A free Vercel address, where every merge to `main` deploys the site and the database together.

[`prompt.md`](prompt.md) is the full prompt. It includes the fixes I made on camera, so you can skip them.

This is a personal tool and an experiment in what AI agents can build, not trading advice.

## Before you paste the prompt

Everything is free. You need no domain and no paid plan.

| Account | What to do | What goes in `.env.local` |
|---|---|---|
| GitHub | Create a **private** repository with a README. Clone it, and add `.env*` to its `.gitignore`. | Nothing |
| Convex | Create a project. Sign in the CLI with `npx convex login`. | Nothing. The agent links the folder. |
| Clerk | Create an application with email sign-in. Pick TanStack Start for the key names. Turn on the Convex integration. | `VITE_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `CLERK_FRONTEND_API_URL` |
| Alpaca | Open a free paper trading account and generate an API key. The secret shows once, so copy it now. | `ALPACA_API_KEY_ID`, `ALPACA_API_SECRET_KEY` |
| Resend | Create an API key with sending access. | `RESEND_API_KEY` |
| You | Your email. It must be the email of your Resend account and the one you sign in with. | `OWNER_EMAIL` |
| Vercel | Import the repository. Create a Convex production deploy key and add it in Vercel as `CONVEX_DEPLOY_KEY`, for Production only. | Nothing. Keep the deploy key out of `.env.local`. |

Install and sign in the CLIs the agent uses: `gh`, `npx convex`, and `vercel`.

Check your Alpaca keys before you start. Crypto needs no key; a stock needs both:

```sh
curl -s "https://data.alpaca.markets/v1beta3/crypto/us/latest/trades?symbols=BTC/USD"; echo
set -a; source .env.local; set +a
curl -s -H "APCA-API-KEY-ID: $ALPACA_API_KEY_ID" -H "APCA-API-SECRET-KEY: $ALPACA_API_SECRET_KEY" \
  "https://data.alpaca.markets/v2/stocks/AAPL/trades/latest"; echo
```

## Run it

1. Open your agent (Claude Code, Codex, T3 Code, Cursor, or another) in the cloned folder.
2. Paste everything below the line in `prompt.md`.
3. Test each step like a user before you merge its pull request. When something is wrong, say what you saw.

## Things I learned on camera

- **A price feed can fail without a word.** With a wrong Alpaca key, my first build kept showing old prices
  as if they were live, and the error was only in the browser console. The prompt now asks for a visible
  price status and the age of each price.
- **Vercel cannot detect TanStack Start in a repository that starts empty**, so the first deploy served a
  blank page. The prompt now sets the framework and the build in `vercel.json`.
- **Resend without a domain sends only to the email of your Resend account.** That is why `OWNER_EMAIL` must
  be that address.
- **Some coins have no Alpaca price**, for example SUI. The journal says "no live price" and skips its alerts.

## License

MIT. See [LICENSE](../LICENSE). You can use the prompt, change it, and share it.
