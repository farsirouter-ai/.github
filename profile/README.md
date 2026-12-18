# FarsiRouter

[FarsiRouter](https://farsirouter.ir) is a platform that gives Persian-speaking users the APIs of hundreds of AI models, many of them below the provider's official price, with payment in Toman.

One API key reaches text, image and embedding models from OpenAI, Anthropic, Google, DeepSeek and other providers through an OpenAI-compatible API and an Anthropic-compatible API. Tools and SDKs built for either one work after changing the base URL.

- You pay in Toman from a prepaid wallet, per token, with no subscription.
- Prices are public: every model's price, and how far it is below the official price, is on [farsirouter.ir/models](https://farsirouter.ir/models) and in `GET /v1/models`.
- OpenAI clients use `https://api.farsirouter.ir/v1`. Anthropic clients such as Claude Code use `https://api.farsirouter.ir/anthropic`.

## Quick start

Create a key at [farsirouter.ir/keys](https://farsirouter.ir/keys), then:

```bash
curl https://api.farsirouter.ir/v1/chat/completions \
  -H "Authorization: Bearer $FARSIROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "deepseek-v4-flash", "messages": [{"role": "user", "content": "Hello"}], "max_tokens": 200}'
```

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["FARSIROUTER_API_KEY"], base_url="https://api.farsirouter.ir/v1")
r = client.chat.completions.create(model="deepseek-v4-flash", messages=[{"role": "user", "content": "Hello"}])
print(r.choices[0].message.content)
```

## Repositories

| Repository | What it is |
| --- | --- |
| [farsirouter-skills](https://github.com/farsirouter-ai/farsirouter-skills) | Agent skills and a Claude Code plugin: connect a tool, write code against the API, migrate a project |
| [farsirouter-mcp](https://github.com/farsirouter-ai/farsirouter-mcp) | The hosted MCP server: model search, live prices, cost estimates and docs inside your AI tool |
| [opencode-farsirouter](https://github.com/farsirouter-ai/opencode-farsirouter) | An OpenCode plugin: one-command install on Windows, macOS and Linux, and the model list updates by itself |
| [farsirouter-cli](https://github.com/FarsiRouter/farsirouter-cli) | A terminal coding agent set up for FarsiRouter with one command |

## Use it from your AI tool

```bash
# MCP server (Claude Code)
claude mcp add --transport http farsirouter https://farsirouter.ir/mcp

# Skills and MCP server together (Claude Code plugin)
claude plugin marketplace add farsirouter-ai/farsirouter-skills
claude plugin install farsirouter@farsirouter

# OpenCode plugin (macOS and Linux; the Windows command is in the repository)
curl -fsSL https://raw.githubusercontent.com/farsirouter-ai/opencode-farsirouter/main/install.sh | sh

# Terminal agent
curl -fsSL https://farsirouter.ir/install | bash
```

Setup guides for Claude Code, Cursor, Codex CLI, OpenCode, Aider, VS Code extensions and the SDKs are in the [documentation](https://farsirouter.ir/docs/integrations) (Persian).

## Links

[Website](https://farsirouter.ir) · [Models and prices](https://farsirouter.ir/models) · [Discounts](https://farsirouter.ir/discounts) · [Documentation](https://farsirouter.ir/docs) · [Contact](https://farsirouter.ir/contact)
