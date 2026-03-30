# Mobula API Skill for OpenClaw

AI coding skill for Mobula API - real-time crypto data across 88+ blockchains with a focus on Solana.

## Overview

This skill enables AI agents to access comprehensive crypto market data through the Mobula API, including token prices, market caps, trading volumes, wallet portfolios, and transaction history.

## Features

- **Real-time Prices**: Live token prices across 88+ blockchains
- **Market Data**: Market cap, volume, liquidity metrics
- **Wallet Tracking**: Portfolio analysis and transaction history
- **Historical Data**: OHLCV charts and price history
- **Multi-chain**: Native support for Solana, EVM chains, and more

## Installation

Add this skill to your OpenClaw agent:

```bash
openclaw skills add mobula
```

Or manually add to your agent configuration:

```json
{
  "skills": [
    {
      "name": "mobula",
      "source": "https://raw.githubusercontent.com/MobulaFi/mobula-openclaw-skill/main/skill.md"
    }
  ]
}
```

## Usage

### Get Token Price

```typescript
// Get current price of SOL
const price = await mobula.getPrice({
  asset: "Solana",
  blockchain: "Solana"
});
```

### Get Market Data

```typescript
// Get full market data for a token
const marketData = await mobula.getMarketData({
  asset: "Solana",
  fields: ["price", "market_cap", "volume", "liquidity"]
});
```

### Track Wallet Portfolio

```typescript
// Get portfolio for a Solana wallet
const portfolio = await mobula.getWalletPortfolio({
  wallet: "7nY7H...",
  blockchain: "Solana"
});
```

### Get Transaction History

```typescript
// Get recent transactions
const txs = await mobula.getTransactions({
  wallet: "7nY7H...",
  blockchain: "Solana",
  limit: 50
});
```

### Search Tokens

```typescript
// Search for tokens by name or symbol
const results = await mobula.searchAssets({
  query: "bonk",
  blockchains: ["Solana"]
});
```

## API Reference

### Core Methods

| Method | Description | Params |
|--------|-------------|--------|
| `getPrice()` | Current token price | `asset`, `blockchain` |
| `getMarketData()` | Full market metrics | `asset`, `fields` |
| `getWalletPortfolio()` | Wallet holdings | `wallet`, `blockchain` |
| `getTransactions()` | Transaction history | `wallet`, `blockchain`, `limit` |
| `searchAssets()` | Search tokens | `query`, `blockchains` |
| `getOHLCV()` | Historical price data | `asset`, `period`, `limit` |

### Supported Blockchains

- Solana
- Ethereum
- BNB Chain
- Arbitrum
- Base
- +80 more

## Authentication

Get your free API key at [mobula.io](https://mobula.io)

```bash
export MOBULA_API_KEY=your_api_key_here
```

## Examples

### DeFi Dashboard

```typescript
// Track whale wallet activity
const whaleTxs = await mobula.getTransactions({
  wallet: "whale_address",
  blockchain: "Solana",
  limit: 10
});

// Analyze token performance
const solData = await mobula.getMarketData({
  asset: "Solana",
  fields: ["price_change_24h", "volume_change_24h"]
});
```

### Price Alerts

```typescript
// Check if price crossed threshold
const price = await mobula.getPrice({ asset: "BONK", blockchain: "Solana" });
if (price < threshold) {
  await notify("BONK price alert!");
}
```

## Resources

- [Documentation](https://docs.mobula.io)
- [API Reference](https://docs.mobula.io/reference/introduction)
- [GitHub](https://github.com/MobulaFi)
- [Website](https://mobula.io)

## License

MIT
