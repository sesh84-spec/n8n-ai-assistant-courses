# AI-ассистент учебного центра на n8n

Готовый воркфлоу для **n8n** — диалоговый AI-ассистент, который консультирует
пользователей по IT-курсам, проверяет доступность в Google Calendar, записывает
клиентов на консультацию и фиксирует заявку в Google Sheets.

> Кейс из портфолио. Подходит для повторного использования как шаблон для
> учебного центра, онлайн-школы, любого консалтинга с записью на встречу.

![Общий вид workflow в n8n](screenshots/workflow-overview.png)

---

## Что умеет ассистент

- Отвечает на вопросы по курсам, читая прайс/описания из **Google Sheets**.
- Помогает с выбором курса, если клиент не определился.
- Показывает только реально свободные слоты, сверяясь с **Google Calendar**.
- Собирает контактные данные (имя, email, телефон) и тему консультации.
- Создаёт встречу в календаре и пишет строку заявки в лист «Записи».
- Держит контекст диалога (буферная память на 30 сообщений).

---

## Стек

| Компонент | Технология |
|---|---|
| Оркестратор | [n8n](https://n8n.io/) |
| LLM | OpenAI `gpt-4o-mini` |
| Фреймворк агента | `@n8n/n8n-nodes-langchain` (AI Agent + Tools) |
| Данные о курсах и заявки | Google Sheets |
| Календарь | Google Calendar |
| Канал общения | встроенный Chat Trigger n8n (легко заменить на Telegram/сайт) |

---

## Архитектура

```mermaid
flowchart LR
    User([Клиент]) -->|сообщение| Trigger[Chat Trigger]
    Trigger --> Agent[AI Agent<br/>gpt-4o-mini]

    Memory[(Simple Memory<br/>30 сообщений)] -.-> Agent
    LLM[OpenAI Chat Model] -.-> Agent

    Agent -.->|tool: read courses| SheetsRead[Google Sheets<br/>Курсы IT]
    Agent -.->|tool: check availability| CalRead[Google Calendar<br/>freebusy]
    Agent -.->|tool: create event| CalWrite[Google Calendar<br/>create event]
    Agent -.->|tool: append row| SheetsWrite[Google Sheets<br/>Записи]

    CalWrite --> User
    SheetsWrite --> Manager([Менеджер])
```

Агент сам решает, какой инструмент вызвать, и передаёт параметры через
выражение n8n `$fromAI('field_name', 'type')`.

---

## Структура репозитория

```
.
├── workflow/
│   └── assistant.workflow.json     # Очищенный workflow для импорта в n8n
├── docs/
│   ├── setup.md                    # Пошаговая установка
│   └── system-prompt.md            # Системный промпт агента
├── screenshots/                    # Скриншоты UI (опционально)
├── .env.example                    # Список нужных credentials
├── CHANGELOG.md
├── CONTRIBUTING.md
└── README.md
```

---

## Быстрый старт

1. Установите/откройте n8n (Cloud, Desktop или self-hosted).
2. В n8n: **Workflows → Import from File** → выберите
   [`workflow/assistant.workflow.json`](workflow/assistant.workflow.json).
3. Подключите три credentials в n8n (OpenAI, Google Calendar, Google Sheets) —
   список и описание в [`.env.example`](.env.example).
4. Подставьте свои значения вместо плейсхолдеров (см. ниже).
5. Подготовьте Google Sheets с двумя листами: `Курсы IT` и `Записи` (структура
   в [`docs/setup.md`](docs/setup.md)).
6. Активируйте workflow и протестируйте через встроенный чат n8n.

Подробная инструкция — в [`docs/setup.md`](docs/setup.md).

![Пример диалога с ассистентом](screenshots/chat-demo.png)

---

## Плейсхолдеры в workflow

В `workflow/assistant.workflow.json` оставлены явные плейсхолдеры — найдите
их и замените на свои значения:

| Плейсхолдер | Что подставить |
|---|---|
| `YOUR_CALENDAR_ID@gmail.com` | Email-адрес рабочего Google-календаря |
| `YOUR_GOOGLE_SHEETS_ID` | ID Google-таблицы (из URL) |
| `YOUR_RECORDS_SHEET_GID` | `gid` листа «Записи» |
| `REPLACE_WITH_OPENAI_CREDENTIAL_ID` | ID credential OpenAI в n8n |
| `REPLACE_WITH_GCAL_CREDENTIAL_ID` | ID credential Google Calendar в n8n |
| `REPLACE_WITH_GSHEETS_CREDENTIAL_ID` | ID credential Google Sheets в n8n |
| `REPLACE_WITH_NEW_ID` / `REPLACE_WITH_NEW_WEBHOOK_ID` | n8n присваивает новые ID автоматически при импорте |

---

## Известные ограничения и идеи на развитие

- В workflow поле `useAppend` управляется самим LLM через `$fromAI(...)` —
  поведение может быть недетерминированным; рекомендуется зафиксировать значение.
- Часовой пояс берётся из настроек n8n (`DateTime.local()`), желательно
  явно указать TZ клиента в промпте.
- После записи нет уведомлений менеджеру — легко добавить узел Telegram /
  Email / Bitrix24 после ветки `Append row`.
- Нет валидации JSON, который агент собирает перед вызовом календаря —
  стоит добавить `If` / `Code` node для контроля.
- Встроенный Chat Trigger удобен для теста; для прод-канала подключите
  Telegram / WhatsApp / виджет на сайте.

См. [`CHANGELOG.md`](CHANGELOG.md) для истории изменений.

---

## Лицензия

All rights reserved.

Код предоставляется как кейс из портфолио. Для использования в коммерческих
проектах напишите автору.

---

## Контакты

Если нужно адаптировать ассистента под ваш бизнес — свяжитесь со мной через
GitHub Issues или личные контакты.
