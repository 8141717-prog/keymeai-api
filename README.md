# KeyMeAI — One Key. All China AI.

**DeepSeek, Doubao, Qwen — one API key, OpenAI-compatible. 10x cheaper.**

[![Website](https://img.shields.io/badge/Website-keymeai.com-brightgreen)](https://keymeai.com)

## Quick Start

```bash
# Replace with your key from https://keymeai.com/signup
export KEYMEAI_KEY="km-your-key-here"

curl -s https://keymeai.com/v1/chat/completions \
  -H "Authorization: Bearer $KEYMEAI_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-chat",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

## Why KeyMeAI

| | KeyMeAI | OpenAI |
|---|---|---|
| GPT-4 class | ~$0.14/1M tokens | $30/1M tokens |
| Reasoning | $0.55/1M tokens | $15/1M tokens |
| Fast chat | $0.07/1M tokens | $2/1M tokens |
| Protocol | OpenAI-compatible | OpenAI |
| Models | 5 Chinese LLMs | 1 vendor |

**One key. Zero code changes. 90%+ savings.**

## Available Models

| Model | Provider | Best for |
|---|---|---|
| `deepseek-chat` | DeepSeek | Fast, general purpose |
| `deepseek-reasoner` | DeepSeek | Complex reasoning |
| `doubao-pro-32k` | ByteDance | Long context, Chinese |
| `qwen-max` | Alibaba | Top-tier quality |
| `qwen-plus` | Alibaba | Balance of speed & quality |

## Features

- **Auto failover** — one model down? We route to the next
- **Tiered routing** — simple tasks go to cheap models, hard ones to strong models
- **OpenAI SDK compatible** — change the base URL, keep your code
- **Usage tracking** — see exactly what you're spending

## Pricing

| Plan | Price | Limits |
|---|---|---|
| **Starter** | Free | 1,000 tokens, 100 req/h |
| **Pro** | Pay-as-you-go | Custom limits |

[Sign up free →](https://keymeai.com/signup)

## Python

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://keymeai.com/v1",
    api_key="km-your-key-here"
)

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[{"role": "user", "content": "Hello!"}]
)
print(response.choices[0].message.content)
```

## Node.js

```javascript
const response = await fetch("https://keymeai.com/v1/chat/completions", {
  method: "POST",
  headers: {
    "Authorization": "Bearer km-your-key-here",
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    model: "deepseek-chat",
    messages: [{ role: "user", content: "Hello!" }]
  })
});
```

## FAQ

**Is this reliable?** We run health checks every 30s across all upstreams. If one goes down, requests are automatically routed to the next available model.

**How is this so cheap?** Chinese LLM pricing. DeepSeek, Doubao, and Qwen all charge significantly less than OpenAI. We pass the savings to you.

**Can I switch models?** Yes. Change the `model` field in your request. Same key, same protocol, zero code changes.

**Where's the catch?** There isn't one. We make money on volume. You save 90%+ and get access to every major Chinese model.

---

[Sign up free](https://keymeai.com/signup) · [Website](https://keymeai.com) · [Contact](mailto:keymeai@googlegroups.com)
