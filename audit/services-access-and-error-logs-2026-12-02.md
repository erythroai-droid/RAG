---
title: "Аудит доступов к сервисам и анализ логов ошибок (2026-12-02)"
date: 2026-12-02
tags:
  - audit
  - monitoring
  - cloud-sentinel
  - supabase
  - vercel
  - github
  - vps
  - n8n
  - make
  - mcp
---

# Аудит доступов к сервисам и анализ логов ошибок (2026-12-02)

Проверка выполнена `2026-12-02 01:16–01:23 (UTC+2)` / `2026-12-01 23:16–23:23 UTC` по всем интеграциям проекта `Ai Monitoring` (Cloud Sentinel), публичным эндпоинтам и подключённым MCP-серверам.

---

## 1. Сводка доступов ко всем сервисам

### Облачные API и сервисы из `.env` (`Ai Monitoring`)

| Сервис | Статус доступа | Детали / Задержка | Пробелы конфигурации |
|---|---|---|---|
| **Vercel API + MCP** | ✅ Работает (`200 OK`) | Аккаунт `erythroai-droid` (`team_8taIBHqbOz05VOVeIAT5HP1g`, Hobby, MFA), 13 проектов (`455 ms`) | `VERCEL_TEAM_ID`, `VERCEL_PROJECT_IDS` пусты в `.env` |
| **Supabase (REST/Auth + MCP)** | ✅ Работает (`200 OK`) | Проект `erythro.ai` (`txyykmjocvbaqgkxlotu`), `ACTIVE_HEALTHY`, Postgres `17.6.1.127`; Auth `1264 ms`, REST `524 ms` | `SUPABASE_ACCESS_TOKEN` пуст в `.env` (но `supabase_mcp` работает) |
| **GitHub API + `gh` CLI** | ✅ Работает (`200 OK`) | Аккаунт `erythroai-droid`, rate limit `4973/5000` (`561 ms`), `gh` scopes: `repo, workflow, read:org, gist` | `GITHUB_REPOSITORIES` в `.env` мониторит только `erythroai-droid/SEO-analytics` (нет `erythro-ai`, `TARGO`, `RAG`) |
| **Google AI / Gemini API** | ✅ Работает (`200 OK`) | Модель `gemini-3.8-flash` отвечает (`5939 ms`), список моделей доступен | — |
| **Telegram Bot API** | ✅ Работает (`200 OK`) | Бот `@Ai_Cloud_Monitoring_bot`, чат `erythro_ai` (`private`, `355 ms`) | — |
| **Make.com API (`eu1`)** | ✅ Работает (`200 OK`) | Пользователь `VADYM`, org `9251091`, 2 активных сценария (`427 ms`) | — |
| **n8n (`n8n.erythro.ai`)** | ⚠️ Частично (`200 OK` на `/healthz`) | `/healthz` → `{"status":"ok"}` (`405 ms`) | **`N8N_API_KEY` пуст в `.env`** — агент не может читать упавшие выполнения (`/api/v1/executions?status=error`) |
| **Cloudflare / Публичные домены** | ⚠️ Частично (HTTP/SSL ОК) | Все 6 доменов `200 OK`, SSL валидны (40–86 дн.) | **`CLOUDFLARE_API_TOKEN` и `CLOUDFLARE_ZONE_ID` пусты в `.env`** — нет доступа к WAF/Analytics/DNS логам |
| **VPS (`46.202.155.56`) SSH** | ✅ Работает (`~/.ssh/config`) | Хост `srv1925548` (uptime 45 дн., диск `19%`, RAM `31.6%`, load `0.21`), ключ `~/.ssh/id_hostinger`, 11/11 Docker-контейнеров запущены и здоровы | — |
| **Локальный Docker Desktop** | ❌ Не запущен | Pipe `dockerDesktopLinuxEngine` не найден | — |

### Подключённые MCP-серверы (Antigravity)

| MCP-сервер | Статус | Детали |
|---|---|---|
| `supabase_mcp` | ✅ Подключён | Проект `erythro.ai` (`txyykmjocvbaqgkxlotu`), логи ClickHouse, SQL, Advisors |
| `google-analytics` | ✅ Подключён | Аккаунт `MontBlanc` (`accounts/385138003`) → ресурс `Erythro.ai` (`properties/543568002`) |
| `google-search-console` | ✅ Подключён | Сайт `https://erythro.ai/` (`siteFullUser`) |
| `figma_figma` | ✅ Подключён | `Вадим Коваленко` (`webmechanik@gmail.com`), Pro plan (`admin`, `Full` seat) |
| `knowledge-base` | ✅ Подключён | Разрешённый каталог: `D:\Obsidian\Knowledge-Base` |
| `vercel-plugin_vercel` | ✅ Подключён | `erythroai-droid` (`erythro.ai@gmail.com`), команда `Erythro-ai` (`team_8taIBHqbOz05VOVeIAT5HP1g`), план `hobby`, MFA включена |
| `mobbin_mobbin` | ❌ Ограничен тарифом | `Mobbin MCP requires a paid plan` |

### Публичные HTTPS-эндпоинты и SSL-сертификаты

| Эндпоинт | HTTP | Latency | SSL действителен до | Осталось дней |
|---|---:|---:|---|---:|
| `https://erythro.ai` | `200` | 520 ms | `2027-01-12` | 41 |
| `https://n8n.erythro.ai/healthz` | `200` | 405 ms | `2027-01-28` | 57 |
| `https://wa.erythro.ai/health` | `200` | 419 ms | `2027-02-26` | 86 |
| `https://demo.targo.erythro.ai` | `200` | 738 ms | `2027-01-11` | 40 |
| `https://agent-api.erythro.ai/health` | `200` | 488 ms | `2027-01-28` | 57 |
| `https://tech.erythro.ai/login` | `200` | 436 ms | `2027-01-18` | 47 |

---

## 2. Найденные ошибки в логах

### 🔴 КРИТИЧНО: Supabase `postgres_logs` — 442 × `FATAL: sorry, too many clients already` (SQLSTATE `53300`)

За последние 24 часа зафиксированы **2 коротких всплеска исчерпания пула прямых подключений к Postgres** (`max_connections = 60`, пользователь `postgres`, прямое подключение, в обход Supavisor pooler):

1. `2026-12-01 00:43–00:44 UTC` — **177 FATAL-ошибок** (`94` в 00:43 + `83` в 00:44) с IPv6 `2a00:a041:e646:fb00:f1c1:22b8:885f:1639` (совпадает с окном перед продакшн-деплоем `00:52:20 UTC`).
2. `2026-12-01 23:20–23:21 UTC` — **265 FATAL-ошибок** (`160` в 23:20 + `105` в 23:21) с IPv6 `2a00:a041:e646:fb00:6dc8:299d:b893:7ac1` (та же подсеть `/56`, локальная сеть разработчика).

- В момент замера `pg_stat_activity` вернулся в норму (**17 / 60** соединений).
- **Причина:** локальная сборка / скрипт / Payload CMS открывает >60 прямых соединений на порт `5432` вместо Transaction Pooler (`6543`) или без ограничения `max` в драйвере БД.
- Также в `postgres_logs`: **260** записей `LOG: could not receive data from client: Connection reset by peer`.

### 🟠 ВЫСОКИЙ ПРИОРИТЕТ: WhatsApp Translator (`wa.erythro.ai`) и `TARGO` Watchdog

- Сервис `https://wa.erythro.ai/health` отвечает `200 OK` (`installation_id: erythro-demo`), но поле `last_webhook_at` застряло на **`2026-11-22T17:32:52+00:00`** (вебхуков от Meta WhatsApp Cloud API нет **9 дней**).
- Из-за этого GitHub Actions workflow `Watchdog` в `erythroai-droid/TARGO` падал `2026-11-30 15:58 UTC` (`ПРОБЛЕМА: Вебхуков нет уже 8 ч 58 мин (порог 4 ч 0 мин)`), а также `2026-11-25` и `2026-11-24`.

### 🟡 СРЕДНИЙ ПРИОРИТЕТ: Vercel Runtime Errors (`erythro-ai`, через `vercel-plugin_vercel` MCP)

- **Последние 55 мин (`22:33–23:28 UTC`):** **0** runtime-ошибок/предупреждений в продакшне (`erythro-ai`), **0** открытых уязвимостей Security Review.
- **За последние 24 ч (4 группы ошибок на `/lp/audit/leak/[locale]`, `2026-12-01 00:08:01 UTC`, деплой `dpl_7PUbzNu1ZZ4S8W1rowrJuKpy4hoH`):**
  - `FATAL 08006: (EAUTHTIMEOUT) timeout while waiting for message` в запросах Payload CMS к `site_settings` и `footer` (`getShellSiteContent` / `getCachedShellSiteContent` перешли на fallback-контент).
  - **Кросс-корреляция:** по времени совпадает с 12 ошибками `ClientHandler: Timeout while waiting for message in state SCRAM first` в Supabase `supavisor_logs` (`2026-12-01 00:07:10 UTC`).
- **За последние 7 дней (10 групп на `erythro-ai`; на `consulting` — 0):**
  - `EAUTHTIMEOUT` на `/lp/audit/[locale]` (`3×`, последний раз `2026-11-30 10:31 UTC`) + `unhandledRejection: undefined` (`1×`).
  - `/api/audit/reconcile`: `Vercel Runtime Timeout Error: Task timed out after 60 seconds` (последний раз `2026-11-26 02:48 UTC`).
  - `/admin/[[...segments]].rsc`: `column portfolio_projects.related_audit_href does not exist` (`42703`, `2026-11-27 09:37 UTC`, однократно, вероятно в момент наката миграции).
  - `/api/[...slug]`: `pg` `DeprecationWarning: Calling client.query() when the client is already executing a query is deprecated` (последний раз `2026-11-29 23:33 UTC`).

### 🟡 СРЕДНИЙ ПРИОРИТЕТ: Supabase `postgrest_logs`, `edge_logs`, `supavisor_logs` и Security Advisor

- **`postgrest_logs` — 507 ошибок за 24 ч:** `Warp server error: Thread killed by timeout manager` с периодичностью каждые ~5 мин (и ~1 мин). Источник — работающий экземпляр `Cloud-Sentinel-Monitor`, опрашивающий `GET /rest/v1/` (HTTP ответ при этом `200 OK`, но PostgREST Warp закрывает зависший keep-alive тред по таймауту).
- **`edge_logs` — 1 ошибка за 24 ч:** `GET | 401 | /auth/v1/health` в `2026-12-01T22:55:48Z` (пустой User-Agent, совпадает по времени с GitHub Actions `Supabase DB Keepalive` в `22:55:10Z` — вероятно, запрос без заголовка `apikey`).
- **`supavisor_logs` — 12 ошибок за 24 ч:** `ClientHandler: Timeout while waiting for message in state SCRAM first` (`2026-12-01 00:07:10Z` и `00:30:27Z`); после 00:30 ошибок нет.
- **Supabase Security Advisor (1 warning):** `function_search_path_mutable` на функции `public.faq_lexical_from_text` ([документация линтера](https://supabase.com/docs/guides/database/database-linter?lint=0011_function_search_path_mutable)).
- **Supabase Performance Advisor (info):** 51 неиндексированный внешний ключ и 93 неиспользуемых индекса (в основном служебные таблицы Payload CMS `*_locales`).

### 🟢 Чистые сервисы (без свежих ошибок)

- **Vercel Deployments:** последние 15 продакшн-деплоев `erythro-ai` (включая `2026-12-01T11:53:42Z`, `dpl_8isC9unJxQFL5YpWbfDXHpPihNwL`) в статусе `READY`. Последние ошибки деплоев исторические (`2026-11-24`, `2026-11-22`, `2026-11-03`).
- **GitHub Actions (`erythro-ai`):** последние 5 запусков (`Supabase DB Keepalive`, `Database Backup`, `Tests`) — `success`. Последний фейл в `erythro-ai` был `2026-11-29` на feature-ветке `feat/leak-lp-waiting-green`.
- **Make.com:** оба сценария (`Integration Grow`, `Integration Webhooks, Grow`) активны, `isinvalid=false`, `dlqCount=0`, ошибок в логах нет.
- **Supabase `pgbouncer_logs`, `realtime_logs`, `storage_logs`:** ошибок нет.

---

## 3. Рекомендуемые действия

1. **Проверить локальный клиент/сборку, бьющую в Supabase напрямую (`53300 too many clients already`):** перевести `DATABASE_URI` / скрипты на Supavisor pooler (`6543`) или ограничить размер пула `max` (например, `max: 5`–`10` для локальных сборок/скриптов).
2. **Проверить Meta Webhook для `wa.erythro.ai`:** убедиться, что это ожидаемое отсутствие трафика на `erythro-demo` или восстановить подписку вебхука, если входящие сообщения должны поступать.
3. **Зафиксировать `search_path` для `public.faq_lexical_from_text`:** `ALTER FUNCTION public.faq_lexical_from_text(...) SET search_path = public, pg_temp;`.
4. **Дополнить мониторинг в `Ai Monitoring/.env`:**
   - Добавить `erythroai-droid/erythro-ai,erythroai-droid/TARGO,erythroai-droid/RAG` в `GITHUB_REPOSITORIES`.
   - Заполнить `N8N_API_KEY` (для логов упавших воркфлоу n8n) и `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ZONE_ID`.
   - В `SupabaseAgent` проверять PostgREST через `HEAD /rest/v1/` с коротким таймаутом или через `/auth/v1/health` вместо `GET /rest/v1/`, чтобы не генерировать 500+ Warp timeout записей в сутки.
5. **Настроить SSH-ключ для `root@46.202.155.56`** (если нужен аудит Docker-логов VPS с этой машины). `vercel-plugin_vercel` MCP успешно подключён (`team_8taIBHqbOz05VOVeIAT5HP1g`).

---

## 4. Выполненные исправления (`2026-12-02 01:34 UTC+2`)

1. **Supabase Security Advisor (`txyykmjocvbaqgkxlotu`):**
   - Выполнено `ALTER FUNCTION public.faq_lexical_from_text(text) SET search_path = '';`.
   - Проверка `public.faq_lexical_from_text('ok')` — работает (`true`), `proconfig = ["search_path=\"\""]`.
   - Повторный запуск `get_issues(type="security")` подтвердил **0 security issues**.
2. **Cloud Sentinel (`Ai Monitoring`) — выкачен на VPS (`/opt/ai-monitoring`):**
   - Подключён существующий SSH-ключ `~/.ssh/id_hostinger` через `C:\Users\Вадим\.ssh\config` (`Host vps-erythro 46.202.155.56`).
   - Проверены 24-часовые логи всех контейнеров на VPS (`cloud_sentinel`, `n8n`, `caddy_proxy`, `audit_agent_worker`, `whatsapp_translator`, `targo_tech`, `security-scanner` — **0 ошибок**; в `montblanc_api` — только шум от сканеров с невалидными HTTP-запросами `IllegalArgumentException: null`).
   - `config/settings.py`: добавлен флаг `SUPABASE_CHECK_REST_API: bool = False`.
   - `agents/supabase_agent.py`: по умолчанию проверяется `/auth/v1/health` (GoTrue, без шума `Warp server error` в `postgrest_logs`), опциональная проверка PostgREST переведена на `HEAD /rest/v1/`, кэш `poll_events` увеличен с `180s` до `360s`.
   - `agents/google_ai_agent.py`: `GEMINI_API_KEY` перенесён из URL query (`?key=...`) в заголовок `x-goog-api-key`, чтобы ключ больше не попадал в plain-text Docker-логи `httpx`.
   - `.env`: выставлен `VERCEL_TEAM_ID=team_8taIBHqbOz05VOVeIAT5HP1g`, расширен `GITHUB_REPOSITORIES=erythroai-droid/erythro-ai,erythroai-droid/TARGO,erythroai-droid/RAG,erythroai-droid/SEO-analytics`, права на VPS ужесточены до `chmod 600 /opt/ai-monitoring/.env` (бэкап старых файлов в `/opt/ai-monitoring-backup-20261202/`).
   - Контейнер `cloud_sentinel` пересоздан (`docker compose up -d --force-recreate sentinel`), статус `healthy`, все **8/8** агентов `HEALTHY`.
