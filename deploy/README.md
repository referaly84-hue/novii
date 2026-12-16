# Деплой «Вирт РПЛ» на свой VPS

## Как устроен сервер
- **VPS** запускает основной процесс (`server.ts` → `server.js`, фронтенд `dist/`, PostgreSQL / `data/`, симуляцию матчей, Telegram-бота и проверку Adsgram S2S).
- Перед Node.js (порт `3000`) ставится **Caddy** или **Nginx** с SSL-сертификатом Let's Encrypt и отдельной настройкой без буферизации для SSE-трансляций (`/api/live/*`).

---

## Быстрая установка на чистый VPS
1. Запусти скрипт подготовки и клонирования:
   ```bash
   bash deploy/vps-server/setup-vps.sh
   ```
2. Перенеси секреты и данные в `/opt/virt-rpl`:
   - `secrets.json` (ключи Gemini, `tgToken`, `databaseUrl`, `alertChatIds` и т.д.)
   - Если данные хранятся локально в файлах (без внешнего PostgreSQL), перенеси папку `data/` и `club_codes.json`.
3. Создай `/opt/virt-rpl/.env` и укажи свой домен:
   ```env
   NODE_ENV=production
   PORT=3000
   APP_URL=https://твой-домен.ru
   ```
4. Скопируй `deploy/vps-server/server-patch.mjs` и `deploy/vps-server/ecosystem.config.cjs` в `/opt/virt-rpl/`, примени патч, собери и запусти через PM2:
   ```bash
   cd /opt/virt-rpl
   node server-patch.mjs
   npm run build
   pm2 start ecosystem.config.cjs
   pm2 save
   pm2 startup
   ```
5. Подключи **Caddy** (`deploy/vps-server/Caddyfile`) или **Nginx** (`deploy/vps-server/nginx.conf`), указав в них свой домен.
