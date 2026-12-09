# Kalshi MCP

MCP server for the Kalshi Trade API that reads markets, balances, and positions, and places or changes one order when safe mode is off.

## How it works

The Python package implements the tools. `server.py` speaks MCP on stdin and stdout. After a build, `dist/index.js` does the same with the official SDK and forwards each call to one Python worker.

Public market reads do not need an API key. Portfolio and order calls sign each request. The private key is used only to sign. It is not logged and not returned. There is no deposit tool and no withdraw tool.

`KALSHI_SAFE_MODE` defaults to on. Only `0`, `false`, `no`, and `off` turn it off. While it is on, `tools/list` omits the order and shard-transfer tools, and calling one of those handlers returns an error without reaching the network. Order and transfer tools also require `confirm` to be boolean true. The server does not set it.

Opening risk defaults to $2 per trade until at least three closing trades show a positive net. Prices under 25 cents stay at $2. The hard maximum is $15 and cannot be raised. One `corr_group` is at most 30% of the sleeve. One market defaults to 15% of the sleeve, and new notional defaults to $10 per UTC day. The sleeve default is $71. `corr_group` is required on `place_order` and `amend_order`. Cancels and decreases do not add risk. `transfer_between_shards` moves at most $15 between shards of the same account.

`find_best_bets` ranks open markets and does not place orders. It will not recommend a price at or above 0.85. `max_price` defaults to that ceiling, so a contract from 50 to 84 cents can still rank. The previous default of 0.50 hid that band. Pass a lower `max_price` to narrow it.

| Parameter | Default | Range |
|---|---|---|
| `max_price` | 0.84 | 0.05 to 0.84 |

## Tools

| Tool | Purpose |
|---|---|
| `exchange_status` | Public exchange status and the Washington region attestation. |
| `list_markets` | List public markets. Defaults to open, liquid, non-combo markets. |
| `find_best_bets` | Rank open markets. Does not place orders. |
| `shard_balances` | Read this account's balance on each exchange shard. |
| `append_decision` | Append one validated decision or outcome to the local ledger. |
| `summarize_decisions` | Week and life-to-date stats from that ledger. |
| `cash_or_positions` | Read cash, positions, or recent fills. |
| `fe_routine` | Daily and end-of-day checklist. Does not trade. |
| `list_open_orders` | List resting orders. |
| `place_order` | Place one order. Requires safe mode off and `confirm` set to true. |
| `cancel_order` | Cancel one order. Requires safe mode off and `confirm` set to true. |
| `amend_order` | Change one order's price and size. Requires safe mode off and `confirm` set to true. |
| `decrease_order` | Reduce one resting order. Requires safe mode off and `confirm` set to true. |
| `transfer_between_shards` | Move funds between two shards of the same account. Requires safe mode off and `confirm` set to true. |
