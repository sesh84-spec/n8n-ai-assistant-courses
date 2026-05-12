# Установка и настройка

Пошаговая инструкция по разворачиванию AI-ассистента в вашем инстансе n8n.

## Требования

- n8n версии **1.50+** (нужны узлы `@n8n/n8n-nodes-langchain` свежих версий).
  Подойдёт n8n Cloud, n8n Desktop или self-hosted (Docker).
- Аккаунт **OpenAI** с API-ключом и доступом к модели `gpt-4o-mini`.
- Google-аккаунт с доступом к **Google Calendar** и **Google Sheets**.
- 10–15 минут на настройку.

---

## Шаг 1. Подготовка Google Sheets

Создайте таблицу с двумя листами.

### Лист 1 — `Курсы IT` (`gid=0`)

Колонки (минимум):

| Название курса | Описание | Формат | Стоимость | Дата старта | Длительность | Контакт |
|---|---|---|---|---|---|---|

Заполните строками со своими курсами.

### Лист 2 — `Записи` (любой `gid`)

Шапка точно такая (на русском, важен порядок имён):

| Дата и время заявки | Имя | Email | Телефон | Название курса | Тематика (если не выбрал курс) | Дата/время консультации | Комментарий |
|---|---|---|---|---|---|---|---|

Запишите:

- **ID документа** — из URL: `docs.google.com/spreadsheets/d/<ID>/edit`.
- **GID листа «Записи»** — из URL после `#gid=`.

---

## Шаг 2. Подготовка Google Calendar

Создайте отдельный календарь (рекомендуется не личный, а специальный для
записей) и запомните его email-идентификатор, например:
`abc123@group.calendar.google.com`.

---

## Шаг 3. Credentials в n8n

В n8n создайте три credentials и запомните их `id` (видно в URL credential):

| Credential | Тип в n8n | Что нужно |
|---|---|---|
| OpenAI | `OpenAI API` | API-ключ OpenAI (`sk-...`) |
| Google Calendar | `Google Calendar OAuth2 API` | OAuth-доступ Google (включить Calendar API в Cloud Console) |
| Google Sheets | `Google Sheets OAuth2 API` | OAuth-доступ Google (включить Sheets API в Cloud Console) |

> Для Google нужен проект в Google Cloud Console с включёнными
> Calendar API и Sheets API и настроенным OAuth Consent Screen.
> Подробности — в [официальной документации n8n](https://docs.n8n.io/integrations/builtin/credentials/google/).

---

## Шаг 4. Импорт workflow

1. В n8n: **Workflows → +Add Workflow → Import from File**.
2. Выберите файл `workflow/assistant.workflow.json` из этого репозитория.
3. n8n импортирует workflow и автоматически назначит новые `id` узлам и
   `webhookId` триггеру (поля `REPLACE_WITH_NEW_ID` исчезнут сами).

---

## Шаг 5. Подстановка значений

Откройте импортированный workflow и пройдитесь по узлам:

### `OpenAI Chat Model`

- Credential → выберите свой **OpenAI account**.
- При желании поменяйте `gpt-4o-mini` на `gpt-4o` для лучшего качества.

### `Get availability in a calendar in Google Calendar`

- Credential → ваш **Google Calendar account**.
- Calendar → выберите свой календарь из списка
  (вместо `YOUR_CALENDAR_ID@gmail.com`).

### `Create an event in Google Calendar`

- То же самое: подключите Calendar credential и выберите календарь.

### `Get row(s) in sheet in Google Sheets`

- Credential → ваш **Google Sheets account**.
- Document → выберите свой документ (вместо `YOUR_GOOGLE_SHEETS_ID`).
- Sheet → выберите лист `Курсы IT`.

### `Append row in sheet in Google Sheets`

- Credential → ваш **Google Sheets account**.
- Document → тот же документ.
- Sheet → лист `Записи`.
- Проверьте, что схема колонок совпадает с шапкой в таблице.

---

## Шаг 6. Тест

1. Сохраните workflow.
2. Активируйте переключатель **Active** (вверху).
3. В узле `When chat message received` нажмите **Open Chat** — откроется
   тестовый чат прямо в n8n.
4. Напишите: *«Расскажи о курсах»* — ассистент должен прочитать таблицу
   и кратко описать варианты.
5. Запишитесь на консультацию: *«Хочу записаться на курс по Python»* — бот
   спросит контактные данные, предложит свободный слот и подтвердит запись.
6. Проверьте, что в **Google Calendar** появилось событие, а в листе
   **Записи** — новая строка.

---

## Шаг 7. (Опционально) Подключите свой канал

Замените `When chat message received` на:

- **Telegram Trigger** — если хотите бота в Telegram.
- **Webhook** + ваш виджет — если встраиваете чат на сайт.
- **WhatsApp Business Cloud** — для WhatsApp.

Остальная часть workflow менять не нужно.

---

## Возможные проблемы

- **`unauthorized` от Google** — обновите OAuth Consent Screen и заново
  авторизуйте credential в n8n.
- **Бот не находит свободные слоты** — проверьте часовой пояс инстанса n8n
  (Settings → Personal → Timezone) и календаря.
- **Запись попадает не в те колонки** — сверьте порядок и точные названия
  колонок в листе `Записи` с маппингом в узле `Append row`.
- **OpenAI rate limit / 429** — увеличьте лимиты в аккаунте OpenAI или
  переключитесь на более дешёвую модель.
