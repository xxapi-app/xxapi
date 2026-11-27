# Codex

编辑 `~/.codex/config.toml`：

```toml
model_provider = "xxapi"
model = "gpt-6.1-sol"

[model_providers.xxapi]
name = "xxapi"
base_url = "https://xxapi.ai/v1"
wire_api = "responses"
env_key = "XXAPI_API_KEY"
```

再设置密钥（用 Codex 分组下创建的密钥）：

```bash
export XXAPI_API_KEY=sk-你的密钥
codex
```

Codex 桌面版（在 ChatGPT 桌面版里）可以用 [CC Switch](cc-switch.md) 配置。
