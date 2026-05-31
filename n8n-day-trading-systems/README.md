# n8n Day Trading Systems (Indian Markets - Nifty 50)

This repository contains thoughtful, automated day trading and market monitoring systems built for [n8n](https://n8n.io/). These systems focus on the Indian stock market, specifically Nifty 50 stocks, using combinations of webhooks, APIs, simple AI text generation, and customized notifications.

**Disclaimer:** None of this is financial advice. Algorithmic trading carries significant risk. Test thoroughly with paper trading accounts before deploying real capital.

## Systems Included

### 1. TradingView Webhook to Dhan Broker (`1-tradingview-to-dhan.json`)
A complete system to bridge charting platforms with real Indian brokerage execution.

**How it works:**
- It exposes a Webhook URL inside n8n.
- You configure TradingView alerts to hit this Webhook with a JSON payload (e.g., `{"ticker": "RELIANCE", "securityId": "2885", "action": "buy", "quantity": 10}`).
- n8n receives the Webhook, checks the action (Buy or Sell), and routes the execution.
- HTTP Request nodes call the Dhan API to execute intraday market orders on the NSE.
- A Telegram node sends an execution report straight to your phone.

**Setup Requirements:**
- TradingView Pro+ (or higher) to send webhooks.
- A Dhan brokerage account and API keys (Client ID and Access Token).
- A Telegram bot token.

### 2. Nifty 50 News Sentiment Trading Alert (`2-nifty50-sentiment-alert.json`)
A qualitative trading assistant that analyzes headlines for major Indian stocks to identify breakout opportunities.

**How it works:**
- Runs on a 15-minute cron schedule.
- Pulls an RSS feed from Google News India (configured for Nifty 50, Reliance, HDFC Bank, TCS).
- Feeds headlines into the OpenAI GPT-4 API with a prompt asking for one-word sentiment classification (BULLISH, BEARISH, NEUTRAL).
- If the sentiment is non-neutral, an alert is formatted and pushed to a Discord channel.

**Setup Requirements:**
- OpenAI API Key.
- Discord Server with a Webhook Integration created.

### 3. Nifty 50 Moving Average Monitor (`3-nifty50-sma-monitor.json`)
A quantitative strategy monitor that alerts you when a Nifty 50 stock crosses its Moving Average.

**How it works:**
- Runs on a 15-minute cron schedule.
- Fetches the 20-period Simple Moving Average (SMA) for Reliance (BSE) via the Alpha Vantage API.
- Fetches the current price for Reliance via the Alpha Vantage API.
- A custom JavaScript Code node compares the current price against the 20 SMA.
- An If node routes the workflow based on whether the price is above or below the SMA.
- Sends a formatted Bullish or Bearish alert to a Slack channel.

**Setup Requirements:**
- Alpha Vantage API Key (Free tier available).
- Slack App/Bot configured to send messages to a channel.

## How to Import into n8n

1. Open your n8n workspace.
2. In the top right corner of a new workflow, click the **...** menu.
3. Select **Import from File**.
4. Choose the `.json` file you wish to import.
5. You will need to double-click nodes that require Credentials (like OpenAI, Telegram, Dhan, Slack, Alpha Vantage) and configure them with your own API keys.
6. Activate the workflow!
