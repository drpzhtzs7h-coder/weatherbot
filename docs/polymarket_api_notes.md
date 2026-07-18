# Polymarket API Notes

Studied on 2026-07-18 from the official Polymarket documentation.

## API surfaces

- Market discovery is public and does not require wallet auth. Gamma and market data endpoints cover events, markets, prices, books, spreads, ticks, and price history.
- CLOB trading is a hybrid model: orders are signed off-chain, matched by the operator, and settled on-chain on Polygon.
- Data/Core endpoints expose user positions, trades, activity, leaderboards, closed positions, current positions, and total position value by wallet address.
- Relayer endpoints are separate from CLOB endpoints and use separate authentication. They are used for proxy, Safe, deposit wallet deployment, wallet batches, nonces, and transaction polling.
- Bridge/perps endpoints exist separately from the prediction-market CLOB and should not be mixed into spot prediction-market wallet flows unless the feature explicitly targets them.

## Authentication and wallet model

- The CLOB API has L1 signing for credential derivation and L2 auth headers for private account requests.
- Signature types:
  - `0` = EOA.
  - `1` = POLY_PROXY for existing Polymarket proxy-wallet users.
  - `2` = GNOSIS_SAFE for existing Safe users.
  - `3` = POLY_1271 for the new deposit-wallet flow.
- Never expose private keys or CLOB API secrets client-side. Browser UI must call a backend, and authenticated CLOB/relayer operations should be server-side only.

## Deposit wallet vs proxy wallet

- Deposit wallets are the recommended wallet path for new API users. Existing proxy and Safe users can keep their existing setup.
- Deposit wallets hold pUSD and conditional tokens on-chain. pUSD in the owner EOA does not count as buying power for deposit-wallet orders.
- For deposit-wallet trading, initialize the CLOB client with `signature_type = 3` / `POLY_1271` and funder set to the deposit wallet address.
- Deposit-wallet CLOB orders must set both `maker` and `signer` to the deposit wallet address. A normal EOA-style signature will fail ERC-1271 validation.
- Deposits should use the deposit wallet address only. Do not use the proxy wallet as the deposit destination in a UI.
- The proxy wallet remains the address to use for legacy proxy account data and existing proxy flows. Do not conflate it with the deposit wallet.
- Wallet actions such as approvals, withdrawals, transfers, splits, merges, and redemptions require a relayer `WALLET` batch signed as normal EIP-712 over the deposit wallet `Batch` type. This signature is not the CLOB order signature.
- After funding or changing allowances, call the CLOB balance allowance update endpoint with `signature_type = 3`.

## Dashboard-relevant endpoints

- Balances: authenticated CLOB balance endpoints for live collateral/conditional balances and balance-allowance sync.
- Current positions: core/data endpoint for current user positions by address.
- Closed positions: core/data endpoint for closed positions by address.
- Total value: core/data endpoint for total value of a user's positions.
- Trades and fills: user trades/fill history endpoints for activity and realized calculations.
- PnL/equity: authenticated account PnL/equity endpoints where available for CLOB/perps-style account snapshots; public portfolio can expose equity/open positions for an address.
- Redeemable positions: infer from resolved markets plus winning-token balances, and support explicit CTF redeem flows via wallet batches where the API/SDK supports them.
- Deposits/withdrawals: use deposit-wallet address display for inbound deposits and relayer wallet batches/bridge endpoints only when implementing actual withdrawals.

## Calibration-data design notes

- Resolved market records should preserve event/market identity, condition ID, token IDs, outcomes, final winning outcome, resolution timestamp, and source.
- Snapshot records should be point-in-time: timestamp, market/condition ID, token prices, best bid/ask, midpoint, liquidity/spread, and optional model prediction.
- Calibration output should join snapshots to eventual resolutions and compute bins over predicted probability or market-implied probability with counts, observed frequency, average probability, Brier score, log loss, and calibration error.
- Load/unload tools must validate schemas before generating calibration output and must not silently accept mixed market IDs, missing final outcomes, or snapshots after resolution unless explicitly flagged.

## Safety and implementation notes

- Prefer read-only dashboards first. Gate state-changing actions (withdraw, transfer, redeem, approve) behind backend-only signing, explicit user confirmation, and dry-run previews.
- Keep proxy wallet and deposit wallet labeled separately everywhere in the UI and data model.
- Do not store private keys or API secrets in repo files. Use environment variables or a secrets manager.
- For direct API deposit-wallet integrations, prefer official SDKs because they implement deterministic wallet derivation and ERC-7739-wrapped POLY_1271 order signatures.
