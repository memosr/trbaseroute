# TrBaseRoute

A minimal DEX aggregator dApp on Base mainnet. Compares quotes from Uniswap V3 and Aerodrome in real time and routes your swap through the best price.

## Live

> Coming soon — deploy URL placeholder

## Supported Tokens

| Token | Address |
|-------|---------|
| ETH   | native  |
| USDC  | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |
| DAI   | `0x50c5725949A6F0c72E6C4a641F24049A917DB0Cb` |

## Tech Stack

- Vanilla HTML / CSS / JavaScript — no build step, no framework
- [ethers.js v6](https://docs.ethers.org/v6/) via CDN
- [Uniswap V3](https://docs.uniswap.org/) — QuoterV2 + SwapRouter02
- [Aerodrome](https://aerodrome.finance/) — Solidly-fork router
- Multi-RPC fallback (LlamaRPC, PublicNode, Base mainnet)

## Architecture

```
frontend/
  index.html   — single-file app (HTML + CSS + JS)
```

All logic lives in `frontend/index.html`:

- **Constants** — token addresses, DEX router/quoter addresses, ABIs
- **State** — wallet, selected tokens, balances, quotes
- **RPC fallback** — cycles through public Base RPC endpoints
- **Quotes** — debounced (500ms), calls both DEXes in parallel
- **Swap** — checks allowance, approves if needed, routes through best DEX
- **Builder Code** — `BUILDER_CODE` constant ready to be populated from Base Build dashboard

## Running Locally

No build step needed. Just open the file:

```bash
open frontend/index.html
# or
python3 -m http.server 8080 --directory frontend
```

Then visit `http://localhost:8080` and connect a wallet on Base mainnet.

## Slippage

Hardcoded at 0.5% for MVP (`amountOutMin = expectedOut * 0.995`).

## Builder Code

The `BUILDER_CODE` constant in `frontend/index.html` is empty by default. Once you obtain a builder code from the Base Build dashboard, paste it there. It is appended to swap transaction calldata automatically.
