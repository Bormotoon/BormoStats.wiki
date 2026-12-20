# Быстрый старт и установка

Начиная с `v1.5.5`, BormoStats поставляется как **самодостаточный Docker-appliance (Zero-Host-Dependency)** — на хосте не требуются Python, `.venv` или Node.js.

## 1. Требования

- **Docker** с плагином **Docker Compose v2**
- **`make`**
- Минимум 4 ГБ ОЗУ (рекомендуется 8+ ГБ при большом каталоге и включённом Metabase)
- Ключи маркетплейсов **не нужны** на этапе установки — их можно подключить позже через веб-интерфейс

## 2. Установка в Docker (рекомендуется)

```bash
git clone https://github.com/Bormotoon/BormoStats.git
cd BormoStats
make init ENV=prod    # или ENV=dev / ENV=stage
make up
```

Что происходит автоматически при `make up`:
1. Если `.env` ещё не создан — генерируется из шаблона со стойкими случайными секретами (`ClickHouse`, `Redis`, `ADMIN_API_KEY`, ключи вебхуков и метрик).
2. Генерируются самоподписанные TLS-сертификаты для Nginx (если не указаны свои).
3. Поднимаются `clickhouse` и `redis`, после чего одноразовый init-контейнер **`migrator`** создаёт пользователей БД, накатывает все актуальные миграции (`0001–0078`) и проверяет схему.
4. Запускаются `backend`, `worker`, `beat`, `nginx` и `metabase`.
5. В консоль выводится адрес веб-интерфейса и установочный ключ `ADMIN_API_KEY`.

| Сервис | Адрес по умолчанию | Доступ |
|---|---|---|
| Веб-интерфейс и API (HTTPS) | `https://localhost:18443/ui/` | публичный |
| HTTP → HTTPS редирект | `http://localhost:18080` | публичный |
| Проверка живости | `curl -k https://localhost:18443/health/live` | публичный |
| Metabase (BI) | `http://localhost:13000` | только loopback |
| ClickHouse HTTP | `http://localhost:18123` | только loopback |

## 3. Первый вход и создание владельца

1. Откройте `https://<ваш-сервер>:18443/ui/`.
2. На экране первого запуска создайте учётную запись **Владельца (`owner`)**:
   - Имя и e-mail (логин)
   - Пароль (от 8 символов)
   - Ключ установки **`ADMIN_API_KEY`** из файла `.env`
3. Сохраните `ADMIN_API_KEY` на сервере — для обычного входа он больше не нужен, но потребуется для восстановления пароля владельца или операторских команд.
4. Перейдите в **Настройки → Подключения маркетплейсов** и подключите нужные магазины (подробнее — [[Подключение маркетплейсов|Connecting-Marketplaces]]).

## 4. Безопасное обновление (`make upgrade`)

Для обновления на новую версию используйте встроенную команду:

```bash
git pull
make upgrade
# или с отдельным файлом окружения:
make upgrade ENV_FILE=.env.prod.local
```

`make upgrade` автоматически:
1. Создаёт резервную копию ClickHouse (`scripts/backup.sh`).
2. Обновляет/пересобирает образы.
3. Запускает `migrator` для применения новых миграций.
4. Перезапускает сервисы с `--remove-orphans` и ждёт готовности `/ready`.

## 5. Запуск без Docker (на хосте)

Потребуются **Python 3.14+**, **Node.js 22+**, **ClickHouse 26.3 LTS** и **Redis 8**:

```bash
make init ENV=dev
# укажите CH_HOST и REDIS_URL в .env
make install   # .venv, зависимости, сборка фронтенда, миграции
make run       # backend + Celery worker + Celery beat
```

Для продакшена на сервере без Docker доступны готовые systemd-юниты: `sudo make install-systemd`.

## Полезные команды `make`

| Команда | Назначение |
|---|---|
| `make up` / `make down` / `make ps` / `make logs` | Управление Docker-стеком |
| `make upgrade` | Безопасное обновление с бэкапом и миграциями |
| `make migrate` / `make migrate-status` / `make migrate-verify` | Миграции ClickHouse и проверка rollback-скриптов |
| `make backup` / `make restore-check` | Бэкап ClickHouse и проверка чистого восстановления |
| `make check-tokens` | Проверка токенов маркетплейсов из `.env` |
| `make check` | Линтер, MyPy, манифест миграций и тесты |
