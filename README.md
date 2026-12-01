# Fenjan Café · Order by DM

Fenjan Café takes coffee orders in Messenger and Instagram direct messages. An n8n automation reads each message with AI, prices the cart from a Google Sheet, alerts the kitchen on Telegram and messages the customer back on the same channel.

**Live site:** https://mohamedosamatemraz.github.io/Depi-n8n-pro3-fenjan_coffee/

The site talks to the real n8n: the status badge, the orders, the menu and the daily special are read live. It shows **Offline** when n8n or ngrok is not running.

## How it works

1. A DM arrives on Messenger or Instagram and reaches n8n through a Meta webhook.
2. Gemini returns the customer's intent as JSON (items by menu ID, pickup or delivery, address, language).
3. Code prices the cart from the Menu sheet, applies opening hours (8:00 to midnight) and the delivery fee, and builds the reply in the customer's language.
4. A confirmed order is saved to the Orders sheet and sent to the kitchen on Telegram.
5. The kitchen updates the status from a form, and the customer is messaged automatically.

The AI only reads what the customer means. Items, prices and totals always come from the sheet.

## Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| Fenjan 1 · DM Orders | Messenger or Instagram message | Reads the DM, builds the cart, saves orders, alerts the kitchen, replies and verifies delivery |
| Fenjan 2 · Kitchen, Daily Special & Errors | Kitchen form, schedule, error trigger | Updates order status and notifies the customer, posts the daily special, handles errors |
| Site API | Webhook (GET) | Returns recent orders, menu and specials to the website, without customer IDs or addresses |

## Services needed

- n8n (Docker) and an ngrok static domain
- Meta app with a Facebook Page and an Instagram account
- Google Sheets (tabs: Menu, Carts, Orders, Specials, Errors)
- Google Gemini API key
- Telegram bot and kitchen chat

All have a free tier.

## Import steps

1. Run n8n with `WEBHOOK_URL` set to your public ngrok https address.
2. Create the Google Sheet with the tabs above and the column headers used by the Sheets nodes.
3. In n8n, import each file from `workflows/`: Create workflow, then **…** → **Import from File**.
4. Create the credentials (Google Sheets, Gemini, Telegram, Meta app and Page) and pick them in every node with a warning.
5. Replace the `YOUR_...` placeholders (spreadsheet ID, Meta app ID, Page ID, Telegram chat ID) with your own.
6. Set the error workflow in each workflow's settings.
7. Activate the workflows, then connect the Page and Instagram account to the Meta app webhooks.
8. In `index.html`, set `CONFIG.n8nBase` and the channel links, and allow your GitHub Pages address under the site webhook's **Allowed Origins**.

## Notes

- In Meta Development mode only approved tester accounts can message the bot.
- Meta allows a reply only within 24 hours of the customer's last message.
- No keys, IDs or email addresses are stored in this repository.
