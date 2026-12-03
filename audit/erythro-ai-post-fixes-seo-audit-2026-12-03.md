---
title: "Пост-релизный SEO-аудит Erythro.ai после внедрения /he/, /ru/, hreflang и SEO-блогов"
date: 2026-12-03
status: completed
domain: "erythro.ai"
geo: "Israel (IL / gl=il)"
tags:
  - seo-audit
  - post-deploy-qa
  - erythro-ai
  - i18n-seo
  - hreflang
  - gsc
related:
  - "[[erythro-ai-israel-keywords-ru-en-he-2026-11-29]]"
  - "[[erythro-ai-seo-audit-israel-2026-11-19]]"
  - "[[erythro-ai-seo-action-plan-agents-2026-11-19]]"
---

# Пост-релизный SEO-аудит `https://erythro.ai/` (2026-12-03)

**Проверено:** 35 живых URL (`EN` / `HE` / `RU` + редиректы `/en/*` + поддомены `leak-*` / `audit-*` / `ai-audit-*`) от имени `Googlebot`, `sitemap.xml`, `robots.txt`, `llms.txt`, заголовки кэширования Vercel, а также **27 URL через Google Search Console URL Inspection API** и актуальные метрики GSC.

---

## 1. Главный вердикт: Огромный прорыв ✅

Главный системный блокер, из-за которого сайт был невидим для ивритского и русского поиска в Израиле, **полностью устранён**, и Google **уже проиндексировал новые локали**:

| Метрика / Проверка | Было (2026-11-29) | Стало (2026-12-03) | Статус |
| :--- | :--- | :--- | :---: |
| **URL-локализация `/he/*`, `/ru/*`** | 404 / закрытие соединения | **HTTP 200 SSR** на всех маршрутах (`lang="he" dir="rtl"`, `lang="ru" dir="ltr"`) | ✅ **FIXED** |
| **Редирект `/en` → `/` и `/en/*` → `/*`** | 404 | **HTTP 308 Permanent Redirect** (`/en` → `/`, `/en/audit` → `/audit`) | ✅ **FIXED** |
| **Двусторонний `hreflang` в HTML** | 0 тегов | **4 тега на каждой странице** (`en`, `ru`, `he`, `x-default`), самоссылающиеся `canonical` | ✅ **FIXED** |
| **`sitemap.xml`** | 56 URL (только EN), 0 `hreflang` | **183 URL** (`61 EN + 61 HE + 61 RU`) + **732 `<xhtml:link rel="alternate" hreflang>`**, загружен в GSC `2026-12-02` с 0 ошибок | ✅ **FIXED** |
| **Индексация новых локалей в GSC** | 0 HE / 0 RU | **15 из 15** проверенных ключевых `EN/HE/RU` страниц (`/`, `/he`, `/ru`, `/audit`, `/he/audit`, `/ru/audit`, `/services/*`, `/blog` во всех 3 локалях) — **`Submitted and indexed`** (`googleCanonical == userCanonical`) | ✅ **FIXED** |
| **Кэширование Vercel на `/audit` и локалях** | `/audit`: `private, no-cache, no-store` (`MISS`) | **`public, max-age=0, must-revalidate` + `x-vercel-cache: HIT`** на `/`, `/he`, `/audit`, `/he/services/development`, без `Set-Cookie` | ✅ **FIXED** |
| **Внутренняя перелинковка по локалям** | Смешанная / только EN | На `/he/*` внутренние ссылки ведут на `/he/*`, на `/ru/*` — на `/ru/*`, на `/` — на EN | ✅ **FIXED** |
| **Локализация `FAQPage` JSON-LD** | Только EN для Googlebot | На `/he/*` — ивритский `FAQPage`, на `/ru/*` — русский, на EN — английский | ✅ **FIXED** |
| **Внедрение израильской семантики в блог** | Общие заголовки | Новые статьи прямо заточены под израильские ВЧ/СЧ/НЧ ключи (`קידום אתרים במנועי AI`, `סטודיו לעיצוב אתרים`, `עיצוב אתרים UI UX`, `GEO optimization agency Israel`, `Next.js development agency Israel`, `Создание сайтов в Израиле`) | ✅ **DONE** |
| **Атрибуты на рекламном лендинге `HE`** | `leak-he`: `lang="en" dir="ltr"` | `leak-he` / `audit-he` → **301** на `ai-audit-he.erythro.ai` с правильным **`lang="he" dir="rtl"`** | ✅ **FIXED** *(см. баг #1 ниже!)* |
| **Удалённый маршрут `/services/management`** | Не в индексе | Чисто редиректит на `/services/enterprise-engineering` (подтверждено в GSC) | ✅ **FIXED** |

> *Примечание по GSC Search Analytics:* свежие данные в отчёте запросов GSC (`dataThrough: 2026-12-01`) ещё не отражают эффект правок от `2026-12-01..02` из-за стандартной задержки 2–4 дня и времени на ранжирование. Первые органические показы по `/he/*` и `/ru/*` ожидаются в окне **7–14 дней** (середина декабря 2026).

---

## 2. Что осталось доработать (найдено при живом аудите 2026-12-03)

### 🔴 P0 — Критические / Важные дефекты (поправить в первую очередь)

#### 1. Поддомены `ai-audit-he / ai-audit-en / ai-audit-ru.erythro.ai` открыты для индексации! (Риск каннибализации `/audit`)
Старые `leak-he`, `leak-en`, `audit-he` отдают `301` + `X-Robots-Tag: noindex, nofollow` на новые `ai-audit-*.erythro.ai`, но на самих целевых поддоменах защита **`noindex` потерялась**:
- `https://ai-audit-he.erythro.ai/` → `HTTP 200`, `X-Robots-Tag: None`, `<meta name="robots" content="index, follow"/>`, `canonical: https://ai-audit-he.erythro.ai`
- `https://ai-audit-en.erythro.ai/` → `HTTP 200`, `X-Robots-Tag: None`, `<meta name="robots" content="index, follow"/>`, `canonical: https://ai-audit-en.erythro.ai`
- `https://ai-audit-ru.erythro.ai/` → `HTTP 200`, `X-Robots-Tag: None`, `<meta name="robots" content="index, follow"/>`, `canonical: https://ai-audit-ru.erythro.ai`

**Риск:** Если эти поддомены используются под PPC-трафик (Google Ads / Meta Ads), их попадание в индекс создаст дубли и **каннибализацию** основных органических страниц `erythro.ai/audit`, `/he/audit`, `/ru/audit`.  
**Фикс:** Вернуть `X-Robots-Tag: noindex, nofollow` и `<meta name="robots" content="noindex, nofollow">` для хостов `ai-audit-*.erythro.ai` (если они предназначены только для рекламы).

#### 2. В `<h1>` главной страницы (`/`, `/he`, `/ru`) остался скрытый русский spacer + абстрактный слоган
При парсинге DOM главной страницы Googlebot по-прежнему видит:
- `/` (`lang="en"`): `<h1>МАСШТАБИРУЕМЫЕ СИСТЕМЫ ENGINEERING FUTURE</h1>` *(утечка 21 символа кириллицы в EN HTML!)*
- `/he` (`lang="he"`): `<h1>МАСШТАБИРУЕМЫЕ СИСТЕМЫ הנדסת העתיד</h1>` *(утечка кириллицы в HE HTML!)*
- `/ru` (`lang="ru"`): `<h1>МАСШТАБИРУЕМЫЕ СИСТЕМЫ Проектируем будущее</h1>`

**Фикс:** Убрать невидимый spacer `МАСШТАБИРУЕМЫЕ СИСТЕМЫ` из тега `<h1>` (заменить на CSS `min-h` или отдельный не-текстовый контейнер вне `<h1>`) и добавить в `<h1>` или видимый подзаголовок ключевую специализацию (Web Development / AI Automation / AI Website Audit in Israel).

#### 3. Перегруженные и «машинные» Title / Meta Description на страницах услуг (обрезаются в SERP!)
На страницах `/services/*` мета-теги не были обновлены под длину SERP (оптимум: Title **50–60 симв.**, Description **140–155 симв.**) и израильскую коммерческую семантику:

| URL | Текущий Title (длина) | Проблема | Рекомендуемый Title (≤ 60 симв.) |
| :--- | :--- | :--- | :--- |
| `/ru/services/ai-automation` | `Услуги искусственного интеллекта и автоматизации: специальные агенты искусственного интеллекта, чат-боты и голосовой искусственный интеллект \| Erythro.ai` (**153 симв.!!**) | Обрежется на 35%, машинный перевод (*«специальные агенты...»*), Description **248 симв.** | `AI-автоматизация бизнеса и ИИ-агенты в Израиле \| Erythro.ai` (59) |
| `/he/services/ai-automation` | `שירותי בינה מלאכותית ואוטומציה: סוכני בינה מלאכותית ייעודיים, צ'אטבוטים ובינה מלאכותית קולית \| Erythro.ai` (**105 симв.!**) | Сильная обрезка, нет растущего ключа `סוכנות אוטומציה עסקית` / `סוכני AI לעסקים`, Desc **191 симв.** | `סוכנות אוטומציה עסקית וסוכני AI לעסקים \| Erythro.ai` (53) |
| `/services/ai-automation` | `AI & Automation Services: Custom AI Agents, Chatbots & Voice AI \| Erythro.ai` (**76 симв.**) | Обрезка, нет гео `Israel`, Desc **184 симв.** | `AI Automation Agency & Custom AI Agents Israel \| Erythro.ai` (59) |
| `/he/services/development` | `פיתוח פתרונות אינטרנט B2B, Java Spring Boot ו-Next.js \| Erythro.ai` (**66 симв.**) | Обрезка, **нет главного ВЧ Израиля `בניית אתרים לעסקים`**! | `בניית אתרים לעסקים ופיתוח Next.js בישראל \| Erythro.ai` (54) |
| `/ru/services/development` | `Разработка B2B Веб-Решений, Java Spring Boot и Next.js \| Erythro.ai` (**67 симв.**) | Нет главного ВЧ `Создание сайтов в Израиле`, Desc **192 симв.** | `Создание сайтов в Израиле и разработка Next.js \| Erythro.ai` (59) |
| `/services/development` | `Enterprise Web Development, Java Spring Boot & Next.js Services \| Erythro.ai` (**76 симв.**) | Обрезка, нет `Israel`, Desc **190 симв.** | `Next.js & Custom Web Development Company Israel \| Erythro.ai` (60) |
| `/he/audit` | `ביקורת אתר AI וכלי נראות AI \| Erythro.ai` (**40 симв.**) | Нет ВЧ/СЧ ключей `בדיקת אתר`, `SEO`, `GEO`, `חינם` | `בדיקת אתר AI חינם: SEO, מהירות ונראות GEO \| Erythro.ai` (55) |
| `/ru/audit` | `AI-аудит сайта и AI Visibility \| Erythro.ai` (**43 симв.**) | Нет `бесплатно`, `SEO`, `GEO`, `Израиль` | `Бесплатный AI-аудит сайта: SEO, скорость и GEO \| Erythro.ai` (59) |
| `/ru/services/enterprise-engineering` | `Разработка корпоративных веб-приложений и высоконагруженных бэкэнд-сервисов \| Erythro.ai` (**88 симв.**) | Сильная обрезка, Desc **215 симв.** | `Enterprise веб-разработка и Backend в Израиле \| Erythro.ai` (58) |
| `/services/design-branding` (EN/HE/RU) | 65 / 61 / 68 симв. | Description **251 / 216 / 243 симв.** — режется почти вдвое! | Сократить Description до 145–155 симв., в HE включить `עיצוב אתרים ומיתוג לעסקים` |

---

### 🟡 P1 — Средний приоритет (закрыть в ближайшие 1–2 недели)

4. **Слишком короткие Title и дубль бренда на хаб-страницах:**
   - `/about`, `/he/about`, `/ru/about`: двойное название бренда — `About Erythro.ai | Erythro.ai`, `אודות Erythro.ai | Erythro.ai`, `О компании Erythro.ai | Erythro.ai`! Лучше: `About Us — Digital & AI Agency in Israel | Erythro.ai`.
   - `/blog`, `/he/blog`, `/ru/blog`: Title всего **17 симв.** (`Blog | Erythro.ai`, `בלוג | Erythro.ai`, `Блог | Erythro.ai`) — упущен потенциал по ключам `GEO`, `AI Visibility`, `Web Dev`.
   - `/portfolio` (22–23 симв.) и `/contacts` (21–22 симв.) — добавить контекст услуг и гео (Израиль).
5. **Однословные `<h1>` на страницах услуг:**
   - Сейчас: `Development` / `פיתוח` / `Разработка`, `Инжиниринг`, `Дизайн и брендинг`.
   - Рекомендация: сделать `<h1>` чуть более описательными под СЧ-запросы (например, `פיתוח ובניית אתרים מתקדמים לעסקים` / `Custom Web Development & Next.js` / `Разработка сайтов и веб-приложений`).
6. **Отсутствует `FAQPage` JSON-LD на статьях блога:**
   - В статьях блога уже есть отличный раздел `<h2>FAQ</h2>` / `<h2>שאלות נפוצות</h2>`, но в JSON-LD отдаются только `Organization`, `WebSite`, `BlogPosting`, `BreadcrumbList`. Добавление `FAQPage` разметки на статьи блога ускорит попадание в **Google AI Overview** (напомним: AIO есть на 100% проверенных запросов Израиля!).
   - Также стоит укоротить `meta description` новых статей блога до ≤ 155–160 симв. (сейчас на проверенной статье: EN 211, RU 185, HE 174 симв.) и Title EN/RU до ≤ 60 симв. (сейчас 72 и 68 симв.).
7. **4 кейса портфолио ещё не в индексе Google (`URL is unknown to Google`):**
   - `https://erythro.ai/portfolio/ai-consultant`
   - `https://erythro.ai/portfolio/ai-audit-agent`
   - `https://erythro.ai/portfolio/ember`
   - `https://erythro.ai/portfolio/rosso-garage`
   - *(При этом `/portfolio/ora-60a` уже проиндексирован 2026-12-03, а все 11 ссылок корректно присутствуют в SSR HTML `/portfolio`.)* Нужно отправить эти 4 URL (и их `/he/` + `/ru/` версии) на индексацию через GSC URL Inspection.
8. **Добавить Domain Property `sc-domain:erythro.ai` в GSC:**
   - В GSC по-прежнему подключён только URL-prefix `https://erythro.ai/`. Domain Property позволит видеть поддомены (`ai-audit-*`, демо-сайты) и полную картину по домену.

---

## 3. Чек-лист следующих шагов (по приоритету)

1. `[P0]` Закрыть `ai-audit-{he,en,ru}.erythro.ai` от индексации (`X-Robots-Tag: noindex, nofollow` + `<meta name="robots" content="noindex, nofollow">`), если это PPC-лендинги.
2. `[P0]` Убрать скрытый русский spacer `МАСШТАБИРУЕМЫЕ СИСТЕМЫ` из `<h1>` главной (`/`, `/he`, `/ru`).
3. `[P0]` Переписать Title (50–60 симв.) и Description (140–155 симв.) для `/services/*` и `/audit` во всех 3 локалях (особенно RU `ai-automation` 153 симв. и HE `ai-automation` 105 симв.) + убрать дубль `Erythro.ai | Erythro.ai` на `/about`.
4. `[P1]` Добавить `FAQPage` JSON-LD в шаблон статей `/blog/[slug]` и сократить длину `meta description` статей до ≤ 155 симв.
5. `[P1]` Запросить ручную индексацию 4 оставшихся кейсов портфолио в GSC и подключить `sc-domain:erythro.ai`.
6. `[Off-Page — напоминание]` Завести **Google Business Profile** (Израиль, HE/EN/RU) и разместить профили в **TechBehemoths, Clutch, The Manifest, AIAUTOMATIONDB, CofounderBase**.
