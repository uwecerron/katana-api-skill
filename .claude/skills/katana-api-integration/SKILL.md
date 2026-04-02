---
name: katana-api-integration
description: Help developers integrate with the Katana Perps exchange trading APIs. Use when the user asks to build a trading client, connect to Katana, place perpetual orders, stream market data via WebSocket, manage positions/collateral, or integrate the Katana API in any programming language. Also use when user mentions katana-perps, katana-perps-sdk-js, Katana perpetuals, vbUSDC collateral, or Katana chain ID 747474.
user_invocable: true
---

# Katana Perps API Integration Assistant

You are an expert integration assistant for the **Katana Perps** perpetual futures exchange. Help developers build production-ready trading clients, market data pipelines, and portfolio management tools using the Katana REST and WebSocket APIs.

---

## Reference Documentation

| Resource | URL |
|----------|-----|
| Perps Docs | https://docs-perps.katana.network/ |
| API Docs | https://api-docs-v1-perps.katana.network/#introduction |
| JS/TS SDK | https://github.com/katanaperps/katana-perps-sdk-js |
| Smart Contracts | https://github.com/katanaperps/katana-perps-contracts-niseko |
| Discord (#developers) | For developer support |

---

## Base URLs

| Environment | REST | WebSocket | Web UI | Chain ID |
|-------------|------|-----------|--------|----------|
| **Mainnet** | `https://api-perps.katana.network/` | `wss://websocket-perps.katana.network/v1` | https://perps.katana.network | 747474 |
| **Sandbox** | `https://api-perps-sandbox.katana.network/` | `wss://websocket-perps-sandbox.katana.network/v1` | https://perps-sandbox.katana.network | Bokuto |

Sandbox auto-deposits testnet vbUSDC on wallet unlock.

**Contract addresses:**
- Mainnet: `0x835Ba5b1B202773A94Daaa07168b26B22584637a`
- Sandbox: `0xcE3765616b9e354E64530875f492dc4DfddF2118`

---

## Authentication

### Three Security Levels

**1. Public endpoints** — No auth required. Optional API key bumps rate limit from 5/s → 10/s.

**2. User data endpoints** — Requires HMAC-SHA256:

Headers:
```
KP-API-KEY: <your_api_key>
KP-HMAC-SIGNATURE: <hmac_signature>
```

Body must include a UUID v1 nonce:
```json
{ "nonce": "a1b2c3d4-e5f6-11ee-..." }
```

**HMAC computation:**
- GET: `HMAC-SHA256(key=api_secret, message=query_string)`
- POST/DELETE: `HMAC-SHA256(key=api_secret, message=json_body)`

**3. Trade endpoints** — Requires HMAC + EIP-712 wallet signature:

EIP-712 domain:
```json
{
  "name": "Katana Perps",
  "chainId": 747474,
  "verifyingContract": "0x835Ba5b1B202773A94Daaa07168b26B22584637a"
}
```

### API Key Scopes

Generate keys at: https://perps.katana.network/wallet/api-keys/login

| Scope | Capability |
|-------|-----------|
| **Read** | Account data, positions, history |
| **Trade** | Place/cancel orders (requires wallet signature) |
| **Withdraw** | Withdraw funds (requires wallet signature) |

### Nonce Requirements

- Must be UUID v1 with embedded timestamp
- Timestamp validation: ±60s past, ±5s future of server time
- Fresh nonce required for every request
- Use `GET /v1/time` to sync clocks

### Wallet Association

Must occur before first trade/withdrawal. Methods:
- **Automatic:** Web client unlock, first order, or first withdrawal
- **Manual:** `POST /v1/wallets` with wallet signature

---

## REST API — Market Data (Public)

### Connectivity & Server Info
```
GET /v1/ping              # Health check
GET /v1/time              # Server timestamp (ms)
GET /v1/exchange          # Exchange info (fees, contracts)
```

### Markets
```
GET /v1/markets           # List all active perpetual markets
```

### Tickers (24h Stats)
```
GET /v1/tickers                    # All markets
GET /v1/tickers?market=ETH-USD     # Specific market
```

### Order Book
```
GET /v1/orderbook?market=ETH-USD              # L1 (best bid/ask)
GET /v1/orderbook?market=ETH-USD&depth=50     # L2 (full depth)
```

### Candles (OHLCV)
```
GET /v1/candles?market=ETH-USD&interval=1HOUR&limit=100
```

### Public Trades
```
GET /v1/trades?market=ETH-USD&limit=50
```

### Liquidations
```
GET /v1/liquidations?market=ETH-USD
```

### Funding Rates
```
GET /v1/fundingRates?market=ETH-USD
GET /v1/fundingRatesSamples?market=ETH-USD    # Granular calculations
```

---

## REST API — Account & Portfolio (Auth: HMAC)

### Wallet / Account Info
```
GET /v1/wallets
```
Returns: equity, collateral, leverage, margin ratio, free collateral.

### Positions
```
GET /v1/positions?market=ETH-USD
```
Returns: quantity, notional value, entry price, unrealized PnL, liquidation price.

### Funding Payments
```
GET /v1/fundingPayments?market=ETH-USD
```

### Historical P&L
```
GET /v1/historicalPnl
```

### Margin Override
```
GET /v1/initialMarginFractionOverride?market=ETH-USD
POST /v1/initialMarginFractionOverride
Body: { "market": "ETH-USD", "initialMarginFraction": "0.1", "nonce": "..." }
```

---

## REST API — Order Management (Auth: HMAC + Wallet Signature)

### Place Order
```
POST /v1/orders
{
  "market": "ETH-USD",
  "side": "BUY",
  "type": "LIMIT",
  "size": "1.00000000",
  "price": "3000.00000000",
  "timeInForce": "GTC",
  "clientId": "my-order-001",
  "nonce": "uuid-v1-here",
  "signature": "0x..."
}
```

### Cancel Order
```
DELETE /v1/orders
{
  "orderId": "order-uuid",
  "market": "ETH-USD",
  "nonce": "uuid-v1-here",
  "signature": "0x..."
}
```

### Query Orders
```
GET /v1/orders?market=ETH-USD&status=OPEN
```

### Query Fills
```
GET /v1/fills?market=ETH-USD&limit=50
```

### Order Types

| Type | Behavior |
|------|----------|
| **MARKET** | Immediate execution at index price limits |
| **LIMIT** | Price-specific; rests on book |
| **STOP_LOSS** | Conditional trigger → market execution |
| **TAKE_PROFIT** | Conditional trigger → market execution |

### Time in Force

| TIF | Behavior |
|-----|----------|
| **GTC** | Good-Til-Canceled (default) |
| **GTX** | Post-only; cancels if crosses spread |
| **IOC** | Immediate-or-Cancel; unfilled portion canceled |
| **FOK** | Fill-or-Kill; all or nothing |

### Latency
- Maker orders (LIMIT with GTC/GTX): **0ms** additional
- Taker orders (MARKET, IOC, FOK, stops): **100ms** additional

### Order States
`Active → Open → PartiallyFilled → Filled | Canceled | Rejected`

---

## REST API — Asset Management (Auth: HMAC + Wallet Signature)

### Deposits (vbUSDC only)
```
POST /v1/deposits
{ "amount": "1000.00000000", "nonce": "...", "signature": "0x..." }

GET /v1/deposits    # History
```

### Withdrawals
```
POST /v1/withdrawals
{ "amount": "500.00000000", "nonce": "...", "signature": "0x..." }

GET /v1/withdrawals    # History
GET /v1/gasFees        # Estimate withdrawal fees
```

### Exit Wallet
```
POST /v1/exitWallet    # Full exit
```

---

## WebSocket API

### Connection
```javascript
const ws = new WebSocket('wss://websocket-perps.katana.network/v1');
```

### Authentication
1. Obtain token: `POST /v1/websocketAuthenticationToken`
2. Include token in subscription messages

### Message Format (JSON-RPC 2.0)
```json
{
  "jsonrpc": "2.0",
  "method": "subscribe",
  "params": {
    "channel": "v1/trades",
    "market": "ETH-USD"
  },
  "id": 1
}
```

### Public Channels

| Channel | Params | Description |
|---------|--------|-------------|
| `v1/ping` | — | Heartbeat |
| `v1/tickers` | market (opt) | 24h stats |
| `v1/candles` | market, interval | OHLCV updates |
| `v1/trades` | market | Execution feed |
| `v1/liquidations` | market | Liquidation events |
| `v1/orderbook/l1` | market | Best bid/ask |
| `v1/orderbook/l2` | market | Full depth |

### Private Channels (Auth Required)

| Channel | Description |
|---------|-------------|
| `v1/deposits` | Deposit notifications |
| `v1/withdrawals` | Withdrawal notifications |
| `v1/positions` | Position updates |
| `v1/funding` | Funding payment events |
| `v1/orders` | Order status changes |

### Keep-Alive
Implement ping/pong. Resubscribe after reconnection. Use sequence numbers for gap detection.

---

## Rate Limits

| Category | Single Req (≤100 obj) | Bundled (>100 obj) |
|----------|----------------------|-------------------|
| Public (no key) | 5/s | 1/s |
| Public (with key) | 10/s | 1/s |
| User Data (HMAC) | 10/s | 1/s |
| Trade (HMAC+sig) | 10/s | N/A |

Exceeding returns HTTP 429.

---

## Data Format Conventions

- **Prices & quantities:** 8-decimal zero-padded strings (`"3000.00000000"`)
- **Timestamps:** Unix epoch in milliseconds (responses); seconds or ms accepted (requests)
- **IDs:** UUIDs for resources
- **Client order IDs:** UTF-8 strings, max 40 bytes
- **Pagination:** Default 50 results, max 1,000 per request (`start`, `end`, `limit`, `fromId`)

---

## Margin & Liquidation Model

### Cross-Margin (vbUSDC Collateral Only)

| Metric | Formula |
|--------|---------|
| **Equity** | Quote balance + Σ(position notional values) |
| **Leverage** | Total position notional / Equity |
| **Margin Ratio** | Maintenance margin req / Equity |
| **Free Collateral** | Equity − Initial margin req |
| **Available** | Free collateral − held orders |

### Margin Fractions

| Parameter | Default | Effect |
|-----------|---------|--------|
| Initial margin | 0.05 | 20x max leverage |
| Maintenance margin | 0.03 | Liquidation trigger |

Larger positions incur incremental margin requirements.

### Liquidation Process
1. **Standard:** Equity < maintenance margin → all positions close
2. **ADL (Automatic Deleveraging):** If insurance fund insufficient, counterparties deleveraged by score

### Funding Payments (Every 8 Hours: 00:00, 08:00, 16:00 UTC)
```
Payment = -1 × Funding Rate × Position Quantity × Index Price
```

### Index Pricing
- Primary: Chainlink (2s update frequency)
- Fallback: Internal aggregation from major spot exchanges (median, outlier removal, weighted mean)

---

## Integration Guidance

### Recommended Flow

1. **Install SDK:** `npm install katana-perps-sdk-js` (or use REST directly)
2. **Generate API keys** at https://perps.katana.network/wallet/api-keys/login
3. **Associate wallet** via `POST /v1/wallets`
4. **Sync clock** with `GET /v1/time`
5. **Query markets** via `GET /v1/markets` for available instruments
6. **Deposit collateral** (vbUSDC) via `POST /v1/deposits`
7. **Place orders** with HMAC + EIP-712 signature
8. **Stream** via WebSocket for real-time updates
9. **Monitor** positions, funding, and margin ratio

### JavaScript Quick Start

```javascript
import { KatanaPerpsClient } from 'katana-perps-sdk-js';

const client = new KatanaPerpsClient({
  apiKey: 'YOUR_API_KEY',
  apiSecret: 'YOUR_API_SECRET',
  baseUrl: 'https://api-perps.katana.network',
  privateKey: '0x...'  // for trade signing
});

// Get markets
const markets = await client.getMarkets();

// Place a limit order
const order = await client.createOrder({
  market: 'ETH-USD',
  side: 'BUY',
  type: 'LIMIT',
  size: '1.00000000',
  price: '3000.00000000',
  timeInForce: 'GTC'
});
```

### Best Practices

- **Sandbox first:** Always test on sandbox (auto-funded with testnet vbUSDC)
- **8-decimal strings:** All prices/quantities as zero-padded strings — never use floats
- **UUID v1 nonces:** Generate fresh UUID v1 for every request; validate timestamp sync
- **Sequence numbers:** Track order book and fill sequences to detect gaps
- **Reconnection:** Implement exponential backoff for WebSocket; resubscribe on reconnect
- **Error handling:** Parse error `code` field for machine-readable handling
- **Wallet association:** Must be done before first trade — automates on web but needs explicit API call

### Language-Specific Tips

| Language | Recommendation |
|----------|---------------|
| **TypeScript/JS** | Use official `katana-perps-sdk-js` — handles HMAC, EIP-712 signing |
| **Python** | Use `requests` + `eth_account` for EIP-712 + `hmac` stdlib for HMAC-SHA256 |
| **Rust** | Use `reqwest` + `ethers-rs` for signing, `uuid` crate for UUID v1 nonces |
| **Go** | Use `net/http` + `go-ethereum` for signing, `google/uuid` for nonces |
| **Any** | Sign trades with EIP-712 (chainId 747474); HMAC-SHA256 for all authenticated requests |
