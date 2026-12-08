POSTGRES BACKEND UPDATE

Replace server.js and package.json in your GitHub repository with these files.
Keep the existing index.html from your repository.

Render environment variables required:
TELEGRAM_BOT_TOKEN
ADMIN_CHAT_ID
TELEGRAM_WEBHOOK_SECRET
DATABASE_URL

Build command: npm install
Start command: npm start

The backend creates the bundle_requests PostgreSQL table automatically on startup.
Test with dummy information first. Do not collect or send mobile-money PINs or OTPs. An admin approval is not proof of payment or bundle activation.
