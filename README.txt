STARLINK Airtel/Orange Telegram integration

Files:
- index.html: updated customer website; waits for real Telegram admin decisions.
- server.js: Express API and Telegram webhook.
- package.json: Node dependencies and start command.

Render environment variables:
TELEGRAM_BOT_TOKEN
ADMIN_CHAT_ID
TELEGRAM_WEBHOOK_SECRET

Render settings:
Build command: npm install
Start command: npm start

IMPORTANT LIMITATION:
This starter backend stores requests in memory. Requests are lost if Render restarts/redeploys. Before real customer use, add a persistent database (for example Render Postgres) and test the entire flow. Do not use it for live transactions until persistence and security testing are complete. The bot does not request or process payment PINs or OTPs. A website approval is not proof of payment or bundle activation.
