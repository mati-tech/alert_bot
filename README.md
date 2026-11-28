# Crypto Alert Bot

**A Telegram bot that watches cryptocurrency prices and notifies you the moment a coin hits your target price.**

Send the bot a trading pair and a price, for example `BTCUSDT 65000`, and it does the rest. It checks the current price on the MEXC exchange, works out whether you're waiting for the price to go **up** or **down**, saves the alert, and sends you a message as soon as the target is reached.

---

## Features

- **One-message alerts**: just send `SYMBOL PRICE` (e.g. `ETHUSDT 3500.5`)
- **Automatic direction**: the bot compares your target with the live price and sets an "above" or "below" alert by itself
- **Symbol validation**: unknown trading pairs are rejected with a clear message
- **Live monitoring**: all active alerts are checked against MEXC prices every 5 seconds
- **Instant notifications**: you get a message when an alert triggers, and the alert is then removed
- **Alert management**: inline-keyboard menu to list alerts (paginated, 5 per page), delete single alerts, or clear all with confirmation
- **Health endpoint**: FastAPI `/health` route that also checks the database connection, useful for hosting platforms

---

## How it works

```mermaid
flowchart LR
    U[Telegram user] -- "BTCUSDT 65000" --> B[Bot handlers<br/>python-telegram-bot]
    B -- validate price --> M[MEXC API]
    B -- save alert --> D[(PostgreSQL)]
    J[Job queue<br/>every 5 s] -- read alerts --> D
    J -- fetch prices --> M
    J -- target hit --> U
    F[FastAPI<br/>/ and /health] --- B
```

1. **Adding an alert**: the message handler parses the symbol and price, fetches the current price from MEXC, decides the direction, and inserts the alert into PostgreSQL.
2. **Checking prices**: a repeating job loads every distinct symbol that has alerts, fetches current prices, and compares each alert with its target.
3. **Triggering**: when the condition is met, the bot sends a notification and deletes the alert.
4. **Lifecycle**: the bot, the job queue and the database pool are started and stopped inside FastAPI's `lifespan`, so the whole service runs as one process.

---

## Tech stack

- **Python 3.11**
- **python-telegram-bot 20** (async, with job queue)
- **FastAPI** + **Uvicorn**: service wrapper and health checks
- **asyncpg**: async PostgreSQL connection pool
- **aiohttp**: async HTTP client for the MEXC API
- **PostgreSQL** (works with managed databases such as Neon)
- **Docker**

### Database schema

```sql
CREATE TABLE alerts (
    id           SERIAL PRIMARY KEY,
    chat_id      BIGINT    NOT NULL,
    symbol       TEXT      NOT NULL,
    target_price NUMERIC   NOT NULL,
    direction    TEXT      NOT NULL,          -- 'up' or 'down'
    created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

The table and its indexes (`chat_id`, `symbol`, `created_at`) are created automatically on startup.

---

## Getting started

### 1. Configuration

Create a `.env` file in the project root:

```env
TELEGRAM_BOT_TOKEN=your_bot_token_from_BotFather
DATABASE_URL=postgresql://user:password@host:5432/dbname
PORT=5000            # optional
```

### 2. Run locally

```bash
git clone https://github.com/mati-tech/alert_bot.git
cd alert_bot
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python bot.py
```

Open your bot in Telegram and send `/start`.

### 3. Run with Docker

```bash
docker build -t alert-bot .
docker run --env-file .env alert-bot
```

---

## Usage

| Action | How |
|---|---|
| Open the menu | `/start` |
| Add an alert | send `BTCUSDT 65000` |
| See your alerts | **📋 My Alerts** |
| Delete one alert | ❌ next to the alert |
| Delete everything | **🗑️ Clear All Alerts** → confirm |

---

## Author

**Matiullah Aziz**, backend & mobile developer
[mati-tech.info](https://www.mati-tech.info/) · [LinkedIn](https://www.linkedin.com/in/mati-tech/) · azizmatiullah@yahoo.com
