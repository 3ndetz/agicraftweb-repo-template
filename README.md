# agicraftweb-repo-template

Шаблон **веб-части** для связки «сайт + Minecraft-сервер»: один Caddy (reverse-proxy
с автоматическим HTTPS) обслуживает и обычный сайт, и фронтенд/бэкенд майнкрафт-сайта.

Это вычищенный от приватных данных шаблон. Парный репозиторий с сервером —
[`agicraftmc-repo-template`](https://github.com/3ndetz/agicraftmc-repo-template).
Разбор «как и зачем» — в статье на Habr (ссылка появится после публикации).

> ⚠️ **Шаблон.** Домены заменены на `example.com`, фронтенд — заглушка. Подставь своё.

## Что внутри
- **`Caddyfile`** — reverse-proxy: главный сайт, поддомен под автоматизацию (n8n),
  и блок майнкрафт-сайта, который ходит в бэкенд/фронтенд из репозитория сервера.
- **`docker-compose.yml`** — Caddy + пример фронтенда + n8n.
- **`frontend/`** — минимальный статический сайт-заглушка (замени своим).

## Связка с сервером (главное)
Caddy и контейнеры сервера (`agicraftmc`) подключены к одной внешней docker-сети
`minecraft_network`. Поэтому из веб-части можно проксировать прямо в
`agicraft_backend` / `agicraft_frontend`, которые живут в репозитории сервера:

```caddy
mc.{$MC_DOMAIN} {
    handle_path /api/* { reverse_proxy agicraft_backend:3000 }
    handle           { reverse_proxy agicraft_frontend:80 }
}
```

Итог: сайт и сервер — одна связка в Docker. Их можно править вместе и катить
**одним коммитом** (у каждого репо свой CI/CD, общая docker-сеть их соединяет).

## Быстрый старт
```bash
# подними сначала сервер (agicraftmc), он создаёт сеть minecraft_network
docker compose up -d
```
Домены задаются через env в `docker-compose.yml` (`DOMAIN`, `MC_DOMAIN`).

## Лицензия
MIT.
