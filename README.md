# pnp-calc-evm

Сервис расчёта инвестиционных метрик (EVM). Образ: `docker.io/madnikulin50/pnp-calc-evm:<tag>` (порт :8088).

## Сборка и тесты

```bash
make test        # go test ./...
make build-linux
make ddebug      # локальный образ pnp-calc-evm:dev
```

## Локальный запуск

```bash
docker run --rm -p 8088:8088 pnp-calc-evm:dev
```

## Релиз

Пуш тега `vX.Y.Z` → GitHub Actions публикует образ `pnp-calc-evm:X.Y.Z` + `:latest` в Docker Hub.

## Зависимости

`github.com/madnikulin50/pnp-checkkit` (тег v1.0.0+) — см. [pnp-checkkit](../pnp-checkkit).
