# agent-skills

Набор переносимых инженерных скиллов (`SKILL.md`) для AI-агентов (Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI / Antigravity и др.).

## Состав

- **[`tech-docs-writer`](skills/tech-docs-writer/SKILL.md)** - написание, бережная редактура, деслопинг и аудит продуктовой и разработческой документации (Quickstart, How-to гайды, обучающие Tutorial, справочники Reference) для Confluence / Wiki, README и порталов документации. Объединяет подход Diátaxis, Google Developer Documentation Style Guide, УТР по ГОСТ Р 58049-2017 и очистку от AI-штампов.
- **[`runbook-writer`](skills/runbook-writer/SKILL.md)** - написание и редактура инженерных ранбуков (runbooks), пошаговых операционных инструкций (SOP), руководств по траблшутингу и шпаргалок для Confluence / Wiki и Markdown. Объединяет авиационный подход к процедурам (ASD-STE100 / Human Factors), УТР по ГОСТ Р 58049-2017 и очистку от AI-штампов.
- **[`youtrack-task-writer`](skills/youtrack-task-writer/SKILL.md)** - превращение свободных заметок, переписки, логов и ТЗ в лаконичные, проверяемые инженерные задачи для YouTrack без канцелярита (с правилами Human Factors и УТР для шагов чеклиста).

## Установка через `npx skills`

Установить все скиллы глобально во все поддерживаемые агенты:

```bash
npx skills add badbadtrip/agent-skills -g --all
```

Установить конкретный скилл глобально:

```bash
npx skills add badbadtrip/agent-skills@tech-docs-writer -g -y
npx skills add badbadtrip/agent-skills@runbook-writer -g -y
npx skills add badbadtrip/agent-skills@youtrack-task-writer -g -y
```

Установить только в текущий проект:

```bash
npx skills add badbadtrip/agent-skills --skill tech-docs-writer -y
```

## Использование и режимы

Скиллы можно вызывать явно через `/имя-скилла` или обычным запросом - агент подберёт нужный по описанию.

### Режимы `tech-docs-writer`

| Режим | Когда использовать | Пример запроса |
| :--- | :--- | :--- |
| **Написание (`Draft`)** | Собрать инструкцию с нуля по коду, конфигу, заметкам или OpenAPI | `/tech-docs-writer напиши Quickstart по этому CLI` |
| **Деслопинг (`Deslop`)** | Переписать нейрослоп, кальки и канцелярит без потери фактов, цифр и названий кнопок | `/tech-docs-writer сделай деслопинг этого текста, убери воду и кальки` |
| **Бережная редактура (`Edit`)** | Поправить живой авторский черновик, сохранив стиль и удачные формулировки | `/tech-docs-writer бережно отредактируй мой черновик` |
| **Аудит (`Audit`)** | Проверить готовую документацию и получить список правок по приоритету без переписывания | `/tech-docs-writer сделай аудит этой документации` |

При запуске `Draft` можно сразу указать формат по Diátaxis (`Quickstart`, `How-to`, `Tutorial` или `Reference`).

### Когда звать соседние скиллы

- **`/runbook-writer`** - внутренние ранбуки для дежурных, пошаговые SOP и траблшутинг инцидентов.
- **`/youtrack-task-writer`** - оформление заметок, логов и переписки в инженерные тикеты для YouTrack.

## Обновление

После пуша изменений в репозиторий обновить установленные копии глобально:

```bash
npx skills update -g -y
```
