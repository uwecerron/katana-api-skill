# Katana API Skill

A Claude skill for integrating with the Katana Perps perpetual futures exchange APIs.

## What This Does

This skill enables Claude to help you build and manage trading bots on Katana Perps. Ask Claude to help you authenticate with the Katana API, place orders, manage positions, stream order book data, or execute trading strategies.

## Install

Clone this repository into your Claude Code skills directory:

```bash
git clone https://github.com/uwecerron/katana-api-skill.git .claude/skills/katana-api-integration
```

Then load the skill in Claude Code:

```
/load .claude/skills/katana-api-integration
```

## Usage

Try these example prompts:

- "Build a trading bot for Katana Perps"
- "How do I authenticate with Katana API?"
- "Stream Katana order book via WebSocket"
- "Place a stop-loss order on Katana"

## File Structure

```
katana-api-skill/
├── README.md
├── LICENSE
├── SKILL.md              # Skill definition and capabilities
├── examples/             # Example scripts and implementations
└── docs/                 # API reference and integration guides
```

## Contributing

Contributions are welcome! Please submit issues and pull requests to improve this skill.

## Resources

- **API Docs**: https://api-docs-v1-perps.katana.network
- **SDK**: `npm install katana-perps-sdk-js`

---

Part of the [thesis.exchange](https://thesis.exchange) and [Traders Guild](https://tradersguild.global) ecosystem.
