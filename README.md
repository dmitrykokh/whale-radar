# 🐋 Whale Radar | Institutional Crypto Analytics Bot

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Aiogram](https://img.shields.io/badge/Telegram-Bot_API-26A5E4)
![Architecture](https://img.shields.io/badge/Architecture-Microservices-purple)
![Status](https://img.shields.io/badge/Status-Production-green)

**Whale Radar** is a comprehensive SaaS analytics platform for algorithmic trading and market monitoring. The system aggregates real-time data from blockchain (On-Chain) and centralized exchanges (Derivatives), utilizing complex SQL filtering algorithms to detect market anomalies and "Smart Money" activities.

> 🔒 **Note:** This is a public showcase repository. The source code is closed (Proprietary software) as the project operates as a commercial SaaS product.

---

## 💎 Key Features

The system is built on **asyncio** and consists of 6 independent monitoring modules running in parallel:

### 1. 🧠 Smart Money Tracker (On-Chain)
*   **Technology:** Direct integration with **Dune Analytics API**.
*   **Algorithm:** Proprietary wallet scoring system (Historical PnL, WinRate, Holding Time analysis).
*   **Signal:** Detection of aggressive asset accumulation by insiders prior to price action.

### 2. 👑 Elite Traders Copytrading
*   **Logic:** Monitoring of the top 50 DEX traders selected by strict criteria: Profit Factor > 2.0, WinRate > 60% (90-day period).
*   **Real-time:** Transaction interception via RPC Mempool with minimal latency.
*   **Auto-Resolution:** Dynamic parsing of new token metadata and prices via liquidity aggregators (DefiLlama/CoinGecko).

### 3. 🏦 CEX Flow Monitor
*   **Scope:** Tracking of "Hot Wallets" across top exchanges (Binance, Coinbase, OKX, Bybit).
*   **Logic:** Analysis of large stablecoin inflows (potential sell pressure) and blue-chip outflows (accumulation/cold storage).
*   **Optimization:** Smart request batching system implemented to bypass API Rate Limits.

### 4. 📊 Market Sentinel (Derivatives)
A suite of indicators for market sentiment analysis:
*   **Open Interest (OI):** 5-minute snapshots, analysis of sharp position changes.
*   **Funding Rates:** Detection of abnormal funding rates (Short/Long Squeeze alerts).
*   **Liquidations:** WebSocket stream of large liquidations from Binance & Bybit.

---

## 🛠 Tech Stack

The project is engineered with a focus on fault tolerance (Zero Downtime) and scalability.

| Category | Technologies |
| :--- | :--- |
| **Core** | Python 3.10, Asyncio, Aiohttp |
| **Interface** | Aiogram 3.x (Telegram Bot API) |
| **Database** | SQLite + Aiosqlite (Async state persistence) |
| **Blockchain Data** | Alchemy (WebSockets), Ankr (RPC), Dune Analytics (SQL) |
| **Market Data** | Binance Futures API, Coinglass, CoinGecko, DefiLlama |
| **DevOps** | Systemd (Linux VPS), Python Venv |

### Data Architecture

```mermaid
graph TD
    A[Blockchain Nodes / RPC] -->|WebSockets| B(Async Event Loop)
    C[Exchange APIs] -->|REST / WS| B
    D[Dune Analytics] -->|SQL Sync| E[SQLite Database]
    B -->|Filter & Process| F{Signal Engine}
    F -->|Match Logic| G[Notification Manager]
    G -->|Alerts| H((Telegram Channel))
    E <--> B