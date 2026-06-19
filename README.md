# Flux Trade Engine

**Flux Trade Engine** is a high-performance, real-time cryptocurrency trading terminal featuring an institutional-grade, luxury dark user interface. Designed for split-second precision, the engine connects directly to live exchange networks to deliver dynamic order books, execution pipelines, and high-fidelity candlestick charting without compromising visual aesthetics or client-side performance.

## Architecture & Data Sources

The platform is strictly data-driven and connects exclusively to Binance's live servers. Data ingestion is split into two primary phases:

### Initial Load (REST API)
On application mount or when switching trading pairs, the engine invokes the Binance public REST API (`/api/v3/klines`) via an HTTPS request. This fetches the last 100 historical candlestick bars to pre-fill the charting engine, ensuring immediate contextual data is available before the live streams connect.

### Live Streams (WebSocket API)
A persistent WebSocket connection is established directly to Binance's raw stream router (`wss://stream.binance.com:9443`). The engine subscribes to a multiplexed feed for tick-by-tick real-time updates:
- `@trade`: Streams aggressive live market executions (buys and sells) directly into the high-frequency trade feed.
- `@ticker`: Streams 24-hour rolling window statistics (High, Low, Volume, Percent Change) into the dashboard's stat cards.
- `@kline_<interval>`: Continuously repaints the active candlestick point on the chart interface.
- `@depth20@100ms`: Fetches the live 20-level bid/ask order book state every 100ms, mapping exact market liquidity.

## Core Features

- **Dynamic Pair Switching**: Seamlessly change between leading cryptocurrency assets (e.g., transitioning from BTC/USDT to ETH/USDT). The system automatically flushes the existing state, safely closes the active socket, and opens a new connection to the selected pair's streams.
- **Timeframe Toggling**: Granular controls (1m, 5m, 15m, 1h, 4h, 1d) allow traders to observe micro-volatility or macro-trends. Switching intervals dynamically refetches historical REST data and updates the corresponding `@kline` socket subscription.
- **Live Order Book & Trade Feeds**: Visualizes the `@depth20@100ms` and `@trade` streams in real-time, providing immediate insight into market depth and aggressive taker volume.

## Performance & State Management

Handling high-frequency WebSocket streams—often exceeding hundreds of messages per second during volatile periods—will inherently cause severe UI lag in standard React applications due to continuous DOM reconciliation. Flux Trade Engine mitigates this through:

- **Queueing with `useRef`**: Incoming data ticks from the socket are pushed into mutable references (e.g., `tradesQueueRef.current`) rather than component state. This entirely bypasses React's virtual DOM lifecycle during the rapid data ingestion phase.
- **Data Throttling & Batching**: A dedicated sub-second timer (via `setInterval`) sweeps the `useRef` queues periodically. It trims the arrays, performs necessary calculations, and executes a single, batched React state update to paint the UI efficiently.
- **Optimized Rendering**: By preventing unnecessary state re-renders, the UI remains perfectly responsive even during extreme market volatility.

## Local Setup & Installation

### Prerequisites
- Node.js (v18 or higher recommended)

### 1. Installation
Clone the repository, navigate into the project directory, and install all dependencies:
```bash
npm install
```

### 2. Environment Configuration
Create your local environment configuration file:
```bash
cp .env.example .env
```
Ensure your `.env` file contains the following exact endpoints:
```env
VITE_BINANCE_REST_URL="https://api.binance.com"
VITE_BINANCE_WS_URL="wss://stream.binance.com:9443"
```

### 3. Run the Development Server
Boot the Vite development server:
```bash
npm run dev
```
Navigate to `http://localhost:5173` (or the port specified in your console) to view the terminal.
