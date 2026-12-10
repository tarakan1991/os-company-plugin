# ОС Компании — плагин для Claude, Codex и ChatGPT

Задачи, проекты, клиенты и документы ОС Компании (pro.stmd.pro) прямо в ИИ-клиенте. Агент действует от имени человека и видит только то, что видит он. Вход — кнопка «Войти» (OAuth): токенов и ключей не нужно.

Внутри — MCP-сервер `https://pro.stmd.pro/v2/mcp` (инструменты `context`, `search`, `fetch`, только чтение) и навык `os-company`: как отвечать, где искать, что место работы — подсказка, а не рамка.

Репозиторий закрытый: клиенту нужен доступ к нему на GitHub.

## Claude Code

```
/plugin marketplace add tarakan1991/os-company-plugin
/plugin install os-company@os-company
```

Затем `/mcp` → `plugin:os-company:os-company` → Authenticate. Закрытый репозиторий Claude Code клонирует через git: должен работать `git clone` этого репозитория (например, после `gh auth setup-git`).

## Codex

```
codex plugin marketplace add tarakan1991/os-company-plugin
```

Затем установить «ОС Компании» в списке плагинов и пройти вход.

## ChatGPT

Workspace: администратор — Admin → Plugins → Import marketplace из этого репозитория. Без workspace — Settings → Connectors → Add custom MCP server с адресом `https://pro.stmd.pro/v2/mcp`.

## Чат Claude (claude.ai)

Customize → Plugins → Add marketplace (или синхронизация организации через GitHub App), либо коннектор: Connectors → Add custom connector с адресом `https://pro.stmd.pro/v2/mcp`.

## Устройство

```
.claude-plugin/marketplace.json      каталог для Claude
.agents/plugins/marketplace.json     каталог для Codex и ChatGPT
plugins/os-company/
  .claude-plugin/plugin.json         манифест Claude
  .codex-plugin/plugin.json          манифест Codex и ChatGPT
  .mcp.json                          MCP-сервер Gateway 2
  skills/os-company/SKILL.md         навык
  assets/icon.svg
```

Сервер и инструменты живут в платформе (задача https://pro.stmd.pro/tasks/1078); здесь — только упаковка.
