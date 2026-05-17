# Getting Started with KeyMeAI

## 1. Sign up

Go to [keymeai.com/signup](https://keymeai.com/signup) and create your free account. You'll get an API key instantly — no credit card required.

## 2. Make your first API call

```bash
export KEYMEAI_KEY="km-your-key-here"

curl -s https://keymeai.com/v1/chat/completions \
  -H "Authorization: Bearer $KEYMEAI_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-chat",
    "messages": [{"role": "user", "content": "Write a haiku about programming"}]
  }'
```

## 3. Switch models

Change the `model` field. Same key. Same code.

```json
"model": "qwen-max"
```

## 4. Use with OpenAI SDK

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://keymeai.com/v1",
    api_key="km-your-key-here"
)
```

## Models Available

| Model | Best for | Price per 1M tokens |
|---|---|---|
| `deepseek-chat` | General purpose | $0.14 |
| `deepseek-reasoner` | Complex reasoning | $0.55 |
| `doubao-pro-32k` | Long context | $0.50 |
| `qwen-max` | Top quality | $2.80 |
| `qwen-plus` | Speed + quality | $0.55 |

## Need Help?

- [Full API docs](https://keymeai.com/docs)
- [GitHub Issues](https://github.com/8141717-prog/keymeai-api/issues)
