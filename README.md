# OpenCode Guides

Краткий практический справочник по настройке [OpenCode](https://opencode.ai/docs/) (V2): **системный промпт**, **MCP**, **плагины** и **скиллы** — для одного проекта и глобально для всех проектов.

> Актуально для OpenCode V2. Официальная документация: <https://opencode.ai/docs/>

---

## Содержание

1. [Куда что класть: глобально и в проект](#1-куда-что-класть-глобально-и-в-проект)
2. [Системный промпт](#2-системный-промпт)
3. [MCP-серверы](#3-mcp-серверы)
4. [Плагины](#4-плагины)
5. [Скиллы](#5-скиллы)
6. [Шпаргалка](#6-шпаргалка)
7. [Готовый пример конфига](#7-готовый-пример-конфига)

---

## 1. Куда что класть: глобально и в проект

Конфигурация — это `opencode.json` или `opencode.jsonc` (JSONC = JSON с комментариями и висячими запятыми). Всегда добавляйте `$schema` — редактор начнёт подсказывать поля и проверять ошибки.

```jsonc
{
  "$schema": "https://opencode.ai/config.json"
}
```

| Что настраиваем | Глобально (все проекты) | В проект (только этот репозиторий) |
| --- | --- | --- |
| Основной конфиг | `~/.config/opencode/opencode.json(c)` | `opencode.json(c)` или `.opencode/opencode.json(c)` |
| Системный промпт / правила | `~/.config/opencode/AGENTS.md` | `AGENTS.md` в корне проекта |
| Агенты | `~/.config/opencode/agents/<name>.md` | `.opencode/agents/<name>.md` |
| MCP-серверы | `mcp.servers` в глобальном конфиге | `mcp.servers` в проектном конфиге |
| Плагины | `~/.config/opencode/plugins/` | `.opencode/plugins/` |
| Скиллы | `~/.config/opencode/skills/` | `.opencode/skills/` |

**Приоритет:** настройки проекта перекрывают глобальные, системный каталог (`/etc/opencode`, `%ProgramData%\opencode`, `/Library/Application Support/opencode` на macOS) перекрывает всё. Списки (`instructions`, `plugins`, `skills`) **не заменяют**, а **складываются**.

**Перезапуск не нужен** — OpenCode следит за файлами конфигурации и подхватывает изменения на лету. Форсировать перезагрузку: `/reload`.

> На Windows глобальный каталог — тот же `~/.config/opencode/` (то есть `C:\Users\<вы>\.config\opencode\`).

---

## 2. Системный промпт

В OpenCode нет одного «поля системного промпта». Есть три слоя, и они **складываются**, а не заменяют друг друга:

### 2.1 `AGENTS.md` — постоянные правила (основной способ)

Файл с обычным Markdown. Пишите туда команды сборки, архитектурные заметки, конвенции кода, требования к проверке.

**Глобально:**

```text
~/.config/opencode/AGENTS.md
```

**В проект:**

```text
<project>/AGENTS.md
```

```md
# Правила проекта

- После правок TypeScript запускай `bun typecheck`.
- Запросы к БД держи в `src/database`.
- Сгенерированные файлы не редактируй вручную.
```

Особенности:

- `AGENTS.md` можно класть во вложенные каталоги — правила применяются к своей области.
- Файлы читаются по цепочке: глобальный → от корня проекта вниз до текущего каталога. Конфликты OpenCode не разрешает, поэтому не дублируйте противоречащие правила.
- Если `AGENTS.md` нет, читается `CLAUDE.md` (совместимость с Claude Code). Глобальный fallback — `~/.claude/CLAUDE.md`.
- `AGENTS.md` проекта стоит коммитить в репозиторий — тогда правила получат все.

### 2.2 `instructions` — дополнительные файлы

Когда правил много или они уже лежат в `CONTRIBUTING.md` / `docs/`, подключите их массивом в конфиге:

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "CONTRIBUTING.md",
    "docs/guidelines/*.md",
    "~/rules/opencode.md",
    "https://example.com/instructions.md"
  ]
}
```

| Запись | Как разрешается |
| --- | --- |
| Относительный путь / glob | Ищется от рабочего каталога вверх до корня проекта |
| `~/...` | От домашнего каталога |
| Абсолютный путь | Как есть |
| `http(s)://` | Скачивается при загрузке конфига (таймаут 5 с) |

Загружаются **после** `AGENTS.md`, в порядке перечисления.

### 2.3 Агент с собственным системным промптом

Если нужен отдельный «персонаж» (ревьюер, документатор, архитектор) со своим промптом, моделью и правами — это агент.

**Файлом** (тело Markdown = системный промпт):

```md title=".opencode/agents/reviewer.md"
---
description: Ревьюит изменения на корректность и регрессии
mode: subagent
model: anthropic/claude-sonnet-5-5#high
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
---

Ревьюй текущие изменения. Выводи находки по убыванию серьёзности,
с указанием файла и строки. Файлы не меняй.
```

**Или в JSON:**

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "reviewer": {
      "description": "Ревью без правок файлов",
      "mode": "subagent",
      "system": "Ревью только корректность, безопасность и отсутствие тестов.",
      "permissions": [
        { "action": "edit", "resource": "*", "effect": "deny" }
      ]
    }
  }
}
```

Ключевое:

- `system` (или тело `.md`) — **заменяет** базовый промпт провайдера для этого агента. `AGENTS.md`, скиллы и MCP-инструкции всё равно добавляются.
- `mode`: `primary` (главный агент сессии), `subagent` (только через инструмент `subagent`), `all` (и так, и так).
- `default_agent` задаёт агента по умолчанию для новых сессий.
- Вложенный путь даёт составной ID: `.opencode/agents/team/reviewer.md` → `team/reviewer`.

### Порядок сборки промпта

```text
1. Системный промпт агента (или провайдера)
2. Подсказки Code Mode
3. Инструкции MCP-серверов, references и скиллов
4. AGENTS.md (глобальный + проектные) и массив instructions
5. Встроенный контекст: дата, окружение
6. Инструкции, переданные через API для сессии
```

---

## 3. MCP-серверы

MCP (Model Context Protocol) даёт агенту внешние инструменты: документацию, трекеры, браузер, БД и т.д.

### Через CLI (предпочтительно)

```sh
# В текущий проект
opencode mcp add context7 --url https://mcp.context7.com/mcp

# Глобально — во все проекты
opencode mcp add context7 --global --url https://mcp.context7.com/mcp

# Локальный сервер (stdio)
opencode mcp add everything -- npx -y @modelcontextprotocol/server-everything

# Переменные окружения
opencode mcp add everything --env LOG_LEVEL=info -- npx -y @modelcontextprotocol/server-everything

# Заголовки для remote
opencode mcp add context7 --url https://mcp.context7.com/mcp --header 'CONTEXT7_API_KEY={env:CONTEXT7_API_KEY}'

opencode mcp list
```

### Вручную в конфиге

Серверы живут в `mcp.servers` (в V2 **не** прямо в `mcp`):

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "playwright": {
        "type": "local",
        "command": ["bunx", "@playwright/mcp"],
        "cwd": ".",
        "environment": { "LOG_LEVEL": "info" }
      },
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp",
        "oauth": false,
        "headers": { "CONTEXT7_API_KEY": "{env:CONTEXT7_API_KEY}" }
      }
    }
  }
}
```

| Поле | Для чего |
| --- | --- |
| `type` | `local` (stdio-команда) или `remote` (Streamable HTTP, нужен абсолютный URL) |
| `command` | Для local: исполняемый файл + аргументы |
| `cwd` | Рабочий каталог процесса (по умолчанию — рабочая область) |
| `environment` | Доп. переменные окружения |
| `headers` | HTTP-заголовки для remote |
| `oauth` | Настройки OAuth или `false`, чтобы отключить |
| `disabled` | `true` — держать в конфиге, но не подключать |
| `timeout` | Свои таймауты (`startup`, `catalog`, `execution`) |
| `codemode` | `false` — отдать инструменты напрямую, а не через Code Mode (по умолчанию `true`) |

Правила:

- **Секреты — только через `{env:NAME}`**, не в файле.
- Для remote по умолчанию включён OAuth. Если в `opencode mcp list` статус `needs authentication` — в OpenCode выполните `/mcps`, выберите сервер и войдите.
- Имя инструмента — `<server>_<tool>`; промпты сервера становятся командами `<server>:<prompt>`.
- Ограничить инструменты можно правами: `{ "action": "context7_*", "resource": "*", "effect": "deny" }`.
- Отключить/включить и авторизоваться — через `/mcps`. Удалить — убрать запись из конфига.

---

## 4. Плагины

Плагины расширяют OpenCode: добавляют инструменты, хуки, команды, агентов, панели в десктоп-приложении.

### Подключение

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "opencode-acme-plugin",
    "opencode-acme-plugin@1.2.0",
    "@acme/opencode-plugin",
    "./plugins/local",
    "../shared/plugin",
    "file:///home/me/plugins/local",
    {
      "package": "@acme/opencode-plugin",
      "options": { "agent": "reviewer", "strict": true }
    }
  ]
}
```

- Относительные пути считаются от файла конфига. Путь должен указывать на **каталог**, не на отдельный файл.
- Массивы `plugins` из разных конфигов складываются (глобальный + проектный).

### Автопоиск без конфига

OpenCode сам грузит `.ts`/`.js` файлы и каталоги-пакеты из:

```text
.opencode/plugins/            ← проект
~/.config/opencode/plugins/   ← глобально
```

```text
.opencode/plugins/
├── concise.ts
├── reviewer.js
└── acme-package/
```

> Каталог `plugins/` рядом с корневым `opencode.json` **не** подхватывается автоматически — либо кладите в `.opencode/plugins/`, либо прописывайте путь в `plugins`.

### CLI

```sh
opencode plugin add opencode-acme-plugin@1.2.0
opencode plugin list
opencode plugin list --builtin
opencode plugin check          # проверить обновления
opencode plugin update         # обновить всё устаревшее
opencode plugin remove opencode-acme-plugin@1.2.0
```

- `name@latest`, диапазоны (`^1.2.0`, `~1.2.0`, `1.x`), git-ветки (`github:acme/plugin#main`) обновляются автоматически при старте и раз в 24 часа.
- Точные версии и коммиты «прибиты» — обновляются только вручную через `plugin update`.
- Ставить можно и с Git по HTTPS/SSH, включая приватные репозитории:

```sh
opencode plugin add github:acme/opencode-plugin
opencode plugin add git+ssh://git@github.com/acme/opencode-plugin.git#main
```

### Отключение

Записи обрабатываются по порядку; префикс `-` отключает плагин, `*` — все, `.*` — по префиксу ID:

```jsonc
{
  "plugins": ["*", "-opencode.provider.*", "opencode.provider.openai", "-acme.reviewer"]
}
```

### Плагины для терминала (TUI)

TUI-плагины настраиваются отдельно — в `~/.config/opencode/cli.json`, и работают даже при подключении к удалённому серверу:

```json title="cli.json"
{
  "plugins": ["opencode-acme-cli"]
}
```

---

## 5. Скиллы

Скилл — переиспользуемая инструкция под конкретную задачу. Он **не** висит в каждом промпте: модель видит только ID, имя и `description`, а тело подгружает инструментом `skill`, когда задача совпала.

### Структура

```text
.opencode/skills/
└── git-release/
    ├── SKILL.md
    ├── scripts/
    │   └── changelog.ts
    └── references/
        └── release-policy.md
```

```md title=".opencode/skills/git-release/SKILL.md"
---
name: Git Release
description: Готовит release notes, поднимает версию и делает GitHub release
---

## Порядок работы

1. Прочитай `references/release-policy.md`.
2. Собери список изменений с предыдущего тега.
3. Предложи версию и дождись подтверждения.
4. Запусти `scripts/changelog.ts` только после подтверждения.
```

Пути внутри скилла — относительно каталога с `SKILL.md`.

### Где ищутся скиллы

| Область | Каталоги |
| --- | --- |
| Глобально | `~/.config/opencode/skills` |
| Глобально (совместимость) | `~/.claude/skills`, `~/.agents/skills` |
| Проект | `.opencode/skills` |
| Проект (совместимость) | `.claude/skills`, `.agents/skills` |

Две допустимые формы:

```text
skills/
├── review.md              ← плоский файл в корне источника
└── git-release/
    └── SKILL.md           ← вложенный, имя файла строго SKILL.md
```

- **ID скилла = путь**, а не `name` из frontmatter. `.opencode/skills/release/SKILL.md` → ID `release`.
- ID чувствителен к регистру. Для переносимости: `^[a-z0-9]+(-[a-z0-9]+)*$`.
- Если один ID объявлен дважды, побеждает источник, зарегистрированный позже (проект перекрывает глобальный).
- Приоритет (от низкого к высокому): встроенные → `.claude/skills` → `.agents/skills` → `~/.config/opencode/skills` → проектные `.opencode/skills` → массив `skills` в конфиге.

### Дополнительные источники

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "skills": [
    "./team-skills",
    "~/shared/opencode-skills",
    "/opt/company-skills",
    "https://example.com/opencode/skills/"
  ]
}
```

Относительные пути считаются от **рабочего каталога**, а не от файла конфига. URL — это HTTP-каталог с `index.json`:

```json title="index.json"
{
  "skills": [
    {
      "name": "git-release",
      "version": "3",
      "files": ["git-release.md", "references/release-policy.md"]
    }
  ]
}
```

Файлы скачиваются как `<base-url>/git-release/<file>`. Меняете файлы — увеличивайте `version`, иначе кеш не обновится.

### Frontmatter

| Поле | Поведение |
| --- | --- |
| `name` | Отображаемое имя (по умолчанию — ID из пути) |
| `description` | Описание для модели. **Без него скилл не показывается модели** |
| `metadata.opencode/autoinvoke: false` | Скрыть из списка модели (загрузить можно вручную по ID) |
| `disable-model-invocation: true` | То же самое; `opencode/autoinvoke` имеет приоритет |

### Использование и права

- Модель вызывает `skill` с точным ID; в промпте можно указать `@skill-id`.
- В разговор попадает тело без frontmatter + базовый каталог и до 10 примеров путей к файлам.
- Права:

```jsonc
{
  "permissions": [
    { "action": "skill", "resource": "*", "effect": "allow" },
    { "action": "skill", "resource": "internal-*", "effect": "deny" },
    { "action": "skill", "resource": "experimental-*", "effect": "ask" }
  ]
}
```

---

## 6. Шпаргалка

| Задача | Глобально | В проект |
| --- | --- | --- |
| Правила для всех проектов | `~/.config/opencode/AGENTS.md` | — |
| Правила проекта | — | `AGENTS.md` |
| Доп. файлы правил | `instructions` в глобальном конфиге | `instructions` в проектном конфиге |
| Свой агент/промпт | `~/.config/opencode/agents/x.md` | `.opencode/agents/x.md` |
| MCP | `opencode mcp add <name> --global ...` | `opencode mcp add <name> ...` |
| Плагин из npm | `opencode plugin add <pkg>` | `plugins` в проектном конфиге |
| Локальный плагин | `~/.config/opencode/plugins/` | `.opencode/plugins/` |
| Скилл | `~/.config/opencode/skills/<id>/SKILL.md` | `.opencode/skills/<id>/SKILL.md` |

Команды на каждый день:

```sh
opencode mcp list                 # состояние MCP-серверов
opencode plugin list              # установленные плагины
opencode plugin check             # есть ли обновления
```

Внутри OpenCode: `/mcps` — управление MCP и вход по OAuth, `/reload` — полная перезагрузка конфигурации, `@skill-id` — загрузить скилл вручную.

---

## 7. Готовый пример конфига

`opencode.jsonc` в корне проекта:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",

  // Модель по умолчанию и главный агент
  "model": "anthropic/claude-sonnet-5-5",
  "default_agent": "build",

  // Дополнительные файлы с правилами
  "instructions": ["CONTRIBUTING.md", "docs/guidelines/*.md"],

  // Свои агенты
  "agents": {
    "reviewer": {
      "description": "Ревью изменений без правок",
      "mode": "subagent",
      "system": "Ищи только реальные дефекты. Пиши кратко, с file:line.",
      "permissions": [{ "action": "edit", "resource": "*", "effect": "deny" }]
    }
  },

  // MCP-серверы
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp",
        "oauth": false,
        "headers": { "CONTEXT7_API_KEY": "{env:CONTEXT7_API_KEY}" }
      },
      "playwright": {
        "type": "local",
        "command": ["bunx", "@playwright/mcp"]
      }
    }
  },

  // Плагины
  "plugins": ["opencode-acme-plugin@^1.2.0", "./plugins/local"],

  // Дополнительные каталоги со скиллами
  "skills": ["./team-skills"]
}
```

---

## Ссылки

- Документация: <https://opencode.ai/docs/>
- Конфигурация: <https://opencode.ai/docs/config/>
- Инструкции (`AGENTS.md`): <https://opencode.ai/docs/instructions/>
- Агенты: <https://opencode.ai/docs/agents/>
- MCP: <https://opencode.ai/docs/mcp-servers/>
- Плагины: <https://opencode.ai/docs/plugins/>
- Скиллы: <https://opencode.ai/docs/skills/>
- JSON-схема конфига: <https://opencode.ai/config.json>

## Лицензия

MIT
