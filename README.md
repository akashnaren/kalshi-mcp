# Kalshi MCP

MCP server for the Kalshi Trade API: public market reads, portfolio reads, and confirm-gated orders.

## Connect

Cursor, VS Code, Claude Code, Claude Desktop, Codex, and Gemini CLI.

It runs on your machine as a local stdio server. The key stays in your `.env`.

```bash
git clone https://github.com/akashnaren/kalshi-mcp.git
cd kalshi-mcp
python3 -m pip install -r requirements.txt
```

Python 3.11 or newer. `python3 server.py` speaks MCP on stdin and stdout and waits for the client.

## Add a Client

Open the clone, then add the server. Install links never include a key.

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=kalshi&config=eyJ0eXBlIjoic3RkaW8iLCJjb21tYW5kIjoicHl0aG9uMyIsImFyZ3MiOlsiJHt3b3Jrc3BhY2VGb2xkZXJ9L3NlcnZlci5weSJdLCJlbnZGaWxlIjoiJHt3b3Jrc3BhY2VGb2xkZXJ9Ly5lbnYifQ%3D%3D)

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install-0098FF?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=kalshi&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22python3%22%2C%22args%22%3A%5B%22%24%7BworkspaceFolder%7D%2Fserver.py%22%5D%2C%22envFile%22%3A%22%24%7BworkspaceFolder%7D%2F.env%22%7D)

Both buttons start `python3` with `${workspaceFolder}/server.py` and load `${workspaceFolder}/.env`. That folder is the clone.

### Claude Code

From the clone:

```bash
claude mcp add --scope project --transport stdio kalshi -- python3 '${CLAUDE_PROJECT_DIR:-.}/server.py'
```

Claude Code expands `CLAUDE_PROJECT_DIR` when it starts the server. Export `KALSHI_API_KEY_ID` and `KALSHI_PRIVATE_KEY_PATH` in that shell.

### Claude Desktop

`claude_desktop_config.json` is `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS, `%APPDATA%\Claude\claude_desktop_config.json` on Windows, and `~/.config/Claude/claude_desktop_config.json` on Linux. Point `args` at `server.py` in your clone. Add `KALSHI_API_KEY_ID` and `KALSHI_PRIVATE_KEY_PATH` under `env` on your machine.

```json
{
  "mcpServers": {
    "kalshi": {
      "command": "python3",
      "args": ["/absolute/path/to/kalshi-mcp/server.py"]
    }
  }
}
```

### Codex

In `~/.codex/config.toml`, point `args` at `server.py` in your clone. `env_vars` forwards those names from the environment.

```toml
[mcp_servers.kalshi]
command = "python3"
args = ["/absolute/path/to/kalshi-mcp/server.py"]
env_vars = ["KALSHI_API_KEY_ID", "KALSHI_PRIVATE_KEY_PATH"]
```

### Gemini CLI

In `~/.gemini/settings.json`, point `args` at `server.py` in your clone. The `$` names are read from the environment.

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
2. Copy `.env.example` to `.env`. Set `KALSHI_API_KEY_ID` and `KALSHI_PRIVATE_KEY_PATH`. Cursor and VS Code load that file. Other clients need those names in the environment.
3. Public market reads (`exchange_status`, `list_markets`) work with no key.

## Safe Mode

`KALSHI_SAFE_MODE` is on by default, so order tools stay off `tools/list`. Set it to `0`, `false`, `no`, or `off`, then restart the client. There is no command-line flag.

## Tools

| Tool | What it does |
| --- | --- |
| `exchange_status` | Public exchange status |
| `list_markets` | Public markets |
| `find_best_bets` | Ranked read. Does not place an order |
| `cash_or_positions` | Balance and positions. Needs a key |
| `list_open_orders` | Resting orders. Needs a key |
| `shard_balances` | Balance on each shard. Needs a key |
| `place_order` | One order. Listed only with safe mode off. Needs `confirm` true |
| `cancel_order` | Cancel one order. Listed only with safe mode off. Needs `confirm` true |
| `amend_order` | Change price and size. Listed only with safe mode off. Needs `confirm` true |
| `decrease_order` | Reduce resting size. Listed only with safe mode off. Needs `confirm` true |
| `transfer_between_shards` | Move dollars between shards of this account. Listed only with safe mode off. Needs `confirm` true |

`find_best_bets` takes `max_price`. The previous default of 0.50 hid the band above it; pass `max_price` 0.50 to restore that band.

| Knob | Default | Range |
| --- | --- | --- |
| `max_price` | 0.84 | 0.05 to 0.84 |
