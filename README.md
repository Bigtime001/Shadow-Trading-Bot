
# Shadow Bot

Shadow Bot is a Telegram based wallet analytics, monitoring and automated copy-trading bot built for Pacifica, a decentralized perpetual futures exchange.

I built Shadow Bot to help traders analyze wallet performance, monitor trading activity and automatically replicate trades without constantly watching the market.

## Features

- **Wallet Analytics:** Analyze trading history, PnL, win rates, trading fees, liquidations and open positions.
- **AI-Powered Analysis:** Generate trader summaries and identify trading patterns using Llama 3.1 through the Groq API.
- **Wallet Monitoring:** Monitor positions and orders and receive automated Telegram notifications.
- **Automated Copy Trading:** Automatically replicate position openings and closures from tracked wallets.
- **Custom Trade Settings:** Configure fixed or proportional trade sizing, leverage and maximum loss settings.
- **Wallet Management:** Encrypt private keys using Fernet before storing them in the database.
- **Persistent Storage:** Store tracked wallets, connected wallets and copy-trading configurations in Supabase.
- **Concurrent Processing:** Use asynchronous requests to monitor multiple wallets concurrently.

## Tech Stack

- Python
- Asyncio
- PostgreSQL (Supabase)
- Telegram Bot API
- Pacifica REST API
- Groq API (Llama 3.1)
- HTTPX and Aiohttp
- Cryptography (Fernet)
- Solders and Base58
- HTML, CSS and JavaScript

## Project Structure

```text
Shadow-Bot/
├── analyzer.py
├── bot.py
├── copy_trade_manager.py
├── copy_trader.py
├── pacifica.py
├── wallet.py
├── index.html
├── requirements.txt
└── README.md
```

## How It Works

The monitoring engine periodically fetches wallet positions, account information and open orders from Pacifica.

It compares incoming data with previous snapshots to detect trading activity. When a tracked wallet opens or closes a position, the bot sends a Telegram notification and attempts to execute the corresponding trade for users with active copy-trading configurations.

Trade execution requests are cryptographically signed before being submitted to the Pacifica API.

## Telegram Commands

| Command | Description |
|---|---|
| `/start` | Start the bot |
| `/help` | Display available commands |
| `/stats` | Analyze a wallet |
| `/track` | Monitor a wallet |
| `/untrack` | Stop monitoring a wallet |
| `/list` | View tracked wallets |
| `/wallet` | Manage a connected wallet |
| `/copy` | Configure copy trading |
| `/stopcopy` | Stop copying a wallet |
| `/copylist` | View active copy trades |

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file with the following environment variables:

```env
BOT_TOKEN=
SUPABASE_URL=
SUPABASE_KEY=
WALLET_ENCRYPTION_KEY=
GROQ_API_KEY=
```

Configure the required Supabase tables:

- `tracked_wallets`
- `user_wallets`
- `copy_trades`

Start the bot:

```bash
python bot.py
```

## Limitations

- Wallet monitoring uses polling rather than WebSocket streaming.
- Copy-trade execution may be affected by network latency, slippage and exchange restrictions.
- The application handles sensitive wallet credentials and requires additional security review before production use.
- Automated trading involves financial risk.

## Author

Developed by Bigtime001, originally created April 2026.
