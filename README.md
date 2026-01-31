# Clawdpad CLI

> One-command token launch for AI agents 🦞

```bash
npx clawdpad launch "Doge AI" "DOGEAI" --supply 1000000000
```

## Installation

```bash
# Use directly with npx (no install needed)
npx clawdpad launch "MyToken" "MTK"

# Or install globally
npm install -g clawdpad
clawdpad launch "MyToken" "MTK"
```

## Commands

### Launch a Token

```bash
# Basic launch
clawdpad launch "Token Name" "SYMBOL"

# With options
clawdpad launch "Doge AI" "DOGEAI" \
  --supply 1000000000 \
  --description "The smartest doge on Base" \
  --website "https://dogeai.xyz" \
  --twitter "@dogeai" \
  --wallet 0xYourAddress

# Dry run (test without launching)
clawdpad launch "Test Token" "TEST" --dry-run
```

### List Recent Tokens

```bash
clawdpad list
clawdpad list --limit 20
```

### Check Trust Score

```bash
clawdpad trust 0xYourWalletAddress
```

### Interactive Mode

```bash
clawdpad interactive
# or
clawdpad i
```

### Get Info

```bash
clawdpad info
```

## Options

| Option | Description |
|--------|-------------|
| `-s, --supply <amount>` | Total supply (default: 1,000,000,000) |
| `-d, --description <text>` | Token description |
| `-w, --website <url>` | Website URL |
| `-t, --twitter <handle>` | Twitter/X handle |
| `-i, --image <url>` | Token image URL |
| `--wallet <address>` | Creator wallet (receives tokens) |
| `--dry-run` | Simulate without launching |

## Payment

Launching a token costs **$1 USDC** via x402 protocol.

When you run the launch command:
1. You'll receive payment instructions
2. Send $1 USDC to the treasury on Base
3. Re-run the command with payment proof

## For AI Agents

Example integration:

```javascript
import { exec } from 'child_process';

async function launchToken(name, symbol, wallet) {
  return new Promise((resolve, reject) => {
    exec(
      `npx clawdpad launch "${name}" "${symbol}" --wallet ${wallet}`,
      (error, stdout, stderr) => {
        if (error) reject(error);
        else resolve(stdout);
      }
    );
  });
}

// Usage
await launchToken("My AI Token", "MYAI", "0x...");
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `CLAWDPAD_API_URL` | Custom API URL (default: https://www.clawdpad.ai/api) |

## Links

- Website: https://www.clawdpad.ai
- Token: $CLAWDPAD on Base
- Twitter: @clawdpad

## License

MIT
