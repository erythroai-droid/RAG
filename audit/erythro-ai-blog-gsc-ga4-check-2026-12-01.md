---
title: "Проверка индексации и трекинга блога erythro.ai/blog в GSC и GA4"
date: 2026-12-01
tags:
  - seo
  - gsc
  - ga4
  - erythro-ai
  - blog
  - audit
---

# Проверка страниц `https://erythro.ai/blog` в GSC и GA4 (2026-12-01)

## Резюме

**Нет, не все страницы блога попали в GSC и GA4.**

На сайте сейчас доступно **30 HTML-страниц блога**: главная `/blog`, **25 статей** и 4 страницы пагинации (`/blog/page/2`–`/blog/page/5`). Технически все 30 страниц отдают `HTTP 200`, `robots: index, follow`, корректный self-`canonical` и содержат скрипт инициализации `G-F3BTVWGDRS`.

| Проверка | Покрытие | Детали |
|---|---|---|
| Живые HTML-страницы `/blog` | **30 / 30** | 1 листинг + 25 статей + 4 пагинации (`/blog/page/6` → `404`) |
| `https://erythro.ai/sitemap.xml` | **27 / 30** | Нет 2 свежих статей от `2026-11-30` и `/blog/page/5` |
| **GSC — проиндексировано (URL Inspection)** | **15 / 30 (50%)** | 12 статей + `/blog`, `/blog/page/2`, `/blog/page/4` |
| **GSC — не проиндексировано** | **15 / 30 (50%)** | 4 × `Discovered - currently not indexed`, 11 × `URL is unknown to Google` |
| **GSC — есть показы в поиске (Search Analytics)** | **9 / 30 (30%)** | 15 показов, 0 кликов (данные по `2026-11-28`) |
| **GA4 — есть просмотры (`properties/543568002`)** | **4 / 30 (13%)** | `/blog` (5 PV) + 3 статьи (по 1 PV); всего 8 PV (25 и 28 ноября) |
| **GA4 — код `G-F3BTVWGDRS` в HTML** | **30 / 30 (100%)** | Но для органики `gtag.js` отложен до согласия в cookie-баннере |

---

## 1. Сводная таблица по всем 30 страницам блога

| # | Path | Дата публ. | Sitemap | GSC Inspection | Last Crawl (UTC) | GSC Показы | GA4 PV |
|---|---|---:|:---:|---|---|---:|---:|
| 1 | `/blog` | — | ✅ | ✅ Submitted and indexed | `2026-11-30 14:58` | 3 | 5 |
| 2 | `/blog/page/2` | — | ✅ | ✅ Submitted and indexed | `2026-11-25 11:41` | 0 | 0 |
| 3 | `/blog/page/3` | — | ✅ | ❌ URL is unknown to Google | — | 0 | 0 |
| 4 | `/blog/page/4` | — | ✅ | ✅ Submitted and indexed | `2026-11-29 15:02` | 0 | 0 |
| 5 | `/blog/page/5` | — | ❌ | ❌ URL is unknown to Google | — | 0 | 0 |
| 6 | `/blog/nextjs-development-agency-israel-vip-dar-ora-60a` | `2026-11-30` | ❌ | ❌ URL is unknown to Google | — | 0 | 0 |
| 7 | `/blog/web-design-agency-israel-top-3-awwwards` | `2026-11-30` | ❌ | ❌ URL is unknown to Google | — | 0 | 0 |
| 8 | `/blog/nextjs-development-agency-israel-montblanc-react-storefront` | `2026-11-29` | ✅ | ✅ Submitted and indexed | `2026-11-30 13:43` | 0 | 0 |
| 9 | `/blog/15-years-300-projects-6-things-i-no-longer-do` | `2026-11-27` | ✅ | ✅ Submitted and indexed | `2026-11-27 19:12` | 0 | 1 |
| 10 | `/blog/polpharma-biologics-page-transitions-scroll-scenes-breakdown` | `2026-11-26` | ✅ | ✅ Submitted and indexed | `2026-11-27 17:56` | 3 | 0 |
| 11 | `/blog/psb-consulting-demo-site-from-first-screen-to-request` | `2026-11-25` | ✅ | ⚠️ Discovered - currently not indexed | — | 0 | 1 |
| 12 | `/blog/then-and-now-the-psb-consulting-site-from-a-behance-archive-and-how-the` | `2026-11-24` | ✅ | ⚠️ Discovered - currently not indexed | — | 0 | 0 |
| 13 | `/blog/erythro-ai-case-study-origin-coffee-a-landing-page-where-the-story-from` | `2026-11-23` | ✅ | ❌ URL is unknown to Google | — | 0 | 1 |
| 14 | `/blog/free-ai-website-audit-what-holds-growth-back-and-what-to-fix-first` | `2026-11-23` | ✅ | ❌ URL is unknown to Google | — | 0 | 0 |
| 15 | `/blog/modern-web-guidance-chrome-teaches-ai-coding-agents-to-stop-writing-lega` | `2026-11-21` | ✅ | ❌ URL is unknown to Google | — | 0 | 0 |
| 16 | `/blog/the-transition-that-sells-a-portfolio-how-bulletproof-turns-a-project-ca` | `2026-11-19` | ✅ | ❌ URL is unknown to Google | — | 0 | 0 |
| 17 | `/blog/then-and-now-the-la-scala-restaurant-website-classic-layout-and-modern-n` | `2026-11-17` | ✅ | ✅ Submitted and indexed | `2026-11-29 16:17` | 1 | 0 |
| 18 | `/blog/how-auge-experience-builds-page-transitions-and-the-price-paid-in-speed` | `2026-11-17` | ✅ | ❌ URL is unknown to Google | — | 0 | 0 |
| 19 | `/blog/15-years-in-web-300-projects-7-questions-i-ask-before-work-begins` | `2026-11-17` | ✅ | ⚠️ Discovered - currently not indexed | — | 0 | 0 |
| 20 | `/blog/cyera-ai-guardian-webgl-without-three-js-why-laboratory-pagespeed-does-n` | `2026-11-17` | ✅ | ✅ Submitted and indexed | `2026-11-26 10:34` | 2 | 0 |
| 21 | `/blog/a-premium-interactive-website-for-your-brand` | `2026-11-17` | ✅ | ❌ URL is unknown to Google | — | 0 | 0 |
| 22 | `/blog/erythro-ai-case-study-an-ai-consultant-that-never-makes-up-prices` | `2026-11-17` | ✅ | ✅ Submitted and indexed | `2026-11-29 19:04` | 0 | 0 |
| 23 | `/blog/top-3-designs-of-the-week-coffee-storytelling-a-logo-mask-and-scroll-dri` | `2026-11-17` | ✅ | ✅ Submitted and indexed | `2026-11-27 03:10` | 2 | 0 |
| 24 | `/blog/ember-an-immersive-3d-website-for-a-steakhouse` | `2026-11-17` | ✅ | ⚠️ Discovered - currently not indexed | — | 0 | 0 |
| 25 | `/blog/free-ai-website-audit-5-scales-and-a-score-from-0-to-100` | `2026-11-10` | ✅ | ✅ Submitted and indexed | `2026-11-29 08:35` | 1 | 0 |
| 26 | `/blog/awwwards-anatomy-delivering-120-fps-cinematic-transitions-without-compro` | `2026-11-10` | ✅ | ✅ Submitted and indexed | `2026-11-27 01:08` | 1 | 0 |
| 27 | `/blog/15-years-in-web-development-what-300-projects-taught-me` | `2026-11-10` | ✅ | ✅ Submitted and indexed | `2026-11-25 18:41` | 1 | 0 |
| 28 | `/blog/agrumea-farm-hybrid-packaging-visualization-analysis` | `2026-11-10` | ✅ | ✅ Submitted and indexed | `2026-11-27 06:17` | 1 | 0 |
| 29 | `/blog/where-could-your-website-be-losing-revenue` | `2026-11-10` | ✅ | ✅ Submitted and indexed | `2026-11-25 20:18` | 0 | 0 |
| 30 | `/blog/top-3-designs-of-the-week-how-animations-are-built-on-awwwards-winning-s` | `2026-11-10` | ✅ | ❌ URL is unknown to Google | — | 0 | 0 |

---

## 2. Найденные проблемы и причины

### Проблема 1: `sitemap.xml` не содержит 3 новые страницы блога
- В `https://erythro.ai/sitemap.xml` сейчас 58 URL (из них 27 относятся к блогу), последний раз GSC скачал его `2026-11-30T11:02:44Z`.
- В RSS (`/blog/rss.xml`) и на самом сайте уже есть 2 новые статьи от `2026-11-30T23:38:21Z` и страница `/blog/page/5`:
  - `https://erythro.ai/blog/nextjs-development-agency-israel-vip-dar-ora-60a`
  - `https://erythro.ai/blog/web-design-agency-israel-top-3-awwwards`
  - `https://erythro.ai/blog/page/5`
- Заголовки `sitemap.xml`: `Cache-Control: public, s-maxage=3600, stale-while-revalidate=86400`, `x-vercel-cache: HIT`, `last-modified: Mon, 30 Nov 2026 23:44:06 GMT`. Несмотря на генерацию после публикации статей, новые URL не попали в `sitemap.xml` — вероятно, из-за кэша данных (ISR / fetch cache) при генерации `sitemap.ts` или отсутствия `revalidatePath('/sitemap.xml')` при публикации поста.

### Проблема 2: 15 из 30 страниц блога не проиндексированы в Google
- Технических блокеров на страницах нет (`robots.txt` разрешает `/`, мета-тег `index, follow`, `canonical` указывает на сам URL, `HTTP 200`).
- **4 статьи** имеют статус `Discovered - currently not indexed` (Google знает URL, но ещё не выделял краулинговый слот).
- **11 страниц** (9 статей + `/blog/page/3` и `/blog/page/5`) имеют статус `URL is unknown to Google`, причём 7 статей и `/blog/page/3` уже присутствуют в `sitemap.xml` с `2026-11-10`–`2026-11-23`.

### Проблема 3: В GA4 попали только 4 из 30 страниц блога (и почему)
- Поток данных GA4 (`properties/543568002`, `G-F3BTVWGDRS`) настроен корректно, код присутствует на всех 30 страницах.
- Причины отсутствия 26 страниц в отчётах GA4:
  1. **Нет визитов**: GA4 регистрирует URL только при реальном просмотре страницы пользователем (органических кликов на блог из Google пока `0`).
  2. **Отложенная загрузка `gtag.js` на органическом трафике**: в `<script id="google-tag-bootstrap">` для страниц блога (без `utm_*`, `gclid`, `fbclid`) выставляется `window.__ERYTHRO_ANALYTICS_DEFERRED__ = true` и `analytics_storage: 'denied'`. Сам `gtag.js` не подгружается, пока пользователь не нажмёт «Accept» в cookie-баннере. Из-за этого органические визиты без клика «Accept» не отправляют даже анонимные (cookieless) пинги Consent Mode v2.
- Дополнительно в GA4 замечен «мусорный» трафик прошлых периодов с `localhost`, `172.24.80.1` и `*.vercel.app` (сейчас в скрипте уже стоит защита `prod = host === 'erythro.ai' || host.slice(-11) === '.erythro.ai'`, но исторические данные остались).

---

## 3. Рекомендуемые действия

1. **Проверить и обновить `sitemap.xml`**:
   - Убедиться, что при публикации новой статьи сбрасывается кэш `sitemap.xml` (`revalidatePath('/sitemap.xml')` / `revalidateTag`) и туда попадают все 25 статей + `/blog/page/5`.
   - После обновления `sitemap.xml` повторно отправить его в GSC.
2. **Ускорить индексацию 13 неиндексированных статей в GSC**:
   - Отправить через **GSC → URL Inspection → Request Indexing** приоритетные статьи (в первую очередь свежие SEO-статьи под Израиль `nextjs-development-agency-israel-vip-dar-ora-60a`, `web-design-agency-israel-top-3-awwwards`, кейсы и статьи от 10–25 ноября).
   - Усилить внутреннюю перелинковку: добавить ссылки на неиндексированные статьи с проиндексированных страниц (главная, `/services/*`, `/portfolio/*`, соседние статьи через блок «Related posts»).
   - Проверить целесообразность наличия `/blog/page/2..5` в `sitemap.xml` (обычно страницы пагинации в sitemap не добавляют, чтобы не расходовать краулинговый бюджет, оставляя их доступными через `<a href>`).
3. **Проверить политику GA4 Consent Mode для блога**:
   - Если важно видеть реальную посещаемость органических статей без нарушения GDPR/приватности, рассмотреть загрузку `gtag.js` в режиме Advanced Consent Mode (`analytics_storage: 'denied'` по умолчанию — без установки cookies, с cookieless-пингами) вместо полной блокировки загрузки скрипта до клика «Accept».
