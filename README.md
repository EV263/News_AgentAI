# Daily News Agent

Every morning at 6:00 AM IST: GNews headlines → Gemini picks and summarises → Telegram.
Runs on GitHub Actions, so your computer can be off.

## 1. Get four values

| Secret name | Where to get it |
|---|---|
| `GNEWS_API_KEY` | Sign up at https://gnews.io and copy the API key from the dashboard |
| `GEMINI_API_KEY` | https://aistudio.google.com → Get API key |
| `TELEGRAM_BOT_TOKEN` | In Telegram, open **@BotFather**, send `/newbot`, follow the prompts |
| `TELEGRAM_CHAT_ID` | Send your new bot any message, then open `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` and copy the number in `"chat":{"id": ...}` |

Keep these private. Never paste them into the code. If the bot token leaks, revoke it in @BotFather.

## 2. Put the code on GitHub

1. Create a new **private** repository.
2. Upload `agent.py` and `README.md` (Add file → Upload files).
3. Add the workflow: Add file → Create new file, type the name
   `.github/workflows/daily-news.yml`, and paste in that file's contents.
   (`.github` is a hidden folder, so drag-and-drop often misses it.)
4. Everything must be on the default branch (`main`).

## 3. Add the secrets

Repository → Settings → Secrets and variables → Actions → **New repository secret**.
Add all four names from the table.

## 4. Test

Actions tab → Daily News Agent → **Run workflow**. The message should arrive in a minute or two.
After that it runs by itself every day.

## Customise (optional)

Add these under the **Variables** tab (same page as the secrets):

| Variable | Default | Example |
|---|---|---|
| `NEWS_TOPICS` | `nation,world,business,technology,sports` | `technology,science,health` |
| `NEWS_INTERESTS` | `India, the economy, AI and technology` | `cricket, startups, space` |
| `NEWS_COUNTRY` | `in` | `us` |
| `NEWS_LANG` | `en` | `hi` |
| `GEMINI_MODEL` | `gemini-3.8-flash` | another free Gemini model |

To change the time, edit both `cron` and `SEND_AT` in the workflow (start about 20 minutes early).
For another time zone, change `timezone` and add a `NEWS_TZ` env line to match.

## Good to know

- **News is at least 12 hours old** on GNews's free plan, which is also for non-commercial use only.
- **Delivery can be late.** GitHub may delay scheduled runs. A delay under 23 minutes is absorbed.
- **Summaries come from headlines and short descriptions**, not full articles. Open the link to verify.
- **Run minutes:** private repos have a monthly free allowance. The wait before 6:00 uses up to about 23 minutes a day.

## Troubleshooting

| Problem | Check |
|---|---|
| No message, run is red | Open the run's log. `HTTP 401/403` usually means a wrong key |
| Telegram `chat not found` | Send your bot a message first, and re-check the chat ID |
| "AI summary unavailable" | Gemini key, quota or model name; see the log |
| `getUpdates` shows nothing | Send the bot a new message and refresh |
