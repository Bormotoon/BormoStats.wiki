# Архитектура, Хранилище и API

## Технологический стек

| Компонент | Технологии | Назначение |
|---|---|---|
| **Бэкенд** | FastAPI 0.135, Uvicorn, Python 3.14 | REST API `/api/v1`, $O(N+S)$ движок экономики, RBAC, аудит, health, метрики |
| **Воркеры** | Celery 5.6 | Выделенные очереди `wb`, `ozon`, `ym`, `etl`, автоматизация и действия на МП |
| **Планировщик** | Celery Beat | Инкрементальный сбор, снимки каталога, сверка действий, обслуживание |
| **Хранилище** | ClickHouse 26.3 LTS | Трёхслойная OLAP-модель (`raw_*` → `stg_*` → `mrt_*`) и архив истории (`hist_*`) |
| **Брокер и кэш** | Redis 8 | Брокер Celery, распределённые блокировки и tenant-изолированный `QueryCache` |
| **Фронтенд** | React 19, Vite 8, Tailwind CSS 4, Recharts | SPA под `/ui` с локальными шрифтами (`Manrope`, `IBM Plex Mono`) и генератором `.xlsx` |
| **Прокси** | Nginx 1.31 | Единственная публичная точка входа, TLS, защитные заголовки, кэширование статики |
| **BI** | Metabase | Произвольный SQL и кастомные дашборды под read-only пользователем ClickHouse |

---

## Трёхслойное хранилище ClickHouse (`0001–0078`)

1. **`raw_*`** — сырые ответы официальных API с нормализованными ключами (повторная загрузка идемпотентна).
2. **`stg_*` + `dim_*`** — унифицированная кросс-маркетплейсная модель (`stg_orders`, `stg_sales` с колонкой `fulfillment_model`, `dim_product`, `dim_supply_batch`, `dim_cash_account`, `dim_product_notes`, `dim_sku_adjustment`).
3. **`mrt_*`** — аналитические витрины (`mrt_sales_daily`, `mrt_finance_daily`, `mrt_profit_daily`, `mrt_pnl_monthly`, `mrt_abc_xyz_analysis`, `mrt_price_current`, `mrt_supply_planning_daily`).
4. **Системные таблицы**:
   - `sys_watermarks` — водяные знаки инкрементальной загрузки.
   - `sys_task_runs` (TTL 90 дней) и `sys_audit_log` (TTL 365 дней).
   - `sys_marketplace_actions` — двухфазный журнал записи на площадки.
   - `fct_bidder_decisions` — объяснимая память решений Автобиддера v2.

Все **78 миграций** версионированы в `warehouse/migrations/` и сопровождаются проверенными rollback-скриптами (`make migrate-verify`).

---

## Git-подобное хранилище истории (`/#/history`)

Неизменяемый append-only архив (`hist_objects`, `hist_commits`, `hist_refs`, `hist_changes`) фиксирует каждый снимок карточки товара и каждую загруженную строку отчётов. Вы можете посмотреть состояние любой карточки или таблицы на любую минуту по Москве (`GET /api/v1/history/*`).

---

## REST API и аутентификация

- Все маршруты расположены под `/api/v1` (OpenAPI-спецификация: `/api/v1/openapi.json`).
- **Пользовательские API-ключи (`bsk_<id>_<secret>`)**: показываются один раз, хранятся как солёные `scrypt`-хеши, привязаны к организации и роли (`owner`, `admin`, `manager`, `analyst`, `viewer`). Поддерживают срок действия, ротацию и отзыв.
- **Мастер-ключ оператора (`ADMIN_API_KEY`)**: только для админ-операций (`backfill`, `transforms`, `marts`, `maintenance`); ограничивается по CIDR через `ADMIN_ALLOWED_NETWORKS`.
- **Единый формат ошибок**: `{"detail": "...", "error": {"code": "...", "message": "..."}}`.

### Основные группы эндпоинтов

- **Юнит-экономика v2**: `/economics`, `/economics/operations`, `/economics/export.xlsx`
- **РНП и гипотезы**: `/rnp/plans`, `/rnp/copy-previous`, `/rnp/autofill`, `/rnp/monitoring`, `/rnp/pulse`, `/rnp/export.xlsx`, `/notes`, `/notes/timeline`, `/adjustments`
- **Аналитика и реклама**: `/sales/daily`, `/sales/monthly`, `/funnel/daily`, `/funnel/compare`, `/ads/overview`, `/ads/export.xlsx`, `/stocks/current`, `/kpis`, `/abc-xyz`, `/abc-xyz/export.xlsx`
- **Финдиректор (Owner/Admin)**: `/supplies/*`, `/cashflow/*`, `/balance/*`
- **Цены, Репрайсер, Биддер v2, Отзывы**: `/pricing/*`, `/repricer/*`, `/bidder/*`, `/reviews/*`
- **PIM, История, BormoBridge, Интеграции**: `/pim/*`, `/history/*`, `/bridge/*`, `/integrations/*`, `/extension/*`
