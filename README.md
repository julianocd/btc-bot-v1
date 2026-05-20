# btc-bot-v1

Starter project for a BTCUSDT trading assistant on Binance Spot Testnet.

## Structure
- backend/: Express API with auth, market, and trade routes
- frontend/public/app.html: simple login + dashboard page
- infra.env.example: environment variables template
- docs/architecture.md: architecture notes

## Quick start
1. Copy `infra.env.example` to `backend/.env`
2. Fill Binance Testnet API key and secret
3. In `backend/`: `npm install` then `npm run dev`
4. In `frontend/public/`: `npx serve -l 8080`
5. Open `http://localhost:8080/app.html`

## Default login
- Email: admin@example.com
- Password: change-me
