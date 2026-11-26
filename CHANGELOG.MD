# Changelog

## v1.3.1

Минимальная версия Go поднята до 1.27.4. API и поведение пакета не изменились.

### Изменено

- `go.mod`: `go 1.27.3` → `go 1.27.4`. Причина — GO-2026-6859 (`net/http`, гонка заголовков в
  `MaxBytesReader` роняет HTTP/1-сервер), исправлена в go1.27.4.
- `gosdk-core` → v1.3.1 (тот же подъём Go).

### ⚠️ Изменения поведения

- Потребителю нужен Go ≥ 1.27.4: после `go get` этой версии в его `go.mod` станет `go 1.27.4`.
  С `GOTOOLCHAIN=auto` toolchain скачается сам; с `GOTOOLCHAIN=local` на Go < 1.27.4 или в образе
  без доступа к `proxy.golang.org` сборка упадёт — образ сборки `golang:1.27.4`.

## v1.3.0

Зависимости: `gosdk-core` v1.3.0.

Маска пароля при печати конфига, дедлайн контекста по умолчанию, методы хелпера с контекстом, удаление, проверка
ключа и блокировка с токеном владельца. Сигнатуры существующих методов не изменились, новых переменных окружения нет.

### Изменения поведения
- `REDIS_CONTEXT_TIMEOUT_ENABLED` по умолчанию `true`: не заданная переменная — дедлайн и отмена `context.Context`
  прерывают вызов Redis (раньше go-redis ждал ответа до `REDIS_READ_TIMEOUT_MS`). Прежнее поведение —
  `REDIS_CONTEXT_TIMEOUT_ENABLED=false`. Касается `RedisKernel`; в `RedisConfig{}`, собранном вручную, нулевое
  значение — `false`, как раньше.
- `SetArray` с пустым срезом или `nil` пишет `[]` (раньше ничего не писал и не трогал старое значение): пустой
  результат кешируется, `GetArray` возвращает пустой срез.
- `config.RedisConfig` при печати (`%v`, `%+v`, `%#v`, `%s`) и в JSON выводит пароль как `***`.

### Добавлено
- `String`, `GoString`, `MarshalJSON` у `config.RedisConfig` — маска пароля (как у `PostgresDbConfig` в postgres-core).
- Варианты методов хелпера с контекстом вызова первым аргументом: `GetStructContext`, `SetStructContext`,
  `GetStringContext`, `SetStringContext`, `GetArrayContext`, `SetArrayContext`, `MSetStructContext`,
  `MGetStructContext`.
- `Delete(keys...)`, `Exists(key)` и их `...Context`.
- `TryLock(key, ttl)` / `Unlock(key, token)` (и `...Context`) — блокировка со случайным токеном владельца; снимается
  только владельцем (скрипт сравнения и удаления), ttl ≤ 0 — `ErrLockTTL`.
- Тесты хелпера на miniredis (зависимость только тестов).

## v1.2.0

Необязательный Redis. По умолчанию поведение не изменилось.

### Добавлено

- `REDIS_OPTIONAL=true` (`config.RedisConfig.Optional`) — недоступный при старте Redis не останавливает
  приложение: `RedisKernel.Init` пишет WARN и продолжает, клиент регистрируется в DI и подключается сам, когда
  Redis поднимется; до этого вызовы Redis возвращают ошибку. Прощаются только сетевые ошибки (отказ в соединении,
  тайм-аут, DNS, обрыв); ошибка ответа Redis (`WRONGPASS`, `NOAUTH`, неверный номер БД) останавливает старт и с
  `REDIS_OPTIONAL`. По умолчанию — ошибка старта, как раньше.

## v1.1.0

`gosdk-core` поднят до v1.1.0. API пакета не изменился.

### Изменено
- `gosdk-core` v1.0.29 → v1.1.0.

### ⚠️ Изменения поведения
- Требует gosdk-core v1.1.0: поднимать вместе с gosdk-http-core ≥ v1.2.0, иначе сервис теряет AppInfo
  (имя сервиса) в логах запросов и событиях Sentry.
- Логгер core экранирует управляющие символы: запись лога — одна строка; `logger.Dump` — одна строка JSON.

## v1.0.15

Минимальная версия Go поднята до 1.27.3. API и поведение пакета не изменились.

### Изменено
- `go.mod`: `go 1.26.0` → `go 1.27.3`. Причина — уязвимости стандартной библиотеки go1.26.0
  (`govulncheck`), исправлены в новых версиях Go. На go1.27.3 `govulncheck` уязвимостей стандартной библиотеки не находит.
- `gosdk-core` поднят до v1.0.29 (переход на Go 1.27.3, API не изменился).

### ⚠️ Изменения поведения
- Потребителю нужен Go ≥ 1.27.3: после `go get` этой версии в его `go.mod` станет `go 1.27.3`.
  С `GOTOOLCHAIN=auto` toolchain скачается сам; с `GOTOOLCHAIN=local` на Go < 1.27.3 или в образе
  без доступа к `proxy.golang.org` сборка упадёт — образ сборки `golang:1.27.3`.

## v1.0.14

### Изменено
- `gosdk-core` поднят до v1.0.28: `logger.Error` пишет на уровне Error.

## v1.0.10, v1.0.11

### Добавлено
- Таймауты и повторы клиента: `REDIS_DIAL_TIMEOUT_MS`, `REDIS_READ_TIMEOUT_MS`, `REDIS_WRITE_TIMEOUT_MS`, `REDIS_MAX_RETRIES`. Не заданы — значения go-redis по умолчанию, поведение не меняется.
- `app.NewRedisOptions(cfg)` — сборка `redis.Options` из конфига.
- `REDIS_CONTEXT_TIMEOUT_ENABLED` — передаётся в `redis.Options.ContextTimeoutEnabled`: вызов прерывается по дедлайну или отмене контекста. Не задан — `false`, поведение не меняется.

### Исправлено
- `REDIS_USER`, `REDIS_POOL_SIZE`, `REDIS_IDLE_TIMEOUT`, `REDIS_MAX_CONN_LIFETIME` читались, но не передавались клиенту. Теперь применяются (`IDLE_TIMEOUT` и `MAX_CONN_LIFETIME` — в секундах). `REDIS_USER` передаётся только если задан явно.
- Пароль Redis больше не выводится в лог при старте.
