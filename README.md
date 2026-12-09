# Kalshi MCP

MCP server for the Kalshi Trade API that reads markets, balances, and positions, and places or changes one order when safe mode is off.

## Connect

Cursor, VS Code, Claude Code, Claude Desktop, Codex, and Gemini CLI.

It runs on your machine as a local stdio server. `.env` applies only to Cursor and VS Code, through `envFile`. Claude Code, Claude Desktop, Codex, and Gemini CLI need the key in the environment.

```bash
git clone https://github.com/akashnaren/kalshi-mcp.git
cd kalshi-mcp
python3 -m pip install -r requirements.txt
```

Python 3.11 or newer. `python3 server.py` speaks MCP on stdin and stdout and waits for the client. After `npm install` and `npm run build`, `dist/index.js` does the same with the official SDK and forwards each call to one Python worker. Node.js 20 or newer is only for that entry.

## Add a Client

Open the clone, then add the server. Install links never include a key.

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=kalshi&config=eyJ0eXBlIjoic3RkaW8iLCJjb21tYW5kIjoicHl0aG9uMyIsImFyZ3MiOlsiJHt3b3Jrc3BhY2VGb2xkZXJ9L3NlcnZlci5weSJdLCJlbnZGaWxlIjoiJHt3b3Jrc3BhY2VGb2xkZXJ9Ly5lbnYifQ%3D%3D)

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install-0098FF?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=kalshi&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22python3%22%2C%22args%22%3A%5B%22%24%7BworkspaceFolder%7D%2Fserver.py%22%5D%2C%22envFile%22%3A%22%24%7BworkspaceFolder%7D%2F.env%22%7D)

Both buttons start `python3` with `${workspaceFolder}/server.py` and load `${workspaceFolder}/.env`. That folder is the clone.

### Claude Code

From the clone. The key must be in the environment.

```bash
claude mcp add --scope project --transport stdio kalshi -- python3 '${CLAUDE_PROJECT_DIR:-.}/server.py'
```

Claude Code expands `CLAUDE_PROJECT_DIR` when it starts the server. Export `KALSHI_API_KEY_ID` and `KALSHI_PRIVATE_KEY_PATH` in that shell.

### Claude Desktop

`claude_desktop_config.json` is `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS, `%APPDATA%\Claude\claude_desktop_config.json` on Windows, and `~/.config/Claude/claude_desktop_config.json` on Linux. Point `args` at `server.py` in your clone. The key must be in the environment. Replace the placeholders below. This file does not read `.env`.

```json
{
  "mcpServers": {
    "kalshi": {
      "command": "python3",
      "args": ["/absolute/path/to/kalshi-mcp/server.py"],
      "env": {
        "KALSHI_API_KEY_ID": "YOUR_KEY_ID",
        "KALSHI_PRIVATE_KEY_PATH": "YOUR_PRIVATE_KEY_PATH"
      }
    }
  }
}
```

### Codex

In `~/.codex/config.toml`, point `args` at `server.py` in your clone. The key must be in the environment. `env_vars` forwards those names. This file does not read `.env`.

```toml
[mcp_servers.kalshi]
command = "python3"
args = ["/absolute/path/to/kalshi-mcp/server.py"]
env_vars = ["KALSHI_API_KEY_ID", "KALSHI_PRIVATE_KEY_PATH"]
```

### Gemini CLI

In `~/.gemini/settings.json`, point `args` at `server.py` in your clone. The key must be in the environment. The `$` names are read from the environment, not from `.env`.

```json
{
  "mcpServers": {
    "kalshi": {
      "command": "python3",
      "args": ["/absolute/path/to/kalshi-mcp/server.py"],
      "env": {
        "KALSHI_API_KEY_ID": "$KALSHI_API_KEY_ID",
        "KALSHI_PRIVATE_KEY_PATH": "$KALSHI_PRIVATE_KEY_PATH"
      }
    }
  }
}
```

## API Key

1. Create an RSA key in Kalshi account settings, under API Keys (https://kalshi.com/account/profile). Steps: https://docs.kalshi.com/getting_started/api_keys. This server signs with RSA-PSS and SHA-256. Save the key id and the private-key PEM. Kalshi shows the private key once.
2. For Cursor and VS Code, copy `.env.example` to `.env` and set `KALSHI_API_KEY_ID` and `KALSHI_PRIVATE_KEY_PATH`. Those two clients load that file through `envFile`. Claude Code, Claude Desktop, Codex, and Gemini CLI do not. Put the same two names in the environment.
3. Public market reads (`exchange_status`, `list_markets`) work with no key. Portfolio and order calls sign each request. The private key is used only to sign. It is not logged and not returned.

## Safe Mode

`KALSHI_SAFE_MODE` defaults to on. Only `0`, `false`, `no`, and `off` turn it off. While it is on, `tools/list` omits the order and shard-transfer tools, and calling one of those handlers returns an error without reaching the network. Restart the client after you change it. There is no command-line flag.

Order and transfer tools also require `confirm` to be boolean true. The server does not set it. `corr_group` is required on `place_order` and `amend_order`. Cancels and decreases do not add risk. Opening size stays at the default until at least three closing trades show a positive net, and prices under 25 cents stay at that default. The hard maximum cannot be raised. One market defaults to 15% of the sleeve, and one `corr_group` is at most 30%. New notional per UTC day is capped. A shard transfer is capped at that same hard maximum. There is no deposit tool and no withdraw tool.

## Tools

| Tool | Purpose |
| --- | --- |
| `exchange_status` | Public exchange status and the Washington region attestation |
| `list_markets` | List public markets. Defaults to open, liquid, non-combo markets |
| `find_best_bets` | Rank open markets. Does not place orders |
| `shard_balances` | Read this account's balance on each exchange shard |
| `append_decision` | Append one validated decision or outcome to the local ledger |
| `summarize_decisions` | Week and life-to-date stats from that ledger |
| `cash_or_positions` | Read cash, positions, or recent fills |
| `fe_routine` | Daily and end-of-day checklist. Does not trade |
| `list_open_orders` | List resting orders |
| `place_order` | Place one order. Requires safe mode off and `confirm` set to true |
| `cancel_order` | Cancel one order. Requires safe mode off and `confirm` set to true |
| `amend_order` | Change one order's price and size. Requires safe mode off and `confirm` set to true |
| `decrease_order` | Reduce one resting order. Requires safe mode off and `confirm` set to true |
| `transfer_between_shards` | Move funds between two shards of the same account. Requires safe mode off and `confirm` set to true |

`find_best_bets` ranks open markets and does not place orders. It will not recommend a price at or above 0.85. `max_price` defaults to that ceiling, so a contract from 50 to 84 cents can still rank. The previous default of 0.50 hid that band. Pass a lower `max_price` to narrow it.

| Parameter | Default | Range |
| --- | --- | --- |
| `max_price` | 0.84 | 0.05 to 0.84 |
