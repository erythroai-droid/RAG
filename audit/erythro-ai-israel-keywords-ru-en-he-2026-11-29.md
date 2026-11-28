---
title: "Анализ ВЧ, СЧ и НЧ поисковых запросов для Erythro.ai по Израилю (RU / EN / HE)"
date: 2026-11-29
status: completed
domain: "erythro.ai"
geo: "Israel (IL / gl=il)"
languages:
  - he
  - en
  - ru
tags:
  - seo-analytics
  - semantic-core
  - keywords-israel
  - erythro-ai
  - geo
  - serp-analysis
related:
  - "[[erythro-ai-seo-audit-israel-2026-11-19]]"
  - "[[erythro-ai-seo-action-plan-agents-2026-11-19]]"
  - "[[israel-search-demand-and-leak-lp-alignment-2026-11]]"
  - "[[AI_VISIBILITY]]"
---

# Анализ ВЧ, СЧ и НЧ запросов для `https://erythro.ai/` по Израилю (RU / EN / HE)

**Дата сбора данных:** 29 ноября 2026 г.  
**Источники:**
1. **Google Search Console (`https://erythro.ai/`)** — срез за 12 месяцев (`2025-11-27` – `2026-11-26`), фильтр `country=ISR` и глобальный срез.
2. **Google Analytics 4 (`properties/543568002`)** — срез `Israel` по языкам и каналам (`2026-06-01` – `2026-11-29`).
3. **Google Trends (`geo=IL`, 12 мес.)** — 4 кросс-запроса для эмпирического сравнения относительного спроса внутри Израиля.
4. **Google Autocomplete (`gl=il`, `hl=ru / en / iw`)** — 18 веток реальных поисковых подсказок в Израиле.
5. **Живой SERP Google.co.il (`location=Israel`, `gl=il`, `hl=ru / en / iw`)** — 18 коммерческих запросов (ВЧ/СЧ/НЧ): ТОП-5 конкурентов, Local Pack, Google AI Overview, People Also Ask (PAA), Related Searches.

---

## 1. Главные выводы (Executive Summary)

1. **Текущая органическая видимость в Израиле (GSC на 2026-11-26):**
   - По Израилю (`ISR`) в GSC зафиксировано всего **3 неанонимизированных запроса** — все на английском и с **0 кликов**: `ai` (10 показов, поз. 9.9), `ai service` (1 показ, поз. 5.0), `it consultant` (1 показ, поз. 7.0).
   - По всем 18 проверенным коммерческим запросам (6 RU + 6 EN + 6 HE) в живом Google.co.il **`erythro.ai` отсутствует в ТОП-10**.
   - **Главный технический блокер сохраняется на 29.11.2026:** у сайта нет отдельных URL `/he/` и `/ru/` (отдают ошибку/нет маршрутов) и **0 тегов `hreflang`** в HTML — переключение языка работает через cookie, поэтому Googlebot индексирует **только английский HTML** (`sitemap.xml` содержит 56 URL без языковых префиксов). **Без URL-локализации `/he/` и `/ru/` сайт физически не сможет ранжироваться по ивритским и русским запросам из этого отчёта.**
2. **Реальное распределение спроса в Израиле (по Google Trends `geo=IL`):**
   - **Иврит (`HE`) — ~75–85% всего локального коммерческого спроса.** Пример: `בניית אתרים` имеет среднегодовой индекс **69**, тогда как `web development israel` (EN) и `создание сайтов израиль` (RU) в одной шкале дают **< 1**.
   - **Английский (`EN`) — ~15–20% спроса, но самый высокий средний чек** (хайтек, B2B SaaS, стартапы, международные компании в Тель-Авиве/Герцлии). При этом израильские IT-заказчики часто ищут на английском **без гео-хвоста** (`ai automation` = индекс **42**, `web design` = **24**, `web development` = **23**).
   - **Русский (`RU`) — ~5% спроса, но почти нулевая конкуренция** (зона самых быстрых побед в ТОП-3 за 2–6 недель после запуска `/ru/`).
3. **100% AI Overview в выдаче Израиля:** на **всех 18 из 18** проверенных запросов Google.co.il (RU, EN, HE) показывает блок **Google AI Overview**. Классическое SEO в Израиле в 2026–2027 гг. обязано сочетаться с GEO (структурированные ответы, FAQ Schema, кейсы с цифрами, `llms.txt`).
4. **3 опасные «ловушки интента» (Intent Traps) на иврите**, где формально высокий трафик НЕ даёт B2B-клиентов:
   - `בדיקת אתר` (индекс Trends 9) → **9 из 13 подсказок Google — проверка сайтов на фишинг и мошенничество** (`בדיקת אתר מזויף`, `פישינג`, `זדוני`).
   - `אוטומציה עסקית ai` → **весь ТОП-5 органики занят курсами и вузами** (`smart-college.co.il`, `hitech-school.biu.ac.il`, `study.co.il`, `johnbryce.co.il`), а 10 из 15 подсказок — про обучение (`קורס`, `לימודים`, `דרושים`).
   - `בניית אתרים ai` → **весь ТОП-5 занят бесплатными AI-конструкторами** (`site.pro`, `Wix`, `gamma.app`, `coi.co.il` «за 3 минуты бесплатно»).

---

## 2. Эмпирическая калибровка спроса в Израиле (Google Trends `geo=IL`, 12 мес.)

| Группа сравнения (Trends `IL`) | Запрос | Средний индекс (12 мес.) | Индекс (ноябрь 2026) | Вывод по уровню |
| :--- | :--- | :---: | :---: | :--- |
| **Кросс-языковое (Web Dev)** | `בניית אתרים` (HE) | **69** | 64 | Абсолютный ВЧ в Израиле |
| | `בניית אתרים לעסקים` (HE) | **1** | 5 | Коммерческий ВЧ/верхний СЧ |
| | `web development israel` (EN) | **< 1** | < 1 | СЧ/ВЧ внутри EN-сегмента IL |
| | `создание сайтов израиль` (RU) | **< 1** | < 1 | Локальный ВЧ внутри RU-сегмента IL |
| **HE: базовые услуги** | `קידום אתרים` (SEO) | **41** | 28 | Крупнейший ВЧ в диджитале IL |
| | `בניית אתרים` (сайты) | **18** | 16 | Второй по объёму ВЧ |
| | `בדיקת אתר` (проверка сайта) | **9** | 12 | Высокий объём, но **фишинг-интент!** |
| | `אוטומציה עסקית` (автоматизация) | **1** | 1 | СЧ (сильный перекос в курсы) |
| | `עיצוב אתרים` (веб-дизайн) | **1** | 4 | Чистый коммерческий СЧ |
| **EN: без гео-хвоста в IL** | `ai automation` | **42** | 5 | Главный растущий EN ВЧ в IL |
| | `web design` | **24** | 11 | ВЧ |
| | `web development` | **23** | 3 | ВЧ |
| | `website audit` | **1** | < 1 | Целевой коммерческий СЧ |
| | `seo audit` | **< 1** | 1 | Целевой СЧ/НЧ |
| **AI / GEO тренды в IL** | `ai automation` (EN) | **42** | 5 | Доминирует по объёму |
| | `סוכני ai` (HE: AI-агенты) | **1** | **9** | **Взрывной рост к концу 2026!** |
| | `בניית אתרים ai` (HE) | **< 1** | 2 | DIY-конструкторы (не целевой ВЧ) |
| | `קידום אתרים ai` (HE) | **< 1** | 1 | **Голубой океан** (GEO/AI SEO) |

### Калибровка порогов ВЧ / СЧ / НЧ для рынка Израиля
Рынок Израиля (~10 млн населения) компактнее США и РФ, поэтому классификация ВЧ/СЧ/НЧ должна быть привязана к каждому языковому сегменту отдельно:

| Сегмент | ВЧ (Высокочастотные) | СЧ (Среднечастотные) | НЧ (Низкочастотные) | Главная роль в стратегии `erythro.ai` |
| :--- | :--- | :--- | :--- | :--- |
| **Иврит (`HE`)** | Ориентир ~1 500–10 000+ / мес | ~200–1 500 / мес | ~10–200 / мес | **Основной генератор B2B-лидов** (фокус на СЧ + коммерческие НЧ) |
| **Английский (`EN` в IL)** | ~500–3 000+ / мес *(без geo)* | ~80–500 / мес | ~10–80 / мес | **Высокочековые B2B/Startup/Enterprise сделки** (фокус на НЧ + каталоги) |
| **Русский (`RU` в IL)** | ~150–600 / мес | ~40–150 / мес | ~5–40 / мес | **Быстрые победы (ТОП-3 за недели)** + локальные SMB/релоканты |

> *Примечание по точности:* Индексы Trends, подсказки Autocomplete, состав ТОП-5, AI Overview, Local Pack и данные GSC/GA4 — **фактические данные на 29.11.2026**. Ориентиры месячной частотности приведены как калибровочные диапазоны для сегментации кластеров (для точных ставок CPC/volume в PPC дополнительно сверять в Google Ads Keyword Planner по конкретным ключам).

---

## 3. ИВРИТ (`HE`, `gl=il`, `hl=iw`) — Приоритет №1 по объёму рынка

### 3.1. ВЧ-запросы (Высокочастотные, высокая конкуренция)

| Запрос (HE) | Перевод | Кластер | Интент | Реалии SERP IL и конкуренция | Целевой URL `erythro.ai` | Комментарий для стратегии |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `בניית אתרים` | создание сайтов | Web Dev | Коммерч./Смеш. | Экстремальная (Local Pack + AIO + Wix/агентства) | `/he/services/development` | Идти через СЧ/НЧ, не в лоб на старте |
| `בניית אתרים לעסקים` | создание сайтов для бизнеса | Web Dev | Коммерческий | Высокая (`clicky.co.il`, `lana.co.il`, `midrag`, `ekd.co.il`, `leos.co.il` + Local Pack) | `/he/services/development` | **Главный коммерческий ВЧ-ориентир** |
| `בניית אתר לעסק` | создание сайта для бизнеса | Web Dev | Коммерческий | Высокая | `/he/services/development` | Синоним, высокая конверсия в заявку |
| `קידום אתרים` | продвижение сайтов (SEO) | SEO/GEO | Коммерческий | Экстремальная (крупнейший ВЧ в IL) | `/he/audit` / блог | Не конкурировать в лоб; заходить через AI/GEO |
| `בניית אתרים מחיר` | создание сайтов цена | Web Dev | Транзакционный | Высокая (каталоги цен, `midrag`) | `/he/services/development` + калькулятор | Высочайший интент покупки — нужна прозрачная вилка в ₪ |
| `עיצוב אתרים` | веб-дизайн | Design | Коммерческий | Средне-высокая | `/he/services/design-branding` | Чистый коммерческий спрос, легче чем `בניית אתרים` |
| `בניית אתרים ai` ⚠️ | создание сайтов AI | Web Dev / DIY | Инфо / DIY | ТОП-5 = `site.pro`, `Wix`, `gamma.app`, `coi.co.il` | *Только блог-перехват* | **Ловушка DIY!** Люди ищут бесплатный конструктор, не агентство |
| `בדיקת אתר` ⚠️ | проверка сайта | Audit / Scam | Смешанный | 9/13 подсказок = фишинг (`מזויף`, `פישינג`, `אמין`) | *Не таргетировать в лоб!* | **Ловушка фишинга!** Обязательны уточнения `SEO` / `AI` / `מהירות` |

### 3.2. СЧ-запросы (Среднечастотные — ядро коммерческого трафика)

| Запрос (HE) | Перевод | Кластер | Интент | Реалии SERP IL / Подсказки | Целевой URL `erythro.ai` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `בניית אתרים מקצועיים` | профессиональное создание сайтов | Web Dev | Коммерческий | Подтверждено Autocomplete & Related; отсекает DIY/бесплатников | `/he/services/development` |
| `חברה לבניית אתרים` | компания по созданию сайтов | Web Dev | Коммерческий | Чистый B2B-интент (ищут именно агентство/компанию) | `/he/services/development` |
| `בניית אתרים לעסקים קטנים` | сайты для малого бизнеса | Web Dev | Коммерческий | Высокий спрос (`midrag`, `ekd.co.il`), подходит под быстрые пакеты | `/he/services/development` |
| `בניית אתרים בעיצוב אישי` | сайты с индивидуальным дизайном | Web Dev / Design | Коммерческий | Отсекает шаблоны Wix/WordPress — идеальный профиль клиента Erythro | `/he/services/design-branding` |
| `עיצוב אתרים ומיתוג לעסקים` | веб-дизайн и брендинг для бизнеса | Design & Branding | Коммерческий | Средняя (`stzur.com`, `int-studio.com`, `studio-deshe.co.il` + Local Pack) | `/he/services/design-branding` |
| `עיצוב אתרים ברמה גבוהה` | веб-дизайн высокого уровня | Design & Branding | Коммерческий | #1 подсказка Autocomplete в Израиле! Премиум-сегмент | `/he/services/design-branding` |
| `עיצוב אתרים ui ux` | UI/UX дизайн сайтов | Design & Branding | Коммерческий | Подтверждено Autocomplete; стартапы и продуктовые компании | `/he/services/design-branding` |
| `סטודיו לעיצוב אתרים` | студия веб-дизайна | Design & Branding | Коммерческий | Related Search; B2B-заказчики | `/he/services/design-branding` |
| `אוטומציות לעסקים` | автоматизации для бизнеса | AI Automation | Коммерческий | Гораздо чище, чем `אוטומציה עסקית` (меньше курсов) | `/he/services/ai-automation` |
| `סוכנות אוטומציה עסקית` | агентство бизнес-автоматизации | AI Automation | Коммерческий | Подтверждено Related Searches! **Прямой B2B-покупатель** | `/he/services/ai-automation` |
| `סוכני ai` / `סוכני ai לעסקים` | AI-агенты для бизнеса | AI Automation | Коммерч./Инфо | **Взрывной рост в Trends (1 → 9 в ноябре 2026!)** | `/he/services/ai-automation` |
| `פתרונות בינה מלאכותית לעסקים` | AI-решения для бизнеса | AI Automation | Коммерческий | Подтверждено Autocomplete; чистый B2B без «курсов» | `/he/services/ai-automation` |
| `בינה מלאכותית לעסקים קטנים` | ИИ для малого бизнеса | AI Automation | Коммерч./Инфо | #1 подсказка Autocomplete для `בינה מלאכותית לעסקים` | `/he/services/ai-automation` |
| `קידום אתרים ai` / `קידום אתרים אורגני ai` | SEO с AI / продвижение в AI | GEO / AI Audit | Коммерческий | Подтверждено Autocomplete; низко-средняя конкуренция | `/he/audit` + блог-хаб |
| `בדיקת קידום אתרים` / `בדיקת seo לאתר` | проверка SEO сайта | AI Audit | Коммерч./Tool | Чистый SEO-интент без примеси фишинга | `/he/audit` |
| `שיפור יחס המרה` | повышение конверсии (CRO) | CRO / Audit | Коммерческий | B2B-бизнесы, уже тратящие деньги на рекламу | `/he/audit` + `leak-he` |
| `בניית אתרים תל אביב` / `חיפה` / `ירושלים` / `אילת` | создание сайтов по городам | Local Web Dev | Коммерческий | Local Pack; гео-посадочные или секция городов + GBP | `/he/services/development` |

### 3.3. НЧ-запросы (Низкочастотные — «голубой океан» и быстрый вход в ТОП-5)

| Запрос (HE) | Перевод | Кластер | Интент | Конкуренция / Реалии SERP IL | Целевой URL `erythro.ai` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `קידום אתרים במנועי ai` | продвижение сайтов в AI-поисковиках | **GEO** | Коммерческий | Низко-средняя (`koranga.co.il`, `seo-rush.co.il`, `danielzrihen.co.il`, `adactive.co.il`) | `/he/audit` + pillar-статья |
| `קידום geo` / `שירותי geo בישראל` | GEO-продвижение / услуги GEO в Израиле | **GEO** | Коммерческий | **Низкая** (в выдаче всего 4–6 локальных игроков) | `/he/audit` + `/he/blog` |
| `בדיקת אתר ai` | AI-проверка сайта | **AI Audit** | Коммерч./Tool | **Низкая** (`wwcrm.co.il`, `audit.lior-ai.com`, `go.topicpen.com`, `ligaseo.co.il`) | `/he/audit` |
| `בדיקת נראות ב-chatgpt` / `בדיקת הופעת אתר ב-chatgpt` | проверка видимости в ChatGPT | **AI Audit / GEO** | Коммерч./Tool | **Очень низкая** — прямое попадание в продукт `/audit`! | `/he/audit` |
| `בדיקת מהירות אתר ו-seo חינם` | бесплатная проверка скорости и SEO | **AI Audit** | Инструмент | Низко-средняя; отличный вход в воронку | `/he/audit` |
| `בניית סוכן ai לעסק` / `פיתוח סוכן ai לוואטסאפ` | создание AI-агента / для WhatsApp | **AI Automation** | Транзакционный | **Очень низкая**, высокий чек, нет засилья курсов | `/he/services/ai-automation` |
| `אוטומציה עסקית מחיר` / `הטמעת ai בעסקים` | цена автоматизации / внедрение AI | **AI Automation** | Коммерческий | Низкая, отсекает студентов курсов | `/he/services/ai-automation` |
| `אוטומציה לוואטסאפ ו-crm` | автоматизация WhatsApp и CRM | **AI Automation** | Транзакционный | **Очень низкая**, #1 боль израильского SMB | `/he/services/ai-automation` |
| `פיתוח אתר next.js ישראל` | разработка сайта на Next.js Израиль | **Web Dev** | Транзакционный | **Почти нулевая**, премиальные клиенты | `/he/services/development` |
| `שדרוג אתר וורדפרס איטי` / `מעבר מוורדפרס ל-next.js` | ускорение медленного WP / миграция | **Web Dev / CRO** | Болевой B2B | **Почти нулевая** — идеально под оффер спринта ₪2,200 и редизайна! | `/he/services/development` + блог |
| `אבטחת אתרי וורדפרס לעסקים` | безопасность WordPress-сайтов | **Enterprise / Dev** | Болевой B2B | Низкая; закрывает частую боль взломов в IL | `/he/services/enterprise-engineering` |
| `אופטימיזציה לדף נחיתה` / `למה האתר לא מביא לידים` | оптимизация лендинга / почему нет лидов | **CRO / Audit** | Болевой B2B | Низкая; прямое попадание в воронку Revenue Leak | `/he/audit` + `/he/blog` |
| `חבילת מיתוג עסקי ואתר` | пакет брендинг + сайт | **Design & Branding** | Транзакционный | Низкая (`talisinay.com` на #5) | `/he/services/design-branding` |
| `עיצוב אתרים לעורכי דין` / `למסעדות` / `לקליניקות` | дизайн сайтов для юристов / ресторанов / клиник | **Design / Portfolio** | Нишевой B2B | Низкая (в портфолио уже есть `ember`, `la-scala`, `psb-consulting`!) | `/he/portfolio` + кейсы |

> **Минус-интент для иврита (отсекать в Google Ads и не таргетировать в коммерческом SEO):**  
> `קורס`, `לימודים`, `דרושים`, `שכר`, `חינם` *(кроме воронки `/audit`)*, `בזול`, `פרוג`, `בר אילן`, `מזויף`, `פישינג`, `זדוני`, `חשוד`, `אמין`, `קישור`, `אתרוג`, `הצבעה`, `wix בחינם`.

---

## 4. АНГЛИЙСКИЙ (`EN`, `gl=il`, `hl=en`) — Хайтек, стартапы и международный B2B в Израиле

> **Ключевая особенность выдачи `EN` в Израиле:**  
> По ВЧ и СЧ запросам (`web development company israel`, `web design agency tel aviv`, `ai automation agency israel`) в ТОП-5 доминируют **каталоги-агрегаторы**: **`techbehemoths.com`** (занимает сразу #1, #2 и #3!), **`themanifest.com`**, **`clutch.co`**, **`aiautomationdb.com`** (всего 9 компаний по Израилю!), **`cofounderbase.com`** (всего 8 компаний!).  
> **Вывод:** Для захвата EN-трафика в Израиле нужна **двойная стратегия** — собственные оптимизированные страницы + обязательное присутствие `Erythro.ai` в этих 5 каталогах.

### 4.1. ВЧ-запросы (Высокочастотные в EN-сегменте Израиля)

| Запрос (EN) | Кластер | Интент | Реалии SERP IL (2026-11-29) | Целевой URL `erythro.ai` |
| :--- | :--- | :--- | :--- | :--- |
| `web development company israel` | Web Dev | Коммерческий | ТОП-5 = `techbehemoths.com` (#1–3), `sapphiresolutions.net`, `themanifest.com` + Local Pack | `/services/development` + листинг TechBehemoths/Manifest |
| `website development israel` | Web Dev | Коммерческий | #1 подсказка Autocomplete для `web development israel` | `/services/development` |
| `web design israel` / `website design israel` | Design | Коммерческий | Подтверждено Autocomplete; высокая конкуренция | `/services/design-branding` |
| `ai automation` *(в IL без geo)* | AI Auto | Смешанный | Индекс Trends **42** в Израиле — главный тренд | `/services/ai-automation` + блог |
| `website audit` / `website audit free` | AI Audit | Tool / Инфо | Индекс Trends **1**, 15 подсказок Autocomplete в IL; глобальные инструменты (Ahrefs, Semrush, SEOptimer) | `/audit` |
| `ai seo` / `ai seo agency` / `ai seo services` | GEO / Audit | Коммерч./Инфо | 15 подсказок Autocomplete в IL (вкл. `ai seo checker`, `aeo geo`) | `/audit` + блог-хаб |

### 4.2. СЧ-запросы (Среднечастотные — главный фокус на 2–4 месяца)

| Запрос (EN) | Кластер | Интент | Реалии SERP IL (2026-11-29) | Целевой URL `erythro.ai` |
| :--- | :--- | :--- | :--- | :--- |
| `ai automation agency israel` | AI Automation | Коммерческий | **Очень реалистичный ТОП-5!** (`aiautomationdb.com`, `cofounderbase.com`, `auren.com`, `shalev.agency`, `profitec-ai.com` + Local Pack) | `/services/ai-automation` |
| `website audit service israel` | AI Audit | Коммерческий | Прямые конкуренты: `digiassets.co.il` (*Google + AI Search Review*), `bluewhite.co.il`, `scalifyapp.com`, `grigoriev.co.il` (*₪1,490*) | `/audit` |
| `web design agency tel aviv` | Design & Branding | Коммерческий | Сильные бренды (`themanifest.com`, `guts.agency`, `clutch.co`, `muzedesign.com`, `designit.com` + Local Pack) | `/services/design-branding` |
| `israeli web design company` | Design & Branding | Коммерческий | Подтверждено Autocomplete в IL | `/services/design-branding` |
| `custom web development israel` | Web Dev | Коммерческий | Высокочековые B2B-клиенты | `/services/development` |
| `ai consulting israel` / `ai agents agency israel` | AI Automation | Коммерческий | Растущий сегмент, мало локальных специализированных лендингов | `/services/ai-automation` |
| `website audit ai` / `ai website audit tool` | AI Audit | Tool / Коммерч. | Подтверждено Autocomplete в IL; прямое совпадение с `/audit` | `/audit` |
| `b2b web development agency israel` | Enterprise / Dev | Коммерческий | Стартапы и B2B SaaS в Израиле | `/services/enterprise-engineering` |

### 4.3. НЧ-запросы (Низкочастотные — самый высокий ROI в EN-сегменте)

| Запрос (EN) | Кластер | Интент | Реалии SERP IL (2026-11-29) | Целевой URL `erythro.ai` |
| :--- | :--- | :--- | :--- | :--- |
| `geo optimization agency israel` | **GEO** | Коммерческий | **Высокий приоритет!** (`lightsite.ai`, `getaiso.com`, `devcommx.com`, `keyscouts.com`, `busymom.co.il`) | `/audit` + кейс/лендинг GEO |
| `next.js development agency israel` | **Web Dev** | Транзакционный | **Очень реалистичный ТОП-5:** `techfosoft.com`, `livesites.co.il`, `qognitionagency.com` | `/services/development` |
| `ai visibility audit` / `chatgpt visibility checker` | **AI Audit / GEO** | Tool / Коммерч. | Прямой продукт `erythro.ai/audit` (5 шкал 0–100) | `/audit` |
| `generative engine optimization israel` | **GEO** | Коммерческий | Низкая конкуренция, высокий чек | `/audit` + pillar-статья |
| `conversion rate optimization audit israel` / `cro audit israel` | **CRO / Audit** | Коммерческий | Высокая платёжеспособность (B2B и e-com с активной рекламой) | `/audit` + `leak-en` |
| `custom ai chatbot whatsapp israel` | **AI Automation** | Транзакционный | Локальная специфика Израиля (WhatsApp — главный B2B-канал) | `/services/ai-automation` |
| `rag pipeline development israel` / `enterprise ai agents israel` | **Enterprise / AI** | Транзакционный | Ниша технологических компаний; конкуренция минимальна | `/services/enterprise-engineering` |
| `java spring boot development company israel` | **Enterprise** | Транзакционный | Уже есть в Title `/services/development` — стоит усилить кейсами | `/services/enterprise-engineering` |
| `website audit report example` / `free ai website audit` | **AI Audit** | Tool / Инфо | Подтверждено Autocomplete в IL (есть готовые HTML-сэмплы отчётов!) | `/audit` + `/samples/...` |
| `wordpress to next.js migration agency` | **Web Dev** | Болевой B2B | Отличный вход для дорогих миграций | `/services/development` + блог |

**Реальные вопросы PAA в EN-выдаче Израиля (добавить в FAQ Schema):**
- *How much should a website audit cost?*
- *Can ChatGPT do an SEO audit?*
- *How can I audit my website?*
- *What are the top SEO / AI agencies in Israel?*

---

## 5. РУССКИЙ (`RU`, `gl=il`, `hl=ru`) — «Быстрые победы» и минимальная конкуренция

> **Главное открытие в русскоязычной выдаче Израиля (2026-11-29):**  
> Конкуренция **катастрофически слабая**!
> - По запросу `разработка сайтов тель авив` позиции **#2 и #5** в Google.co.il занимает **сломанный сервер `zpi.co.il` с заголовком `Welcome to nginx!`**, #3 — корейский сайт, #4 — арабская версия `easy.co.il`.
> - По запросу `ai автоматизация бизнеса израиль` на #2 и #3 стоят **пост в Facebook и ролик на YouTube** (адекватный коммерческий лендинг всего один — `sarafanpro.com`).
> - По запросу `аудит сайта израиль` в ТОП-5 — классические SEO-студии (`israsky.co.il`, `uwebagency.co.il`), **ни одного бесплатного интерактивного AI/GEO-аудитора на русском в Израиле нет!**
> - Как только `erythro.ai` откроет SSR-маршруты `/ru/*` с `hreflang="ru"`, сайт сможет занять **ТОП-3 по большинству RU-запросов Израиля за 3–6 недель**.

### 5.1. ВЧ-запросы (для компактного RU-сегмента Израиля)

| Запрос (RU) | Кластер | Интент | Реалии SERP IL (2026-11-29) | Целевой URL `erythro.ai` |
| :--- | :--- | :--- | :--- | :--- |
| `создание сайтов в израиле` | Web Dev | Коммерческий | ТОП-5: `pdgstudio.net`, `enter2web.co.il`, `masamedia.co.il`, `okdesigne.com`, `webstrike.co.il` + Local Pack | `/ru/services/development` |
| `разработка сайтов израиль` | Web Dev | Коммерческий | Слабее по конкуренции, более «технический»/B2B-клиент | `/ru/services/development` |
| `заказать сайт в израиле` | Web Dev | Транзакционный | Максимальная готовность к покупке | `/ru/services/development` |
| `seo продвижение сайтов израиль` | SEO/GEO | Коммерческий | ТОП-5: `israsky.co.il`, `seosolution.ua`, `masamedia.co.il`, `seoslon.com`, `enter2web.co.il` | `/ru/audit` + блог |
| `аудит сайта онлайн бесплатно` *(IL)* | AI Audit | Tool / Инфо | Подтверждено Autocomplete в IL; высокая конкуренция сайтов из РФ/СНГ | `/ru/audit` |

### 5.2. СЧ-запросы (Среднечастотные в RU-сегменте Израиля)

| Запрос (RU) | Кластер | Интент | Реалии SERP IL (2026-11-29) | Целевой URL `erythro.ai` |
| :--- | :--- | :--- | :--- | :--- |
| `разработка сайтов тель авив` | Local Web Dev | Коммерческий | **Пустая выдача!** (#2 и #5 = `Welcome to nginx!`, + Local Pack) | `/ru/services/development` |
| `создание сайтов хайфа` / `нетания` / `ашдод` / `иерусалим` / `эйлат` | Local Web Dev | Коммерческий | Сверхнизкая конкуренция; отличные города с крупной русскоязычной диаспорой | `/ru/services/development` + GBP |
| `создание сайтов в израиле цена` | Web Dev | Транзакционный | Вопрос #1 в PAA: *«Сколько в среднем берут за создание сайта?»* | `/ru/services/development` |
| `создание сайта для бизнеса израиль` | Web Dev | Коммерческий | Отсекает сайты-визитки за 500 ₪ | `/ru/services/development` |
| `создание интернет магазина в израиле` | Web Dev | Транзакционный | Коммерческий B2B-спрос (с интеграцией израильских платежей/доставки) | `/ru/services/development` |
| `веб студия в израиле` / `диджитал агентство израиль` | Brand / Agency | Коммерческий | Ищут агентство, а не фрилансера | `/ru` |
| `автоматизация бизнеса израиль` | AI Automation | Коммерческий | Очень слабая конкуренция (`sarafanpro.com`) | `/ru/services/ai-automation` |
| `веб дизайн израиль` | Design | Коммерческий | В выдаче примесь курсов (`newman.co.il`) и программы Маса (`masaisrael.org`)! | `/ru/services/design-branding` |

### 5.3. НЧ-запросы (Низкочастотные — мгновенный ТОП-1–3 в Израиле)

| Запрос (RU) | Кластер | Интент | Реалии SERP IL (2026-11-29) | Целевой URL `erythro.ai` |
| :--- | :--- | :--- | :--- | :--- |
| `ai автоматизация бизнеса израиль` | **AI Automation** | Коммерческий | **Почти пусто:** `sarafanpro.com`, Facebook, YouTube, `nikta.ai` | `/ru/services/ai-automation` |
| `внедрение ии в бизнес израиль` / `ии агенты для бизнеса израиль` | **AI Automation** | Транзакционный | Вопросы PAA: *«Сколько стоит ИИ автоматизация?»*, *«Где купить ИИ-агенты?»* | `/ru/services/ai-automation` |
| `чат бот whatsapp для бизнеса израиль` | **AI Automation** | Транзакционный | Супер-прикладной запрос для русскоязычного бизнеса в Израиле | `/ru/services/ai-automation` |
| `аудит сайта израиль` / `технический аудит сайта израиль` | **AI Audit** | Коммерческий | ТОП-5: `israsky.co.il`, `uwebagency.co.il`, `gde-deshevle.co.il` — нет AI/GEO | `/ru/audit` |
| `ai аудит сайта бесплатно` / `проверка видимости сайта в chatgpt` | **AI Audit / GEO** | Tool / Коммерч. | **Нулевая конкуренция в IL** — прямое попадание в `/audit` | `/ru/audit` |
| `geo продвижение сайтов израиль` / `продвижение сайта в нейропоиске` | **GEO** | Коммерческий | **Голубой океан** | `/ru/audit` + `/ru/blog` |
| `веб дизайн брендинг израиль` / `создание фирменного стиля израиль` | **Design & Branding** | Коммерческий | Низкая (`theglyph.digital`, `mishely.com`, `enter2web.co.il`) | `/ru/services/design-branding` |
| `разработка сайта на трех языках израиль` / `сайт на иврите и русском` | **Web Dev (IL USP!)** | Транзакционный | **Уникальная боль Израиля (RTL + HE/RU/EN)!** Идеально под экспертизу Erythro | `/ru/services/development` + блог |
| `перенос сайта с wordpress на next.js` / `ускорение сайта израиль` | **Web Dev / CRO** | Болевой B2B | Высокий чек, нулевая локальная конкуренция | `/ru/services/development` |
| `аудит конверсии сайта` / `почему сайт не приносит заявки` | **CRO / Audit** | Болевой B2B | Прямой мост к калькулятору утечек и спринту ₪2,200 | `/ru/audit` + `/ru/blog` |

**Реальные вопросы PAA в RU-выдаче Израиля (добавить в FAQ Schema `/ru/*`):**
- *Сколько стоит ИИ автоматизация? / Где можно купить ИИ-агенты для бизнеса?*
- *Сколько в среднем берут за создание сайта?*
- *Сколько стоит аудит сайта? / Что входит в аудит сайта?*
- *Что влияет на SEO продвижение в 2026?*

---

## 6. Матрица распределения кластеров по страницам `erythro.ai` (URL Mapping)

| Страница (базовая EN) | Необходимые локали | Главный фокус (HE) | Главный фокус (EN) | Главный фокус (RU) |
| :--- | :--- | :--- | :--- | :--- |
| `/` (Главная) | `/`, `/he`, `/ru` | `חברה לבניית אתרים ואוטומציית AI בישראל` | `AI Automation, Audit & Web Dev Agency Israel` | `Веб-студия и AI-автоматизация в Израиле` |
| `/audit` | `/audit`, `/he/audit`, `/ru/audit` | `בדיקת אתר AI חינם: SEO, מהירות ונראות ב-ChatGPT (GEO)` | `Free AI Website Audit: SEO, CRO & GEO Visibility Score` | `Бесплатный AI-аудит сайта: SEO, скорость, CRO и GEO` |
| `/services/ai-automation` | `/services/ai-automation`, `/he/...`, `/ru/...` | `סוכנות אוטומציה עסקית וסוכני AI לעסקים (WhatsApp/CRM)` | `AI Automation Agency & Custom AI Agents in Israel` | `AI-автоматизация бизнеса, ИИ-агенты и боты WhatsApp в Израиле` |
| `/services/development` | `/services/development`, `/he/...`, `/ru/...` | `בניית אתרים מתקדמים לעסקים (Next.js) בעיצוב אישי` | `Next.js & Custom Web Development Company Israel` | `Разработка быстрых сайтов в Израиле (HE/RU/EN, Next.js)` |
| `/services/design-branding` | `/services/design-branding`, `/he/...`, `/ru/...` | `עיצוב אתרים ברמה גבוהה, UI/UX ומיתוג לעסקים` | `Web Design, UI/UX & Branding Agency Israel / Tel Aviv` | `Веб-дизайн, UI/UX и брендинг для бизнеса в Израиле` |
| `/services/enterprise-engineering` | `/services/enterprise-engineering`, `/he/...`, `/ru/...` | `פיתוח מערכות מורכבות, אבטחה ושדרוג אתרים לעסקים` | `Enterprise Web Engineering, Java Spring Boot & RAG Israel` | `Enterprise веб-разработка, архитектура и безопасность` |
| `/blog` *(20+ статей)* | `/blog`, `/he/blog`, `/ru/blog` | НЧ/СЧ гайды по GEO, ChatGPT visibility, CRO, миграции с WP | GEO/AI Search guides, CRO benchmarks, Next.js vs WP | Гайды по сайтам на 3 языках (RTL), AI-агентам, аудиту |

---

## 7. Приоритетный план захвата выдачи Израиля (90 дней)

```mermaid
flowchart LR
    W1["Волна 1 (Дни 1–21)<br/>Техбаза + Quick Wins"] --> W2["Волна 2 (Дни 22–60)<br/>СЧ + Блог-кластеры"]
    W2 --> W3["Волна 3 (Дни 61–90+)<br/>Локальные ВЧ + Local Pack"]

    W1_items["• Внедрить /he/ и /ru/ + hreflang<br/>• GBP (Израиль, HE+EN+RU)<br/>• Листинги: TechBehemoths, Clutch,<br/>  Manifest, AIAUTOMATIONDB, CofounderBase<br/>• Захват НЧ в RU и GEO/Audit в HE"]
    W2_items["• 6–8 pillar-статей под HE/EN GEO & AI<br/>• Перелинковка 20 статей блога -> /audit<br/>• FAQ Schema из реальных PAA Израиля<br/>• СЧ-кластеры (AI Agency, Audit, UI/UX)"]
    W3_items["• Наращивание IL-ссылок и отзывов GBP<br/>• Нишевые кейсы (рестораны, B2B, консалтинг)<br/>• Выход в ВЧ: בניית אתרים לעסקים,<br/>  создание сайтов в израиле"]

    W1 -.-> W1_items
    W2 -.-> W2_items
    W3 -.-> W3_items
```

### Топ-5 первоочередных действий с максимальным ROI
1. **Разблокировать индексацию HE и RU (P0):** без SSR-маршрутов `/he/*` и `/ru/*` + двустороннего `hreflang` и включения их в `sitemap.xml` Google физически не видит 85–90% рынка Израиля.
2. **Первыми атаковать 3 кластера с минимальной конкуренцией и максимальной маржой:**
   - **HE (GEO + AI Audit):** `קידום אתרים במנועי ai`, `קידום geo`, `בדיקת נראות ב-chatgpt`, `בדיקת אתר ai` (с явным позиционированием *SEO + AI + מהירות*, чтобы отстроиться от фишинга).
   - **EN (Niche B2B):** `ai automation agency israel`, `geo optimization agency israel`, `next.js development agency israel`, `website audit service israel`.
   - **RU (Почти пустая выдача IL):** `ai автоматизация бизнеса израиль`, `разработка сайтов тель авив`, `аудит сайта израиль`, `сайт на иврите и русском`.
3. **Забрать «быструю первую страницу» в EN через 5 каталогов:** разместить и верифицировать профили `Erythro.ai` в **TechBehemoths** (#1–3 в IL!), **Clutch**, **The Manifest**, **AIAUTOMATIONDB** (всего 9 агентств по IL), **CofounderBase** (8 агентств по IL).
4. **Завести Google Business Profile (Израиль)** на 3 языках (область обслуживания: Тель-Авив, Иерусалим, Хайфа, Нетания, Эйлат — весь Израиль), потому что **Local Pack** присутствует в выдаче по всем главным коммерческим запросам (`בניית אתרים לעסקים`, `עיצוב אתרים ומיתוג לעסקים`, `web development company israel`, `ai automation agency israel`, `создание сайтов в израиле`).
5. **Очистить семантику от 3 ловушек интента:** не пытаться ранжировать коммерческие страницы под голые `בדיקת אתר` (фишинг), `אוטומציה עסקית` (курсы) и `בניית אתרים ai` (конструкторы Wix/Gamma) — всегда добавлять коммерческие B2B-модификаторы (`לעסקים`, `סוכנות`, `פתרונות`, `ברמה גבוהה`, `SEO ו-AI`).
