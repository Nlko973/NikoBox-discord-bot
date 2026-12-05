# NikoBox

[English README](README.md)

> 🌐 Интерфейс бота на английском. Некоторые внутренние функции администрирования и веб-панели могут быть на русском.

Музыкальный бот для Discord с веб-панелью на Next.js и потоковым воспроизведением через Lavalink, рассчитанный на развёртывание.

## Возможности

- Слэш-команды Discord.js v14 и TypeScript: `/play`, `/pause`, `/resume`, `/skip`, `/stop`, `/queue`, `/shuffle`, `/repeat`, `/volume`, `/seek`, `/nowplaying`
- Потоковое воспроизведение через Lavalink v4 без локального хранения аудио
- Видео и плейлисты YouTube, текстовый поиск
- Поддержка ссылок на треки, альбомы и плейлисты Spotify: через публичный адрес встраивания Spotify формируется поисковый запрос для каждого трека
- Отдельные очереди для серверов Discord, повтор, перемешивание, громкость, переход к позиции и перемотка вперёд/назад
- Веб-панель с управлением по серверам Discord, обновлениями через WebSocket, удалением и перестановкой треков, очисткой очереди и управлением позицией воспроизведения
- Развёртывание через Docker Compose с политиками перезапуска
- Установщик для небольших VPS с Ubuntu 24.04

## Быстрая установка на VPS

1. Создайте приложение Discord и бота в [Discord Developer Portal](https://discord.com/developers/applications).
2. Активируйте бота, скопируйте его токен как `DISCORD_TOKEN`, ID приложения как `DISCORD_CLIENT_ID` и пригласите бота с областями доступа `bot` и `applications.commands`.
3. Клонируйте репозиторий и запустите установку:

```bash
git clone <your-repo-url> NikoBox
cd NikoBox
./install.sh
```

При первом запуске `install.sh` создаёт `.env` и останавливается, если обязательные секреты ещё содержат заглушки. Заполните `.env` и запустите скрипт повторно:

```bash
./install.sh
```

Установщик устанавливает `git`, Docker Engine и плагин Docker Compose, если их нет, создаёт `.env` из `.env.example`, собирает образы бота и веб-панели, запускает Lavalink, бота и панель через `docker compose`, дожидается проверок состояния и выводит адреса и статус сервисов.

## Переменные окружения

Обязательные:

```env
DISCORD_TOKEN=...
DISCORD_CLIENT_ID=...
DASHBOARD_ADMIN_TOKEN=...
LAVALINK_PASSWORD=...
```

Необязательные переменные провайдера:

```env
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=
```

Текущая реализация рассчитана на VPS с ограниченными ресурсами: ссылки Spotify преобразуются через публичный адрес встраивания в поисковые запросы для отдельных треков, которые затем ставятся в очередь через YouTube/SoundCloud и Lavalink. Учётные данные Spotify API не требуются.

## Сервисы

- `lavalink` — аудиоузел, внутренний порт `2333`
- `bot` — клиент Discord и API REST/WebSocket для панели, порт хоста по умолчанию `4000`
- `web` — панель Next.js, порт хоста по умолчанию `3000`

Все сервисы используют `restart: unless-stopped` и автоматически запускаются вместе с Docker после перезагрузки.

## Команды

```bash
docker compose ps
docker compose logs -f
docker compose logs -f bot
docker compose restart
docker compose down
docker compose up -d --build
```

## Обновление

```bash
git pull
docker compose up -d --build
docker compose ps
```

Для предсказуемого развёртывания задайте тег перед сборкой:

```bash
export NIKOBOX_TAG=2026-06-21
docker compose build
docker compose up -d
```

## Откат

Сохраните предыдущий тег образа Docker и выполните:

```bash
./scripts/rollback.sh previous
```

Или вручную:

```bash
export NIKOBOX_TAG=previous
docker compose up -d --no-build bot web
```

## Настройка Lavalink

Настройки находятся в `lavalink/application.yml`.

Что важно для VPS с ограниченными ресурсами:

- Размер кучи Java задаёт `JAVA_OPTS` в `.env`; по умолчанию `-Xms128m -Xmx512m`.
- Локальный источник звука отключён. NikoBox не сохраняет аудиофайлы.
- Интервал обновления плеера позволяет отслеживать прогресс на панели без лишней нагрузки на процессор.
- Для YouTube используется плагин Lavalink.

Если поведение YouTube изменится, обновите зависимость плагина в `lavalink/application.yml`, затем выполните:

```bash
docker compose up -d --build lavalink
```

## Веб-панель

Откройте `http://your-vps-ip:3000` и введите `DASHBOARD_ADMIN_TOKEN`.

При запуске воспроизведения из веб-панели укажите ID голосового канала Discord: браузер не знает, в каком канале вы сейчас находитесь. Слэш-команда `/play` может определить канал по участнику Discord.

Если открываете доступ извне, разместите панель за обратным прокси с HTTPS и используйте надёжный `DASHBOARD_ADMIN_TOKEN`.

## Устранение неполадок

**`401 Unauthorized` в веб-панели:** введённый токен администратора должен совпадать с `DASHBOARD_ADMIN_TOKEN`.

**Бот онлайн, но команды не появились:** при заданном `DISCORD_GUILD_IDS` команды для конкретных серверов появляются сразу, глобальным командам может потребоваться время. Проверьте, что `DISCORD_CLIENT_ID` содержит ID приложения, а не ID пользователя бота.

**Нет звука:** проверьте `docker compose logs -f lavalink`, права подключения и речи в голосовом канале и совпадение `LAVALINK_PASSWORD` в `.env` и `docker-compose.yml`.

**Заканчивается память VPS:** уменьшите `JAVA_OPTS`, например до `-Xms96m -Xmx384m`. На VPS с 1 ГБ ОЗУ избегайте других тяжёлых сервисов.

**Нет обновлений веб-панели по WebSocket:** для доступа из браузера задайте `NEXT_PUBLIC_BOT_WS_URL=ws://your-vps-ip:4000/ws`; при HTTPS используйте `wss://...`.

## Локальная разработка

```bash
npm install
npm run build -w @nikobox/shared
npm run dev -w @nikobox/bot
npm run dev -w @nikobox/web
```

Для локальной проверки звука запустите Lavalink в Docker:

```bash
docker compose up -d lavalink
```
