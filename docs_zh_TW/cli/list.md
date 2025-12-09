# list

列出可用的 agent 和範本。

## 使用方式

```bash
uvx agent-starter-pack list [OPTIONS]
```

## 選項

- `--source URL` - 列出特定儲存庫的範本
- `--adk` - 列出官方 ADK 範例

## 範例

```bash
# 列出內建 agent
uvx agent-starter-pack list

# 列出 ADK 範例
uvx agent-starter-pack list --adk

# 列出儲存庫的範本
uvx agent-starter-pack list --source https://github.com/user/templates
```

## 注意事項

只有在 `pyproject.toml` 中具有 `[tool.agent-starter-pack]` 設定的範本才會出現在列表中。沒有此設定的範本仍然可以與 `create` 一起使用，但無法被發現。

## 相關

- [`create`](./create.md) - 從範本建立 agent
- [遠端範本](../remote-templates/) - 範本文件
