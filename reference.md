# Чек-лист Outlook и разбор ошибок

Движок Outlook desktop — Word: он не понимает современный CSS. Пункты ниже — то, что прошло финальное письмо CSI (v9), и то, на чём споткнулись черновики v1–v8. Читать на шаге 4 процесса и при любой правке вёрстки.

## Каркас
- [ ] Вёрстка только вложенными таблицами `role="presentation"` c `cellpadding="0" cellspacing="0" border="0"` и `style="border-collapse:collapse"`; flexbox, grid, `position` не используются.
- [ ] CSS инлайновый, в `style` на каждом элементе; `<style>`-блоки и классы не используются (desktop игнорирует, Outlook.com может отрезать).
- [ ] Карточка — таблица фиксированной ширины `width="640"` внутри внешней таблицы `width="100%"` с `<td align="center" style="padding:24px 12px;">`.
- [ ] Ширина задана атрибутом `width` и `style="width:640px"` одновременно; `max-width` — только подстраховка для мобильных, в desktop Outlook не работает.

## Отступы
- [ ] `margin` не используется: вертикальные отступы — спейсер-строки `<td height="16" style="height:16px; font-size:0; line-height:0;">&nbsp;</td>`.
- [ ] В пустой ячейке всегда `&nbsp;` (иначе схлопнется) и `font-size:0; line-height:0` (иначе добавит высоту).
- [ ] Горизонтальные зазоры между плашками — пустая ячейка `<td width="10" style="width:10px; ...">`, не gap.

## Цвет и фон
- [ ] Фон каждого цветного блока продублирован: `bgcolor="..."` + `style="background-color:..."`.
- [ ] Скругления: `border-radius` рисуется в modern clients и игнорируется в desktop Outlook — квадратные углы там приемлемая деградация. Нужно «настоящее» скругление кнопки в desktop — VML-ghost; кнопка-таблица с `bgcolor` рисуется везде, в v9 VML не понадобился.
- [ ] Текстовые ячейки с явным `font-family:Arial, Helvetica, sans-serif`; веб-шрифты не используются.

## Картинки
- [ ] Никаких `data:image/...;base64` — desktop Outlook их не рисует, а черновики v1–v8 раздувались до 100–570 КБ именно из-за них. Только прямые URL.
- [ ] Хостинг постоянный и публичный: у CSI-письма репозиторий `susotoze13-afk/mark-csi-mail-assets`, ссылки `https://raw.githubusercontent.com/...`.
- [ ] У `<img>`: `width` и `height` в атрибутах и в style, `display:block; border:0; outline:none;`, осмысленный `alt` — он показывается в Outlook, пока картинки не загрузились.
- [ ] Баннер задан фиксированными 640×213 (пропорция макета 1500×500), не `height:auto`.

## Ссылки и текст
- [ ] CTA — `<a>` в ячейке с `bgcolor`, `display:inline-block`, `text-decoration:none`; обёртка — таблица со `border-radius`.
- [ ] Под кнопкой — видимая ссылка текстом (для клиентов с выключенными картинками и корпоративных фильтров), длинный URL с `word-break:break-all`.
- [ ] Прехедер — первый элемент `<body>`: `<div style="display:none; font-size:1px; line-height:1px; max-height:0; max-width:0; opacity:0; overflow:hidden; mso-hide:all;">`.
- [ ] Плашки-статистика — `white-space:nowrap`; прочие длинные токены — `word-break:break-all`.

## Голова документа
- [ ] MSO-блок в `<head>`: условие `<!--[if mso]>` с `AllowPNG` и `PixelsPerInch 96`.
- [ ] `<meta http-equiv="X-UA-Compatible" content="IE=edge">`; на `<body>` — `-webkit-text-size-adjust:100%`.

## Тест (шаг 5)
- [ ] Письмо собрано в `.eml`, открыто в desktop Outlook, снят скриншот.
- [ ] Итерации нумеруются: `имя-vN.html` + `имя-vN-preview.png`; финал — версия без префикса `draft`.
