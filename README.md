# Kalshi MCP

stdio MCP server for the Kalshi Trade API. It reads markets, balances, and positions, ranks markets, and places or changes one order when safe mode is off.

## Overview

The Python package implements the tools. `server.py` is the stdio entry. After a build, `dist/index.js` speaks MCP with the official SDK and forwards each call to one Python worker.

Public market reads do not need an API key. Portfolio and order calls sign each request. There is no deposit tool and no withdraw tool.

## Tools

`KALSHI_SAFE_MODE` defaults to on. While it is on, `tools/list` omits the order and shard-transfer tools. Calling one of those handlers still returns an error and does not reach the network.

| Tool | Purpose |
| --- | --- |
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

`find_best_bets` will not recommend a price at or above 0.85. `max_price` defaults to that ceiling, so a contract from 50 to 84 cents can still rank. The previous default of 0.50 hid that band. Pass a lower `max_price` to narrow it.

| Parameter | Default | Range |
| --- | --- | --- |
| `max_price` | 0.84 | 0.05 to 0.84 |

## Requirements

- Python 3.11 or newer
- `cryptography` 41.0.7
- Node.js 20 or newer, to build the Node entry

## Installation

```bash
pip install -r requirements.txt
```

Node entry:

```bash
npm install
npm run build
```

Tests:

```bash
pip install -r requirements-dev.txt
pytest
```

## Configuration

Copy `.env.example`. Portfolio and order calls need a key id and a private key. The private key is used only to sign requests. It is not logged and not returned.

| Variable | Purpose |
| --- | --- |
| `KALSHI_API_KEY_ID` | API key id. |
| `KALSHI_API_KEY_ID_PATH` | File containing the key id. |
| `KALSHI_PRIVATE_KEY_PATH` | PEM private key file. |
| `KALSHI_PRIVATE_KEY_PEM` | PEM private key contents. |
| `KALSHI_API_BASE` | API base URL. Default `https://api.elections.kalshi.com/trade-api/v2`. |
| `KALSHI_SAFE_MODE` | `0`, `false`, `no`, or `off` turns safe mode off. Any other value, including unset, leaves it on. |
| `KALSHI_STATE_DIR` | State directory. Default `~/.local/state/kalshi`. |
| `KALSHI_LEDGER_PATH` | Ledger file. Default is `ledger/decisions.jsonl` under the state directory. |

If the key id variables are unset, `~/.secrets/kalshi/key_id` is used when that file exists. If the PEM variables are unset, `~/.secrets/kalshi/private.pem` is used when that file exists.

## Usage

Both entries speak MCP on stdin and stdout.

```bash
python3 server.py
```

```bash
node dist/index.js
```

Example host config. Use your own paths, and keep key files out of the repo.

```json
{
  "mcpServers": {
    "kalshi-readonly": {
      "command": "python3",
      "args": ["/absolute/path/to/kalshi-mcp/server.py"],
      "env": {
        "KALSHI_API_KEY_ID": "your-key-id",
        "KALSHI_PRIVATE_KEY_PATH": "/absolute/path/to/private.pem",
        "KALSHI_SAFE_MODE": "1"
      }
    }
  }
}
```

The Cursor plugin uses `mcp.json`: command `python3`, args `${PLUGIN_ROOT}/server.py`. Use `node` and `dist/index.js` when the host expects the Node entry.

## Limits

Order and transfer tools require `confirm` to be boolean true. The server does not set it.

Opening risk defaults to $2 per trade until at least three closing trades show a positive net. Prices under 25 cents stay at $2. The hard maximum is $15 and cannot be raised. One `corr_group` is at most 30% of the sleeve. One market defaults to 15% of the sleeve, and new notional defaults to $10 per UTC day. The sleeve default is $71. `corr_group` is required on `place_order` and `amend_order`. Cancels and decreases do not add risk.

`transfer_between_shards` moves at most $15 between shards of the same account. It does not deposit, withdraw, or send funds to another account.

## License

MIT. See `LICENSE`.
