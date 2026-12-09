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

## Сборка APK на GitHub

Workflow `.github/workflows/apk.yml` сам собирает APK при каждом пуше в `main` (Actions → Build APK). Готовый файл лежит в **Releases** и в артефактах запуска.

**Название и ID** – в файле `app.config.json`:
```json
{ "appName": "BlockCraft", "appId": "com.example.blockcraft", "versionName": "1.0.0" }
```
`appId` – уникальный ID пакета: строчные буквы, точки, например `com.ivan.blockcraft`.
Можно и без правки файла: Actions → Build APK → Run workflow, и вписать название/ID в поля.

**Иконка** – замените `assets/icon-only.png` (квадрат 1024×1024, PNG).
**Заставка** – `assets/splash.png` (2732×2732, рисунок по центру).
Остальные размеры создаются автоматически.

APK подписан отладочным ключом: ставится на телефон напрямую («установка из неизвестных источников»), но не подходит для Google Play.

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
| `.github/workflows/pages.yml` | автодеплой сайта на GitHub Pages |
| `.github/workflows/apk.yml` | сборка APK |
| `app.config.json` | название, ID и версия приложения |
| `assets/` | иконка и заставка для APK |

Версия кэша подставляется автоматически из коммита при деплое. Если правите файлы вручную без workflow, поменяйте `VERSION` в `sw.js`, чтобы у игроков обновился кэш.

Сохранения хранятся в `localStorage` браузера.

## Лицензии

Шрифты распространяются под SIL Open Font License. Лицензию на сам код игры добавьте на своё усмотрение (файл `LICENSE`).
