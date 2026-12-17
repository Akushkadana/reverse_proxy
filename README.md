# proxy-lab

Стенд для лабораторной работы «Reverse proxy и балансировка нагрузки».

## Состав

| Сервис | Порт | Назначение |
|---|---|---|
| app1, app2, app3 | — | приложения traefik/whoami (бэкенды) |
| web | — | приложение для Traefik (масштабируется) |
| nginx | 8080 | веб-сервер, reverse proxy, кэш, rate limit |
| haproxy | 8081, 8404 | балансировщик с health check и статистикой |
| traefik | 8082, 8090 | прокси с автообнаружением контейнеров и dashboard |
| caddy | 8083 | прокси с минимальным конфигом |

## Запуск

```bash
docker compose pull
docker compose up -d app1 app2 app3
docker compose up -d nginx haproxy traefik web caddy
```

## Проверка

```bash
curl localhost:8080/app/   # nginx
curl localhost:8081        # HAProxy
curl localhost:8082        # Traefik
curl localhost:8083        # Caddy
```

## Остановка

```bash
docker compose down
```

Отчёт: [REPORT.md](REPORT.md)
