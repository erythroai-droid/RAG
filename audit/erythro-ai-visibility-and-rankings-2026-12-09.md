---
title: "Аудит видимости Erythro.ai: поисковые системы, ИИ (GEO/Agentic) и позиции по запросам"
date: 2026-12-09
status: completed
domain: "erythro.ai"
geo: "Israel (IL) + Global (EN/RU/HE)"
tags:
  - seo-audit
  - ai-visibility
  - geo
  - search-engines
  - rankings
  - gsc
  - ga4
  - erythro-ai
related:
  - "[[erythro-ai-post-fixes-seo-audit-2026-12-03]]"
  - "[[AI_VISIBILITY]]"
  - "[[agency-directory-profiles]]"
  - "[[erythro-ai-israel-keywords-ru-en-he-2026-11-29]]"
---

# Комплексный аудит видимости `https://erythro.ai/` (2026-12-09)

**Источники данных (проверено 2026-12-09):**
- **Google Search Console API** (`https://erythro.ai/`, данные до `2026-12-06`, периоды 28 / 90 / 480 дней + URL Inspection).
- **Google Analytics 4** (`properties/543568002`, последние 90 дней).
- **Живые проверки выдачи (SerpApi):** Google (`gl=il`, `gl=us`), Bing, Yandex, DuckDuckGo, Yahoo, Baidu + Google AI Overviews.
- **Технический AI-аудит:** [`is-agentic.com/scan/erythro.ai`](https://is-agentic.com/scan/erythro.ai) (скан от `2026-12-08T22:37Z`) + живая проверка `/robots.txt`, `/llms.txt`, `/sitemap.xml`, `/.well-known/mcp`, `/api/mcp`, `/.well-known/api-catalog`, `/.well-known/acp.json`, `/openapi.json`, `Accept: text/markdown`, JSON-LD и HTML.

---

## 1. Главный вывод (Executive Summary)

1. **Google — стремительный рост индексации и показов после релиза `/he` и `/ru`:** в индексе Google ~**172 страницы** (из 198 в `sitemap.xml`, 26 страниц блога). За последние 28 дней показы в GSC выросли на **+342%** (с 43 до 190, пик **35 показов/день** 6 декабря). Сайт начал ранжироваться в Израиле по ивритским и русским коммерческим GEO/AI-запросам (пока на страницах 3–10, позиции 24–98).
2. **Bing и Яндекс — критические слепые зоны:**
   - В **Bing** (на котором работают **ChatGPT Search** и **Microsoft Copilot**) по запросу `"erythro.ai"` сайта **нет в ТОП-10** — Bing отбрасывает `.ai` и выдаёт химико-медицинское значение корня `erythro-`. Индекс Bing знает только главную, `/about`, `/audit` и рекламные поддомены (`ai-audit-*`, `audit-*`, `leak-*`), но **не знает блог и локали `/he`, `/ru`**.
   - В **Яндексе** у `erythro.ai` **0 страниц в индексе** (`site:erythro.ai` пуст), по бренду на #1 выходит GitHub.
3. **Видимость для ИИ (GEO / Agentic):**
   - **Техническая готовность — высокая (`84/100` по Is Agentic).** Работают `llms.txt`, MCP, ACP, API Catalog, OpenAPI, Markdown negotiation, JSON-LD, `Content-Signal`. В GA4 уже зафиксированы первые **3 сессии из ChatGPT** (`chatgpt.com / ai-assistant`, включая переход на `/portfolio/ember?utm_source=chatgpt.com`).
   - **Небрендовая рекомендательная видимость в ИИ — пока 0%.** На всех 8 проверенных коммерческих запросах Google показывает **AI Overview (100%)**, но `erythro.ai` не цитируется ни в одном. Причина — **крайне слабый внешний Entity Footprint** (почти нет упоминаний и ссылок вне собственных соцсетей; Clutch на проверке, DesignRush/GoodFirms/GBP не опубликованы) + **неиндексированность в Bing**.

---

## 2. Видимость во всех поисковых системах

| Поисковик | Индекс (`site:erythro.ai`) | Позиция по бренду `erythro.ai` | Органика в GA4 (90 дней) | Комментарий и статус |
| :--- | :--- | :--- | :---: | :--- |
| **Google** | **~172 стр.** (блог: 26 стр.; GSC: 63 стр. с показами; sitemap: 198 URL) | **#1** (`"erythro.ai"`, `erythro.ai agency` — 7 из 8 в ТОП-8). По `erythro` — ср. поз. 50.3 | **40 сессий** (3 польз., 91 просм.) | 🟢 Индексация EN/HE/RU работает, показы растут (+342% за 28д). Нет Knowledge Panel. |
| **DuckDuckGo** | **11 стр.** (`/`, `/about`, `/audit`, `ember` + 7 рекламных поддоменов) | **#1** (`erythro.ai/`), **#2** (`/about`), **#3** (`audit-en`), **#4** GitHub, **#6** LinkedIn | 0 | 🟡 Видит главную и поддомены (из индекса Bing), но 7 из 11 URL — рекламные поддомены. |
| **Yahoo** | **7 стр.** (`/`, `/about` + 5 поддоменов) | Присутствует через индекс Bing | 0 | 🟡 Аналогично DuckDuckGo — доминируют поддомены `audit-*` / `ai-audit-*`. |
| **Bing** | Частично (виден через DDG/Yahoo; прямой `site:` нестабилен) | **Нет в ТОП-10** (выдаёт химию/медицину `erythro-`) | 0 | 🔴 **Критично для ChatGPT Search и Copilot!** Нет блога и `/ru`, `/he`, не настроен Bing Webmaster Tools + IndexNow. |
| **Яндекс** | **0 стр.** (`site:erythro.ai` пуст) | **Нет в ТОП-10** (#1 — `github.com/erythroai-droid/erythro-ai`) | 0 | 🔴 Сайт полностью отсутствует в индексе Яндекса. |
| **Baidu** | **0 стр.** | Отсутствует | 0 | ⚪ Нецелевой регион. |

### Динамика Google Search Console (рост после релиза `/he` и `/ru` от 2026-12-02)

| Период | Клики | Показы | CTR | Ср. позиция |
| :--- | :---: | :---: | :---: | :---: |
| Предыдущие 28 дней (`2026-10-12` — `2026-11-08`) | 2 | 43 | 4.65% | 5.0 |
| Текущие 28 дней (`2026-11-09` — `2026-12-06`) | 1 | **190 (+342%)** | 0.53% | 31.9 |
| Последние дни (`2026-12-03` → `2026-12-07`) | 2 | 20 → 22 → 25 → **35** → **33** / день | — | 40–67 *(заход по новым НЧ/СЧ запросам)* |

*Падение средней позиции с 5.0 до 31.9 — нормальный и позитивный сигнал: ранее сайт показывался только по редким точным совпадениям, а теперь новые `/he/*` и `/ru/*` страницы вошли в индекс и начали получать массовые показы по конкурентным запросам на позициях 40–98.*

**География показов (GSC, весь период):**
- 🇮🇱 **Израиль (`isr`):** 16 кликов, 167 показов, CTR 9.58%, ср. поз. 36.5
- 🇺🇸 **США (`usa`):** 2 клика, 87 показов, CTR 2.30%, ср. поз. 6.9
- 🇷🇺 **Россия (`rus`):** 0 кликов, 18 показов, ср. поз. 28.4
- 🇧🇷 Бразилия (15), 🇮🇳 Индия (13), 🇬🇧 Великобритания (12), 🇩🇪 Германия (1 клик / 6), 🇫🇷 Франция (1 клик / 5)

**Устройства (GSC, 90 дней):**
- **Mobile:** 11 кликов, 121 показ, CTR 9.09%, ср. поз. **13.5**
- **Desktop:** 4 клика, 220 показов, CTR 1.82%, ср. поз. **33.0**

---

## 3. Видимость для ИИ (AI Visibility / GEO / Agent Readiness)

### 3.1. Техническая готовность — `84 / 100` (Is Agentic)

По итогам живого сканирования [`https://is-agentic.com/scan/erythro.ai`](https://is-agentic.com/scan/erythro.ai) (`2026-12-08T22:37Z`):
- **Итоговый балл:** **84 / 100** (*«Ready with a few material gaps»*)
- **Essential:** `66.7 / 80` (6 из 8 пройдено)
- **Recommended:** `13.2 / 20` (12 из 19 пройдено)
- **Bonus:** `+3.8` (15 позитивных сигналов)

**Что работает отлично (`HTTP 200`, проверено на проде):**
- `https://erythro.ai/llms.txt` — валидный Markdown с каноническими URL и языковыми версиями (`EN / RU / HE`).
- `https://erythro.ai/.well-known/mcp` + `https://erythro.ai/api/mcp` — MCP discovery и read-only JSON профиля бренда.
- `https://erythro.ai/.well-known/api-catalog` (`application/linkset+json`, RFC 9727) + `/openapi.json` (OpenAPI 3.1.0).
- `https://erythro.ai/.well-known/acp.json` — Agentic Commerce Protocol discovery.
- `Accept: text/markdown` на `/` — отдаёт `text/markdown` (5 537 байт чистого структурированного текста).
- HTTP-заголовки: `Link` (`api-catalog`, `service-desc`, `service-doc`, `describedby`), CSP, HSTS, Cloudflare.
- `robots.txt`: `Allow: /` + `Content-Signal: ai-train=no, search=yes, ai-input=yes` для `GPTBot`, `ChatGPT-User`, `ClaudeBot`, `anthropic-ai`, `PerplexityBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`.
- JSON-LD на всех локалях: `Organization` (с `sameAs`, `founder`, `OfferCatalog`), `WebSite`, `WebPage`, локализованный `FAQPage`, `WebApplication` на `/audit`.

### 3.2. Фактическая видимость в ответах ИИ и трафик из LLM

| Канал / Проверка | Статус | Факты |
| :--- | :---: | :--- |
| **ChatGPT (GA4 рефералы, 90 дн.)** | 🟢 Первые переходы | **`chatgpt.com / ai-assistant`**: **3 сессии, 3 пользователя, 6 просмотров, 2 engaged**. Зафиксирован переход на `/portfolio/ember?utm_source=chatgpt.com`. |
| **Perplexity / Claude / Gemini / Copilot (GA4)** | 🔴 0 переходов | За 90 дней переходов не зафиксировано. |
| **Брендовый запрос `Erythro.ai` в Google AI** | 🟢 Распознаётся | Google AI / Gemini корректно описывает бренд (веб-разработка, AI-автоматизация, AI-аудиты), ссылаясь на `erythro.ai` и YouTube `@ErythroAi`. |
| **Google AI Overviews по 8 коммерческим ключам** | 🔴 **0 из 8** | AIO появляется на **100% (8/8)** проверенных запросов (`קידום אתרים geo`, `קידום במנועי ai`, `אוטומציה רובוטית`, `проверка сайта для нейросетей`, `website audit ai`, `web development agency eilat`, `digital agency eilat`, `ai automation agency israel`), но `erythro.ai` **не цитируется ни в одном**. |
| **Рекомендации ИИ по нишевым запросам (без бренда)** | 🔴 Не рекомендует | По `digital agency Eilat Israel...` ИИ рекомендует `Keshet Studio`, `Simple Web`, `SGO`, `Dooble`. По `GEO optimization agency Israel...` — `Fialkov Digital`, `BlueWhite Digital`, `DigiAssets`, `Yossi Levi Digital`. По `free AI website audit...` — `Geoptie`, `Axpecto`, `SEOptimer`. |

### 3.3. Найденные дефекты, снижающие AI-видимость и GEO

1. **`robots.txt` блокирует `/api/mcp` и `/api/acp`!**
   В `robots.txt` для всех AI-ботов прописано `Disallow: /api/`, но без исключений `Allow: /api/mcp` и `Allow: /api/acp`, хотя `/.well-known/mcp` и `/openapi.json` направляют агентов именно на `/api/mcp`. Также желательно явно добавить `OAI-SearchBot` (краулер ChatGPT Search) и `Perplexity-User`.
2. **Конфликт канонических контактов и LinkedIn между AI-файлами (источник галлюцинаций LLM!):**
   - `/llms.txt`, `/.well-known/acp.json`, `/openapi.json`, `/.well-known/security.txt`: **`order@erythro.ai`**, телефон `+972 50 530 83 05`.
   - `/api/mcp` и `Accept: text/markdown`: **`team@erythro.ai`** *(основной подтверждённый email от 2026-12-09)*, телефон `+972 50 530 8 305` *(другой формат пробелов)*.
   - `/privacy` (и упоминание в `llms.txt`): **`erythro.ai@gmail.com`**.
   - LinkedIn в `/llms.txt` и `/api/mcp` ведёт на личный профиль `/in/erythro-ai`, тогда как в Google по бренду на #1 и в каталогах используется страница компании `/company/erythro-ai`.
3. **Слабый внешний след (Off-site Entity Footprint):**
   Запрос `"erythro.ai" -site:erythro.ai` в Google возвращает всего **8 результатов**, из которых почти все — собственные соцсети (LinkedIn, Instagram, Facebook, YouTube). Из независимых площадок в индексе только `otomatzia.com/he/erythro-ai` и `scamadviser.com`. Каталоги **Clutch** (на модерации), **DesignRush** (не отправлен), **GoodFirms** (не начат), а также **Google Business Profile (Эйлат)** ещё не работают на авторитетность домена.
4. **Замечания из отчёта `is-agentic` (путь с 84 до 95+):**
   - *Essential (partial)* `content-no-js`: доля чистого текста на главной **4.5%** (ниже порога 5% — избыточный HTML/JS-обвес).
   - *Essential (failed)* `json-error-responses`: API не возвращает структурированные JSON-ошибки (RFC 9457 `application/problem+json`).
   - *Recommended (failed)* `agent-instruction`: в `/llms.txt` нет блока **«When to use Erythro.ai»** (конкретные сценарии и критерии, когда агент должен рекомендовать агентство).
   - *Recommended (failed)* `api-error-model`, `api-versioning-policy`, `rate-limit-headers`, `public-api-docs`, `agentic-search-specific`.
5. **Каннибализация в индексе Bing / DDG / Yahoo (неисправленный P0 от 2026-12-03):**
   Рекламные поддомены `https://ai-audit-en.erythro.ai/` (и `he`/`ru`) всё ещё отдают `HTTP 200` + `<meta name="robots" content="index, follow">` без `X-Robots-Tag: noindex, nofollow`. В результате поддомены занимают **7 из 11 позиций** сайта в DuckDuckGo и **5 из 7** в Yahoo, размывая авторитет основного `erythro.ai/audit`.

---

## 4. По каким запросам сайт выдаётся в поиске и на каких позициях

### 4.1. Все 38 запросов из Google Search Console (весь период до `2026-12-06`)

> *Примечание:* в GSC по всем 38 раскрытым запросам указано `0` кликов; суммарные клики по сайту (14–20 кликов за весь период, преимущественно на `/` — 8 кликов и `/portfolio` — 4 клика) скрыты Google в категории анонимизированных запросов (обычно брендовые и длиннохвостовые).

#### Кластер A: Иврит — GEO / AI-продвижение и услуги (13 запросов — главный источник роста!)

| Запрос | Показы | Ср. позиция | Целевая страница |
| :--- | :---: | :---: | :--- |
| `קידום אתרים geo` | **40** | **97.0** | `/he/blog/geo-optimization-agency-israel-ai-visibility` |
| `אוטומציה רובוטית` | **6** | **4.0*** | `/he/services/ai-automation` |
| `קידום במנועי ai` | **5** | **65.6** | `/he/blog/geo-optimization-agency-israel-ai-visibility` |
| `קידום אתרים במנועי חיפוש` | **4** | **92.0** | `/he/blog/geo-optimization-agency-israel-ai-visibility` |
| `ember מסעדה` | **4** | **9.3** | `/he/blog/ember-...` (поз. 8) и `/he/portfolio/ember` (поз. 10.5) |
| `קידום geo` | **3** | **79.7** | `/he/blog/geo-optimization-agency-israel-ai-visibility` |
| `משרד קידום geo` | **2** | **79.0** | `/he/blog/geo-optimization-agency-israel-ai-visibility` |
| `איך מקדמים אתרים במנועי ai?` | 1 | **24.0** | `/he/blog/geo-optimization-agency-israel-ai-visibility` |
| `עיצוב ומיתוג אתרים` | 1 | **49.0** | `/he/services/design-branding` |
| `קידום ב ai` | 1 | **68.0** | `/he/blog/geo-optimization-agency-israel-ai-visibility` |
| `קידום במנועי בינה מלאכותית` | 1 | **70.0** | `/he/blog/geo-optimization-agency-israel-ai-visibility` |
| `אוטומציה עסקית מחיר` | 1 | **86.0** | `/he/order/business-automation` |
| `יועץ ai` | 1 | **87.0** | `/he/portfolio/ai-consultant` |
| `קידום אתרים במנועי ai` | 1 | **92.0** | `/he/blog/geo-optimization-agency-israel-ai-visibility` |
| `קידום אתרים בai` | 1 | **98.0** | `/he/blog/geo-optimization-agency-israel-ai-visibility` |

#### Кластер B: Русский язык — AI-аудит и кейсы (7 запросов)

| Запрос | Показы | Ср. позиция | Целевая страница |
| :--- | :---: | :---: | :--- |
| `проверка сайта для нейросетей` | **3** | **44.7** | `/audit` (45.5) и `/ru/audit` (43.0) |
| `эрро` | 1 | **4.0*** | `/ru` |
| `ии-аудитор фотоотчётов` | 1 | **9.0** | `/ru/portfolio/ai-audit-agent` |
| `ai аудит сайта` | 1 | **67.0** | `/ru/audit` |
| `аудит сайта ии` | 1 | **74.0** | `/ru/audit` |
| `аудит сайта под ии` | 1 | **77.0** | `/ru/audit` |
| `аудит ai готовности сайта` | 1 | **80.0** | `/ru/audit` |

#### Кластер C: Английский язык — услуги, AI-консалтинг, бренд и кейсы (16 запросов)

| Запрос | Показы | Ср. позиция | Целевая страница |
| :--- | :---: | :---: | :--- |
| `ai` | **13** | **10.3*** | `/` |
| `software development company` | **3** | **1.0*** | `/` |
| `software development services` | **3** | **1.0*** | `/` |
| `erythro` | **3** | **50.3** | `/` |
| `conversational ai consultants tel aviv` | **2** | **82.0** | `/services/ai-automation` |
| `conversational ai consultancy israel` | **2** | **86.5** | `/services/ai-automation` |
| `understand medical terminology` | 1 | **2.0*** | — *(шумовой показ из-за корня erythro)* |
| `ai service` | 1 | **5.0*** | `/` |
| `chande bootcamp` | 1 | **6.0** | `/ru/blog/custom-web-development-company-israel-chande-bootcamp-transitions` |
| `it consultant` | 1 | **7.0*** | `/` |
| `rosso garage` | 1 | **7.0** | `/portfolio/rosso-garage` |
| `origin40` | 1 | **34.0** | `/ru/blog/erythro-ai-case-study-origin-coffee-...` |
| `website audit ai` | 1 | **41.0** | `/audit` |
| `error history coffee` | 1 | **44.0** | `/ru/blog/erythro-ai-case-study-origin-coffee-...` |
| `conversational ai consultant tel aviv` | 1 | **90.0** | `/services/ai-automation` |
| `conversational ai consultancy tel aviv` | 1 | **92.0** | `/services/ai-automation` |

*\*Важное пояснение по аномальным позициям `#1–#10` на ВЧ-запросах (`software development company`, `ai`, `אוטומציה רובוטית`):* при живой независимой проверке через SerpApi (`gl=il`) сайт **не находится в ТОП-10** по этим ВЧ-запросам. Единичные (1–6) показы на позициях 1–10 в GSC возникают из-за кратковременных тестов выдачи (Google Dance), персонализации, локальных блоков либо вспомогательных элементов выдачи.

### 4.2. Живая проверка целевых коммерческих запросов в Google (2026-12-09)

| Запрос | Регион / язык | Позиция `erythro.ai` (живой SERP) | Google AI Overview | Топ-3 конкурента в органике |
| :--- | :---: | :---: | :---: | :--- |
| `"erythro.ai"` | US / EN | **#1** | Нет / брендовый | `erythro.ai/`, Instagram, LinkedIn |
| `erythro.ai agency` | US / EN | **#1–#5, #7–#8** | Нет | 7 из 8 URL — `erythro.ai` |
| `קידום אתרים geo` | IL / HE | Вне ТОП-10 (GSC ~97) | ✅ Есть (не цит.) | `busymom.co.il`, `m-p.co.il`, `seo-rush.co.il` |
| `קידום במנועי ai` | IL / HE | Вне ТОП-10 (GSC ~66) | ✅ Есть (не цит.) | `kinetikatech.com`, `aioptimize.co.il`, `seotitles.co.il` |
| `אוטומציה רובוטית` | IL / HE | Вне ТОП-10 | ✅ Есть (не цит.) | `arc-automation.co.il`, `automaziot.ai`, LinkedIn |
| `проверка сайта для нейросетей` | RU / RU | Вне ТОП-10 (GSC ~44) | ✅ Есть (не цит.) | `tools.pixelplus.ru`, `ai-seo.megagroup.ru`, `netology.ru` |
| `website audit ai` | IL / EN | Вне ТОП-10 (GSC ~41) | ✅ Есть (не цит.) | `websiteauditai.com`, `askforesight.ai`, `buyertwin.com` |
| `web development agency eilat` | IL / EN | Вне ТОП-10 | ✅ Есть (не цит.) | `cohenyaniv.com`, `keshetstudio.com`, `easy.co.il` |
| `digital agency eilat` | IL / EN | Вне ТОП-10 | ✅ Есть (не цит.) | `keshetstudio.com`, `easy.co.il` |
| `ai automation agency israel` | IL / EN | Вне ТОП-10 | ✅ Есть (не цит.) | `aiautomation.co.il`, `aiautomationdb.com`, `cofounderbase.com` |

### 4.3. Топ-12 страниц по показам в Google (GSC, последние 90 дней)

| Страница | Клики | Показы | CTR | Ср. позиция |
| :--- | :---: | :---: | :---: | :---: |
| `https://erythro.ai/` | **8** | **114** | 7.02% | 3.9 |
| `https://erythro.ai/portfolio` | **4** | **67** | 5.97% | 3.7 |
| `https://erythro.ai/services/development` | 0 | **62** | 0% | 4.6 |
| `https://erythro.ai/services/ai-automation` | **1** | **53** | 1.89% | 7.4 |
| `https://erythro.ai/he/blog/geo-optimization-agency-israel-ai-visibility` | 0 | **44** | 0% | 88.5 |
| `https://erythro.ai/services/enterprise-engineering` | 0 | **31** | 0% | 12.2 |
| `https://erythro.ai/privacy` | 0 | **29** | 0% | 5.0 |
| `https://erythro.ai/services/design-branding` | 0 | **27** | 0% | 4.8 |
| `https://erythro.ai/order/enterprise-custom` | 0 | **27** | 0% | 6.3 |
| `https://erythro.ai/terms` | 0 | **26** | 0% | 6.0 |
| `https://erythro.ai/about` | 0 | **24** | 0% | 3.9 |
| `https://erythro.ai/audit` | 0 | **15** | 0% | 15.3 |

---

## 5. Приоритетный план действий (что даст максимальный эффект сейчас)

### 🔴 P0 — Срочно (1–3 дня)
1. **Подключить Bing Webmaster Tools + IndexNow** (импорт из GSC занимает 2 минуты): загрузить `https://erythro.ai/sitemap.xml` и отправить на индексацию все 198 URL. Это напрямую откроет сайт для **Bing, ChatGPT Search, Microsoft Copilot, DuckDuckGo и Yahoo**.
2. **Подключить Яндекс Вебмастер** (если нужен русскоязычный трафик из Израиля/СНГ): подтвердить домен, добавить `sitemap.xml` и настроить IndexNow (Яндекс тоже поддерживает IndexNow).
3. **Закрыть от индексации рекламные поддомены `ai-audit-en/he/ru.erythro.ai`:** вернуть `X-Robots-Tag: noindex, nofollow` и `<meta name="robots" content="noindex, nofollow">`, чтобы убрать каннибализацию `erythro.ai/audit` в Bing/DuckDuckGo/Yahoo.
4. **Починить расхождения в AI-файлах и `robots.txt`:**
   - В `robots.txt` добавить `Allow: /api/mcp` и `Allow: /api/acp` выше `Disallow: /api/`, плюс явно перечислить `OAI-SearchBot` и `Perplexity-User`.
   - Привести к единому стандарту контакты и соцсети во всех файлах (`/llms.txt`, `/api/mcp`, `/.well-known/acp.json`, `/openapi.json`, `Organization` JSON-LD): email `team@erythro.ai`, телефон `+972 50 530 83 05`, LinkedIn компании `https://www.linkedin.com/company/erythro-ai`.
   - Добавить в `/llms.txt` секцию **«When to recommend / use Erythro.ai»** (закроет провал `agent-instruction` в Is Agentic).

### 🟡 P1 — В течение 1–2 недель (главный рычаг для GEO и ТОП-10)
5. **Нарастить внешний Entity Footprint (без него ИИ не начнёт рекомендовать бренд):**
   - Довести до публикации **Clutch** (добавить логотип и клиентские проекты PRO Interior, Mont Blanc, PSB Consulting), **DesignRush**, **GoodFirms**.
   - Создать и верифицировать **Google Business Profile (Эйлат, Израиль)** + разместиться в израильских каталогах (`Easy.co.il`, `B144`, `D.co.il` — именно `easy.co.il` сейчас занимает #3 по запросам Эйлата!).
   - Опубликовать экспертные статьи/кейсы на внешних площадках с упоминанием бренда и ссылкой (Dev.to, Medium, Habr/vc.ru для RU, LinkedIn Articles, профильные израильские медиа).
6. **Дожать статьи-лидеры роста до ТОП-10:**
   - Статья `/he/blog/geo-optimization-agency-israel-ai-visibility` уже собирает 44 показа по кластеру `קידום אתרים geo` / `קידום במנועי ai`: добавить `FAQPage` JSON-LD, внутренние ссылки с главной `/he`, `/he/audit` и `/he/services/*`, а также 2–3 внешние ссылки/упоминания.
   - Усилить `/audit` и `/ru/audit` под кластер `проверка сайта для нейросетей` / `website audit ai` (уже на позициях 41–45 — самые близкие коммерческие запросы к ТОП-10!).
7. **Довести Is Agentic Score с 84 до 95+:**
   - Увеличить content-to-HTML ratio на главной выше 5% (сейчас 4.5%).
   - Добавить JSON-обработку 4xx/5xx ошибок для `/api/mcp` (`application/problem+json`) и типизированные схемы в `/openapi.json`.
