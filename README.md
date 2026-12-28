# ОС Компании — плагин для Claude, Codex и ChatGPT

Задачи, проекты, клиенты и документы ОС Компании (pro.stmd.pro) прямо в ИИ-клиенте. Агент действует от имени человека и видит только то, что видит он. Вход — кнопка «Войти» (OAuth): токенов и ключей не нужно.

Внутри — MCP-сервер `https://pro.stmd.pro/v2/mcp` (инструменты Gateway 2: чтение — `context`, `search`, `fetch`, `list`, `related`, `schema`, `source`; запись — `create`, `update`, `comment`, `report`, `link`, `act`; удаление — `remove`) и три навыка:

- `os-company` — как работать с ОС: как начать, где что лежит (разделы, контейнеры, объекты), что с чем связано и что нет, как искать, рамка ответа (папка и «моё» — подсказка, а не граница), какой инструмент звать, протокол записи «было → станет» → «да» → запись → перечитать и дать ссылку;
- `pnw-cli` — утилита `pnw` на машине человека: проверка и установка с его согласия, вход, кэш документов, файлы с диска, команды с паролями.
- `time-tracking` — учёт времени: раскладка дня по активности (черновик «задача — время — комментарий» с итогом против нормы, запись пачкой после «да»), запись по слову человека, остаток до нормы, правка и удаление своей записи.

Утилиту `pnw` плагин не ставит и копии её не несёт: при первой нужде навык `pnw-cli` предлагает установщик платформы, а ставит он её только после «да» человека. Поставленную, но устаревшую агент обновляет сам (`pnw update`), без вопроса.

Репозиторий публичный: доступ к нему на GitHub не нужен.

## Claude Code

```
/plugin marketplace add tarakan1991/os-company-plugin
/plugin install os-company@os-company
```

Затем `/mcp` → `plugin:os-company:os-company` → Authenticate.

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
  skills/os-company/SKILL.md         навык-маршрутизатор «ОС Компании»
  skills/pnw-cli/SKILL.md            навык «Утилита pnw»
  skills/time-tracking/SKILL.md      навык «Учёт времени»
  assets/icon.svg
```

Сервер и инструменты живут в платформе (задачи https://pro.stmd.pro/tasks/1078 и https://pro.stmd.pro/tasks/1080); здесь — упаковка и навыки (https://pro.stmd.pro/tasks/1083).

## Навыки

Формат Agent Skills: `name` — латиница, цифры и дефис, до 64 символов, совпадает с именем папки; `description` — до 1024 символов; тело — до 500 строк. Тексты нейтральные: без имени ИИ-клиента и без хуков. Правила процесса (кто закрывает задачу, шаблон отчёта) в навыки не копируются — они в регламентах платформы, навык на них ссылается. Переименовали инструмент Gateway — поправьте навыки тем же PR.
