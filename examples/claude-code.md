# Claude Code

在终端里设置两个环境变量，然后照常运行 `claude`：

```bash
export ANTHROPIC_BASE_URL=https://xxapi.ai
export ANTHROPIC_AUTH_TOKEN=sk-你的密钥
claude
```

地址不带 `/v1`。密钥要用 Claude Code 分组下创建的。

也可以写进 `~/.claude/settings.json`：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://xxapi.ai",
    "ANTHROPIC_AUTH_TOKEN": "sk-你的密钥"
  }
}
```

不想手动改，可以用 [CC Switch 一键导入](cc-switch.md)。
