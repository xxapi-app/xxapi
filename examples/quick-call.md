# 最短调用示例

## curl（OpenAI 格式）

```bash
curl https://xxapi.ai/v1/chat/completions \
  -H "Authorization: Bearer $XXAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "deepseek-flash", "messages": [{"role": "user", "content": "你好"}]}'
```

## curl（Anthropic 格式）

```bash
curl https://xxapi.ai/v1/messages \
  -H "x-api-key: $XXAPI_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"model": "claude-sonnet-5-5", "max_tokens": 200, "messages": [{"role": "user", "content": "你好"}]}'
```

## Python

```python
from openai import OpenAI
client = OpenAI(base_url="https://xxapi.ai/v1", api_key="sk-你的密钥")
r = client.chat.completions.create(model="deepseek-flash", messages=[{"role": "user", "content": "你好"}])
print(r.choices[0].message.content)
```

## Node

```js
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "https://xxapi.ai/v1", apiKey: "sk-你的密钥" });
const r = await client.chat.completions.create({ model: "deepseek-flash", messages: [{ role: "user", content: "你好" }] });
console.log(r.choices[0].message.content);
```

模型名要和密钥所在分组对应，可用模型见 https://xxapi.ai/pricing 每个套餐的「详情」。
