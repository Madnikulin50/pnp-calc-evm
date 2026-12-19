# pnp-calc-evm

Сервис расчёта инвестиционных метрик (EVM). Образ: `docker.io/madnikulin50/pnp-calc-evm:<tag>` (порт :8088).

## Отладка в IDE

Готовые конфигурации в репозитории: GoLand — `.run/calc-evm.run.xml` (откройте каталог репозитория как проект, запустите «calc-evm (debug)»), VSCode — `.vscode/launch.json` (F5, delve).

1. Скопируйте `.env.example` в `.env` (в git не попадает) и заполните: `AGENT_SHARED_SECRET`/`TOKEN` — из `.env` нужного стенда (`docker-conf/<стенд>/.env` монорепы), `LOWCODE_API` — origin платформы: GoLand `http://localhost:3333` или стенды test9 `:28083`, test11 `:28084`, test13 `:28088`, test14 `:28089`.
2. Запускайте под отладчиком — env подхватывается из `.env` (VSCode) или из конфигурации (GoLand).
3. Отладка с правкой SDK: временный `replace github.com/madnikulin50/pnp-agent-sdk => ../pnp-agent-sdk` в `go.mod` (не коммитить; CI проверяет отсутствие replace).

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
