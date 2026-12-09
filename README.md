# BlockCraft

Воксельная песочница в браузере. Работает **полностью офлайн** (PWA): после первого открытия игра кэшируется и запускается без интернета.

## Запуск локально

Service worker работает только по http(s), поэтому открывайте через локальный сервер:

```bash
python3 -m http.server 8000
# затем откройте http://localhost:8000
```

(Сам `index.html` можно открыть и двойным кликом, но офлайн-кэш при этом не включится.)

## Публикация на GitHub Pages

1. Создайте репозиторий на GitHub и загрузите в него все файлы из этого архива:
   ```bash
   git init -b main
   git add .
   git commit -m "BlockCraft"
   git remote add origin https://github.com/<ваш-логин>/<репозиторий>.git
   git push -u origin main
   ```
2. В репозитории: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. После пуша workflow `.github/workflows/pages.yml` задеплоит игру. Адрес: `https://<ваш-логин>.github.io/<репозиторий>/`.

## Установка как приложение / офлайн

Откройте адрес один раз с интернетом, затем «Установить приложение» (Chrome/Edge) или «На экран Домой» (Safari). После этого игра запускается без сети.

## Структура

| Путь | Назначение |
|------|-----------|
| `index.html` | сама игра (three.js встроен) |
| `sw.js` | service worker для офлайн-режима |
| `manifest.webmanifest` | манифест PWA |
| `fonts/` | шрифты Nunito, VT323, Press Start 2P (OFL) |
| `icons/` | иконки приложения |
| `.github/workflows/pages.yml` | автодеплой на GitHub Pages |

Версия кэша подставляется автоматически из коммита при деплое. Если правите файлы вручную без workflow, поменяйте `VERSION` в `sw.js`, чтобы у игроков обновился кэш.

Сохранения хранятся в `localStorage` браузера.

## Лицензии

Шрифты распространяются под SIL Open Font License. Лицензию на сам код игры добавьте на своё усмотрение (файл `LICENSE`).
