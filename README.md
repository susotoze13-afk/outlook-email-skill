# outlook-email-skill

Скилл для агентов: вёрстка HTML-письма, которое одинаково открывается в **Outlook desktop** (движок Word), Outlook.com, Gmail и мобильных почтовиках.

Собран на реальном кейсе — новогоднем письме-опросе CSI для МАРК: девять версий вёрстки (v1 → v9), от base64-черновиков по 570 КБ до финального письма в 10 КБ, прошедшего проверку в Outlook.

![Финальное письмо](preview.png)

## Состав

| Файл | Что это |
|---|---|
| `SKILL.md` | Процесс: сбор исходных данных → картинки → вёрстка по шаблону → чек-лист → тест в Outlook (`.eml` + скриншот) → сдача |
| `reference.md` | Чек-лист совместимости с Outlook и разбор ошибок версий v1–v8 |
| `template.html` | Готовый каркас письма — финальный CSI-опрос v9 (заменить контент) |
| `preview.png` | Скриншот финального письма |

## Установка

```bash
# Linux / macOS
git clone https://github.com/susotoze13-afk/outlook-email-skill.git ~/.agents/skills/outlook-email

# Windows (PowerShell)
git clone https://github.com/susotoze13-afk/outlook-email-skill.git "$env:USERPROFILE\.agents\skills\outlook-email"
```

Затем продублируйте `SKILL.md`, `reference.md`, `template.html`, `preview.png` в `~/.claude/skills/outlook-email/` (лучше жёсткими ссылками, чтобы правки подхватывались синхронно) и перезапустите сессию или выполните `/reload`.

## Как пользоваться

После установки агент сам подхватит скилл по запросам вроде:

- «сверсти письмо для Outlook»
- «верстка email-рассылки для Outlook»
- «письмо-опрос CSI, сверсти для Outlook»
- «адаптируй это письмо под Outlook»
- «проверь, как письмо выглядит в Outlook»

## Картинки эталонного письма

Живут в отдельном репозитории: [mark-csi-mail-assets](https://github.com/susotoze13-afk/mark-csi-mail-assets).
