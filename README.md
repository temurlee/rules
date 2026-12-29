# Rules

个人网络分流规则集合，用于 Surge / Clash 等代理工具。

## 文件说明

| 文件 | 用途 |
|------|------|
| `full.ini` | 完整分流配置（含去广告、自动测速、微软/苹果分流） |
| `mini.ini` | 精简分流配置 |
| `BanAD.list` | 广告域名屏蔽列表 |
| `AI.list` | 统一 AI 服务规则（OpenAI、Gemini、Claude、Copilot、Grok、Perplexity、Antigravity 等） |
| `YTMusic4Homepod.list` | YouTube Music HomePod 兼容规则 |

## 使用

将对应文件导入代理工具配置，或通过 `ruleset` 引用 raw 链接。

## License

MIT
