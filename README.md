# claude-plugins

Custom Claude Code plugin marketplace.

## Installation

```
/plugin marketplace add ryosan-470/claude-plugins
```

## Plugins

| Plugin | Description |
| --- | --- |
| `webfetch-markdown` | URL の HTML を Markdown / プレーンテキストに変換して取得する (Omniroute の `/api/v1/web/fetch`、curl / w3m / python3) |
| `websearch-fallback` | Omniroute の `/api/v1/search` で Web 検索し、URL / タイトル / スニペットを返す |
| `gopls-mcp` | gopls の MCP サーバー (`gopls mcp`) を登録し、Go の読み取り・編集手順をスキルとして提供する (gopls v0.20 以上が PATH に必要) |

インストール:

```
/plugin install webfetch-markdown@ryosan-470-plugins
/plugin install websearch-fallback@ryosan-470-plugins
/plugin install gopls-mcp@ryosan-470-plugins
```
