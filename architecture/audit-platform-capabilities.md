# Аудит: план исправлений под платформу сайта

**Теги:** `audit`, `platforms`, `cms`, `analytics`, `payments`, `plan`
**Статус:** 2026-12-29 — проект на утверждение. Код не менялся.
**Связан с:** `audit-worker-capacity-and-quality-plan.md`, этап B («Совет проверяет платформу»). Этот документ раскрывает тот пункт.

## 1. Вывод

- Аудит сначала определяет, на чём сделан сайт, и только потом советует, как исправить.
- Правила хранятся в одной таблице «платформа × тема». Новая платформа добавляется записью в таблицу, а не условием в коде.
- Таблица сразу покрывает все платформы. Подробные шаги «куда нажать» появляются по очереди. Пока их нет, отчёт говорит, кто может это исправить, и не выдумывает меню.
- Тем же способом описываются аналитика, реклама и оплата: как подключено, кто меняет, как проверить.

## 2. Зачем

Свои советы сейчас есть только у Wix (PIT-225). Остальные получают общий текст про сервер и `<head>`.

| Заявка | Платформа | Что было не так |
|---|---|---|
| AUD-338 | base44 | не распознана; часть заголовков безопасности владелец изменить не может |
| AUD-290 | SITE123 | не распознана |
| AUD-288 | Lovable, размещён на Vercel | не распознана; заголовки здесь изменить можно |
| AUD-231 | Lovable | не распознана |
| AUD-242 | Webydo / Duda | не распознана (проверен сегодняшний сайт, во время аудита мог быть другой) |
| AUD-200, AUD-244 | Konimbo | не распознана |
| AUD-286, AUD-328 | Wix | исправлено |

Среди 35 заявок с записанными технологиями: WordPress 17, Wix 2, Shopify 1, OpenCart 1, без CMS и конструктора 14.

## 3. Что определяет аудит

Четыре независимых ответа:

| Слой | Вопрос | Пример |
|---|---|---|
| Платформа | На чём сделан сайт | Wix, WordPress, Next.js |
| Серверный язык | На чём работает серверная часть | PHP, Node.js, Python, Java, ASP.NET |
| Размещение | Где он работает | сама платформа, Vercel, хостинг |
| Защита перед сайтом | Через кого идут запросы и **чья** она | Cloudflare клиента или Cloudflare платформы |

Правила:

1. **Размещение важнее платформы.** Lovable на своём хостинге и Lovable на Vercel получают разные советы про заголовки.
2. **Cloudflare не всегда принадлежит клиенту.** У сайта на base44 (AUD-338) ответ приходит с `server: cloudflare`, но это Cloudflare самой платформы. Совет «настройте в Cloudflare» допустим только для CMS и своей разработки, и со словами «если домен в вашем аккаунте Cloudflare».
3. **Нет уверенности — ответ «не определили».** Тогда план общий и осторожный.
4. Слабый признак (одна картинка или скрипт с чужого домена) платформу не доказывает. Действующие баллы коллектора сохраняются: 4 — метка `generator`, 3 — разметка или объект платформы, 2 — свой путь или CDN.
5. Читать нужно **все** метки `generator`, а не первую: на одном сайте с WordPress первой стоит метка Elementor.

### 3.1. Признаки новых платформ

| Платформа | Признаки | Где видели |
|---|---|---|
| base44 | `media.base44.com`, `<meta name="base44-analytics">`, `base44_access_token`, заголовок `x-render-origin-server` | AUD-338 |
| SITE123 | `*.f-static.net`, `cdn-files-a.com`, `s123-cdn-network-a.com`, классы `s123-…` | AUD-290 |
| Webydo / Duda | `webydo-published-duda-sites`, `webydo-a11y.js`, `Server: domain-redirector` | AUD-242 |
| Wix, дополнительно | `x-wix-request-id`, `Server: Pepyaka` | 1 сайт |
| Lovable | явной метки нет; `$_TSR` есть у любого сайта на TanStack | AUD-288, AUD-231 |
| Konimbo | страница закрыта защитой AWS, признаки не собраны | AUD-200, AUD-244 |

Почти все признаки взяты с одного сайта. До выпуска нужны 2–3 сайта на каждую платформу. Lovable по `$_TSR` называть нельзя: пишем «React / TanStack», Lovable подтверждает клиент.

Уже распознаются платформы: WordPress, Elementor, WooCommerce, Shopify, Wix, Squarespace, Webflow, Tilda, Drupal, Joomla, Ghost, Bitrix, OpenCart, Magento, PrestaShop, Payload CMS.

### 3.2. Серверный язык

Сейчас аудит узнаёт PHP, ASP.NET и Express. Добавляем Node.js, Python и Java.

| Язык | Сильный признак: достаточно одного | Слабый признак: только вместе с другим |
|---|---|---|
| Node.js | `X-Powered-By: Express` ✓ или `Next.js`; cookie `connect.sid` ✓ | сайт на Next.js, Nuxt или Remix: он может быть и готовыми файлами без Node.js |
| Python | `Server`: `gunicorn`, `uvicorn`, `Werkzeug`, `WSGIServer`, `CPython`; поле формы `csrfmiddlewaretoken` (Django) | cookie `csrftoken` ✓ и `sessionid` ✓ вместе (Django) |
| Java | cookie `JSESSIONID` ✓; `;jsessionid=` в адресах; `Server`: `Apache-Coyote`, `Jetty`, `GlassFish`, `WildFly`, `WebLogic` | `X-Powered-By: Servlet` или `JSP` без версии |
| PHP, ASP.NET | как сейчас, плюс cookie `PHPSESSID` ✓, `ASP.NET_SessionId` | — |

Правила:

1. **Язык самой платформы не показываем.** У base44 сервер отвечает `uvicorn`, то есть работает на Python, но владельцу это ничего не даёт. На конструкторе и в магазине-сервисе язык остаётся только в данных для команды.
2. **«Не определили» здесь обычный ответ.** Cloudflare и nginx заменяют заголовок `Server`, а `X-Powered-By` часто отключают. Отчёт не пишет «сервер не на Java».
3. **Два языка сразу возможны:** сайт на Next.js, а форма уходит на Python. Показываем язык главной страницы. Язык сервера форм записываем отдельно, если он ответил сам во время аудита. Специальных запросов к нему не делаем.
4. **`Apache-Coyote` — это Tomcat, то есть Java.** Сейчас такой сервер получит метку «Apache»: код ищет любое слово `apache`.
5. **Cookie читаем из ответа сервера и сохраняем только имена.** Имена вроде `JSESSIONID` скрипту страницы обычно не видны, поэтому нужен заголовок `Set-Cookie`. Значения не записываем.
6. **Версию не угадываем.** Предупреждение об устаревшей версии, как у PHP, возможно, только если сервер сам её показал.

**Что это меняет в советах**

| Язык | Заголовки безопасности: куда направить разработчика |
|---|---|
| Node.js, Express | библиотека Helmet; она же убирает `X-Powered-By` ✓ |
| Next.js | функция `headers()` в настройках ✓ |
| Python, Django | `SecurityMiddleware`; HSTS по умолчанию выключен ✓, включать с малого срока ✓ |
| Python, другое | код приложения или веб-сервер перед ним |
| Java, Spring Security | HSTS, `X-Frame-Options` и `X-Content-Type-Options` ставятся сами ✓, CSP нужно задать ✓. Если первых трёх нет, проверить, не отключены ли они и не теряются ли по дороге |
| Java, другое | код приложения или веб-сервер перед ним |
| Не определили | нейтральный пример HTTP-заголовков, как сейчас |

## 4. Таблица возможностей

**Кто исправляет:** **В** — владелец сам, в кабинете или плагином. **Р** — разработчик. **П** — решает платформа, исправлять нечего. **?** — не знаем.

**Знак ✓** — есть подтверждение в справке платформы. Статьи Wix прочитаны целиком (список в `wix-guide.mjs`). Остальные ✓ взяты из выдержек справки в поиске 29.12.2026: перед текстом для клиента статью нужно открыть. **Без ✓ — рабочее предположение, клиенту его не показываем.**

### 4.1. Сайт и сервер

| Платформа | Заголовки безопасности | `robots.txt` | Свой код в `<head>` | `llms.txt` | Скорость сервера, кэш |
|---|---|---|---|---|---|
| **Конструкторы** | | | | | |
| Wix | П ✓, кроме Enterprise | В ✓ | В ✓ | В ✓ | В ✓ (кэш страниц) |
| base44 | П: HSTS и CSP. В ✓: встраивание в чужие страницы и функции браузера | В ✓ (свой файл) | В ✓ (`index.html`) | В ✓ | П |
| Lovable, свой хостинг | П (способа в справке не нашли) | создаётся сам ✓, правка ? | ? | ? | П |
| Lovable, другое размещение | Р ✓ | Р | Р | Р | Р ✓ |
| SITE123 | ? | ? | В ✓ (нужен свой домен) | ? | П |
| Duda / Webydo | ? | В ✓ | В ✓ | В | П |
| Tilda | ? | П ✓ (править нельзя) | В ✓ | ? | П |
| Webflow | П ✓, кроме Enterprise | В ✓ (платный тариф) | В ✓ (платный тариф) | ? | П |
| Squarespace | П | П ✓ (править нельзя; доступ ИИ-ботов — В ✓) | В (не на всех тарифах) | ? | П |
| **Магазины** | | | | | |
| Shopify | П | Р ✓ (`robots.txt.liquid`) | Р | ? | П |
| Konimbo | ? | ? | В ✓ (раздел Hybrid) | ? | П |
| WooCommerce | как WordPress | как WordPress | как WordPress | как WordPress | как WordPress |
| OpenCart | Р | Р | Р | Р | Р |
| Magento | Р ✓ | В | Р | Р | Р |
| PrestaShop | Р | В ✓ (кнопка создания файла) | Р | Р | Р |
| **CMS** | | | | | |
| WordPress, Elementor | В ✓ (плагин) или хостинг | В ✓ (плагин) | В (плагин) | В (плагин) | В (плагин кэша), дальше хостинг |
| Drupal | В ✓ (модуль Security Kit; HSTS надёжнее на сервере) | Р | В (модуль) | Р | Р |
| Joomla | В ✓ (встроенный плагин, с версии 4.0) | Р | В | Р | Р |
| Bitrix | Р | В | Р | Р | Р |
| Ghost | ? | Р ✓ (через тему) | В ✓ (Code injection) | ? | П или Р, по размещению |
| **Своя разработка** | | | | | |
| Next.js | Р ✓ | Р | Р | Р | Р |
| React, Vue, HTML | Р (на размещении) | Р | Р | Р | Р |
| Laravel, PHP, ASP.NET | Р | Р | Р | Р | Р |
| Node.js (Express и другие) | Р ✓ | Р | Р | Р | Р |
| Python (Django, Flask, FastAPI) | Р ✓ | Р | Р | Р | Р |
| Java (Spring, Tomcat) | Р ✓ | Р | Р | Р | Р |
| **Не определили** | ? | ? | ? | ? | ? |

### 4.2. Формы и поиск

| Платформа | Защита форм от спама | Заголовки и описания страниц | Карта сайта |
|---|---|---|---|
| Wix | В ✓ | В ✓ | создаётся сама ✓ |
| base44 | ? | В ✓ | ? |
| Lovable | ? | В | есть не всегда ✓ |
| SITE123 | ? | В | ? |
| Duda / Webydo | ? | В | создаётся сама ✓ |
| Tilda | ? | В | ? |
| Webflow | ? | В | В ✓ |
| Squarespace | ? | В | ? |
| Shopify | ? | В | создаётся сама |
| Konimbo | ? | ? | ? |
| WordPress, WooCommerce | В (плагин) | В (плагин) | создаётся сама или плагином |
| OpenCart | В ✓ (модуль) | В | В (модуль) |
| Magento, PrestaShop, Drupal, Joomla, Bitrix | В (модуль) | В | В (модуль) |
| Ghost | П | В | создаётся сама |
| Своя разработка | Р | Р | Р |

Тексты, фотографии, цены и кнопка WhatsApp доступны владельцу на любом конструкторе и CMS. Здесь различается только место в меню.

### 4.3. Аналитика и реклама

| Платформа | GA4 и Tag Manager | Meta Pixel | Google Ads | Search Console | Частая ошибка |
|---|---|---|---|---|---|
| Wix | раздел Marketing Integrations ✓ | там же, с серверной отправкой ✓ | Event Manager ✓ | мастер SEO ✓ | Google Tag вместе с Tag Manager: двойной счёт ✓ |
| base44 | код в `index.html` ✓ | код или подключённый рекламный кабинет ✓ | код платформы ✓ | ? | два кода Google Ads сразу ✓; свой код не ждёт согласия на cookie ✓ |
| Lovable | ? | ? | ? | подключение по метке ✓ | — |
| SITE123 | плагин ✓ | плагин ✓ | свой код | плагин ✓ | код работает только на своём домене ✓ |
| Duda / Webydo | поле для кода ✓ | через Tag Manager ✓ | поле для кода ✓ | ? | после настройки сайт не опубликован заново ✓ |
| Tilda | раздел «Аналитика» ✓, там же Яндекс Метрика ✓ | код в HEAD или Tag Manager | Tag Manager | ? | — |
| Webflow | Integrations или код ✓ | код в HEAD | код в HEAD | есть статья, не прочитана | GA4 в двух местах ✓ |
| Squarespace | ? | ? | ? | раздел Analytics ✓ или DNS ✓ | — |
| Shopify | канал Google & YouTube ✓ | канал Facebook & Instagram ✓ | канал Google & YouTube | ? | старый пиксель остался в теме ✓ |
| Konimbo | через поддержку ✓ (статья старая) | раздел Hybrid ✓ | Tag Manager ✓ | ? | свой код GA4 теряет покупки: оплата на другом домене ✓ |
| WooCommerce | плагин | Meta for WooCommerce ✓ | Google for WooCommerce ✓ | плагин | пиксель и в плагине, и в коде |
| WordPress | плагин или Tag Manager | плагин или Tag Manager | Tag Manager | плагин или метка | то же |
| OpenCart, Magento, PrestaShop, Drupal, Joomla, Bitrix | модуль или код | модуль или код | Tag Manager или код | метка или DNS | то же |
| Ghost | Code injection ✓ | Code injection ✓ | Code injection ✓ | метка или DNS | — |
| Своя разработка | код или Tag Manager | код или Tag Manager | код или Tag Manager | метка или DNS ✓ | счётчик загружается до согласия на cookie |

## 5. Как описываем найденный сервис

Для каждого сервиса аудит сохраняет: название, способ подключения (раздел платформы, плагин, Tag Manager, код), сколько раз найден, состояние.

| Состояние | Что пишем клиенту |
|---|---|
| Работает: видели отправку данных | «Google Analytics работает» |
| Установлен, отправку не увидели | «Установлен. Возможно, ждёт согласия на cookie» |
| Не нашли | «Не нашли». Не пишем «у вас нет» |
| Устарел или стоит дважды | «Старый счётчик» или «Счётчик стоит дважды» |

- **GA4.** Нужен код `G-…`. Сейчас достаточно адреса `gtag/js`, поэтому сайт с одним Google Ads или старым кодом `UA-…` получает «GA4 есть».
- **Google Ads.** Искать `AW-…`. Сегодня код стоит на двух проверенных сайтах, отчёт о нём молчит.
- **Search Console.** Снаружи видна только метка `google-site-verification`. Подтвердить сайт можно и через DNS, файл, Analytics или Tag Manager, поэтому без метки пишем: «Снаружи не видно, проверьте в кабинете».
- **Встроенная аналитика.** У base44 и Lovable есть своя. Совет: «добавьте GA4 к встроенной», а не «аналитики нет».
- **Shopify.** Пиксели могут работать отдельно от страницы. Проверить на живом магазине, прежде чем писать «не нашли».
- Добавить в распознавание: Google Ads, Search Console, TikTok, Umami. Уже есть: GA4, Tag Manager, Meta Pixel, Яндекс Метрика, Clarity, Hotjar.

## 6. Оплата и её защита (третий этап)

**Что видно снаружи:** платёжная система; где вводят карту; какие чужие скрипты стоят на странице оплаты.

| Где вводят карту | Риск | Что советуем |
|---|---|---|
| На странице платёжной системы | ниже | проверить, что переход ведёт на её настоящий домен |
| В окне платёжной системы на сайте | средний | убрать лишние скрипты со страницы оплаты |
| В форме самого сайта | самый высокий | перейти на один из первых двух способов |

**Чего снаружи не видно:** включён ли 3-D Secure для всех платежей, проверяет ли сайт подлинность уведомлений об оплате, где хранятся ключи. Пишем «не проверено» и задаём вопрос владельцу.

| Платформа | Что известно об оплате |
|---|---|
| Shopify | страницу оплаты держит платформа |
| base44 | Stripe ✓, на тарифе Builder и выше |
| Magento | с версии 2.4.7 на страницах оплаты строгий CSP включён сразу ✓ |
| WooCommerce | плагин платёжной системы; на двух наших сайтах — плагин Meshulam |
| Konimbo | покупка проходит через несколько доменов ✓ (статья старая) |
| Остальные | не изучено |

- **Скрипты касаются и тех, у кого карту вводят не на сайте.** По разборам стандарта PCI DSS продавец должен подтвердить, что сайт защищён от атак через скрипты. Здесь пригодится готовая проверка вредоносных скриптов. Саму страницу стандарта (FAQ 1588) не читали.
- Слов «оплата защищена» и «соответствует PCI DSS» в отчёте быть не должно.
- Пробные платежи и попытки обойти защиту — только с письменного согласия владельца.
- Сейчас аудит страницы `cart` и `checkout` пропускает. Менять это — отдельное решение.

## 7. Как из этого получается план

1. Проверка находит проблему. Название и объяснение общие для всех.
2. Таблица отвечает, кто может исправить.
3. Клиент видит один из четырёх вариантов:

| Ответ | Что в плане |
|---|---|
| В | шаги для его платформы; если шагов ещё нет — «это меняется в кабинете [платформа]», без названий меню |
| Р | задача для разработчика, с примером кода |
| П | «этим управляет [платформа]», вне списка задач; если есть полезная замена — она |
| ? | общий совет и вопрос клиенту о платформе |

**Пример: нет заголовков безопасности**

| Сайт | Что получит клиент |
|---|---|
| Wix | «Этим управляет Wix». Вместо них: включить вход с кодом, проверить доступы |
| base44 | Два заголовка может настроить владелец, остальными управляет платформа |
| WordPress | Поставить плагин или попросить хостинг |
| Next.js | Задача разработчику с примером кода |

Отчёт, экран результата, страница заказа, письма и КП берут один и тот же ответ. Сейчас письма советуют HSTS и CSP всем, и владельцу Wix тоже.

## 8. Где это будет в коде

| Что | Где |
|---|---|
| Распознавание платформы, языка, размещения и защиты | `AuditCollector.java`: `platformRules`, `pickPlatform`, `mergeDetectedTechnologies`, список `technology_headers`, имена из `Set-Cookie` |
| Таблица | новый файл `QA_Auditor/scripts/platforms/capabilities.json`, у каждой записи поле `source` со ссылкой на справку |
| Шаги по платформам | `QA_Auditor/scripts/platforms/<платформа>.mjs`; `wix-guide.mjs` переезжает сюда первым, тексты не меняются |
| Выбор совета | `fix-guide.mjs`, `guideText`: вместо `isWix` — запрос к таблице |
| Отчёт | `render-v2-reports.mjs`: 17 строк с `onWix` |
| Передача на сайт | `pickSiteFacts` в `runQaAuditor.js`: к фактам добавляются платформа, язык сервера, размещение и готовые ответы |
| Экран, заказ, письма | `auditSiteFacts.ts`, `fixPlanWix.ts`, `heroAlerts.ts`, `order/[slug]/page.tsx`, `startReplyCopy.ts`, `auditNurtureCopy.ts` |

- **Копии таблицы на сайте не будет.** Сайт и воркер выкладываются отдельно, и две копии разойдутся. Воркер решает сам и передаёт готовый ответ.
- **Запись без `source` для клиента равна «?».** Это проверяет тест, а не память.
- **Старые отчёты** платформы в фактах не имеют и показываются как сейчас.

### Исправить вместе с распознаванием

- base44 отвечает «страница есть» на любой адрес. Страница «О нас» засчитывается, даже если её нет. Нужна проверка заведомо несуществующего адреса.
- SITE123: скрытое поле сообщения принимается за ловушку для ботов, и форма считается защищённой.
- Предупреждение об устаревшем PHP: списки в `auditProOffer.ts` и в отчёте разные, на сайте нет OpenCart, Magento и PrestaShop.

### Время аудита

Сейчас Free идёт около 2 минут, Pro — 5,5–6 минут (AUD-335). Этап 1 не должен это заметно изменить.

| Что добавляем | Откуда данные | Новых запросов |
|---|---|---|
| Платформа, язык сервера, размещение, защита | уже открытая страница и уже полученный ответ сервера | 0 |
| Аналитика и реклама | код страницы и запросы браузера, которые аудит уже слушает | 0 |
| Кто исправляет и какие шаги | файл с таблицей и готовые тексты, без ИИ-модели | 0 |
| Проверка несуществующего адреса | один короткий запрос, только если найдена страница «О нас» | 1 |
| Оплата (этап 3) | открыть страницу оплаты; только Pro и только магазины | 1–2 страницы |

Правила:

1. Отдельных пауз ради новых проверок нет. Счётчик не успел отправить данные — пишем «установлен, отправку не увидели», а не ждём.
2. Проверка несуществующего адреса ограничена 5 секундами и идёт одновременно с другими запросами. Нет ответа — «не проверено».
3. **Предел для этапа 1: не больше 3 секунд к Free и Pro**, без учёта пункта 2, если сайт не отвечает. Замер до и после на одном и том же сайте, по три прогона. Больше предела — этап не выпускаем.
4. Для оплаты предел утверждается отдельно, после пробы.

### Одновременные запросы

Сейчас `AuditCollector.java` всё делает по очереди: страницы → сервер → AI-файлы → обход → PageSpeed → поиск Google. Параллельно идут только запросы поиска, и то не при любом тарифе.

| Что | Сейчас | Как сделать | Польза |
|---|---|---|---|
| PageSpeed | после обхода страниц: мобильный, пауза 5 секунд, компьютер; до 60 секунд на попытку, до 3 попыток | запустить в фоне перед работой браузера, забрать результат в конце. Внутри порядок и пауза прежние | самая большая |
| `llms.txt`, MCP, заголовки, «О нас» | по очереди | одновременно | небольшая; заметна на медленных сайтах |
| `robots.txt` | читается дважды | один раз | один запрос меньше |
| Проверка несуществующего адреса | новая | вместе с AI-файлами | не добавляет времени, если сайт отвечает |

Что остаётся по очереди:

- **Скорость ответа сервера (TTFB).** Меряем первой и отдельно, иначе остальные запросы её испортят.
- **Страницы в браузере.** Playwright для Java нельзя вызывать из нескольких потоков, а у сервера 2 ядра. Вторая вкладка исказит замеры и займёт память.
- **Поиск Google.** Ему нужны данные обхода. При ограничении на AI Overview запросы идут по одному намеренно.

Правила:

1. К сайту клиента — не больше 3 запросов сразу. Иначе защита примет аудит за атаку.
2. Сбой одного запроса не ломает остальные и даёт «не проверено».
3. PageSpeed открывает сайт с серверов Google. На слабом хостинге он может совпасть с нашим браузером, поэтому баллы скорости сравниваем до и после. Разница больше обычного разброса — возвращаем порядок.
4. Выпускается отдельно и до этапа 1, чтобы было видно, что именно изменило время и баллы.

## 9. Этапы

| Этап | Что входит | Готово, когда |
|---|---|---|
| 0 | Одновременные запросы: PageSpeed в фоне, AI-файлы вместе, `robots.txt` один раз | аудит быстрее на том же сайте (по три прогона); баллы в пределах обычного разброса |
| 1 | Распознавание платформы, языка сервера, размещения и защиты; таблица для всех платформ; перенос Wix; аналитика и реклама; исправления из раздела 8 | сайты из раздела 2 определяются верно, кроме Konimbo; Lovable показывается как React / TanStack; Node.js, Python и Java находятся на тестовых ответах сервера; отчёт Wix не изменился; ни одна запись без источника не попала клиенту; время аудита в пределах раздела 8 |
| 2 | Шаги WordPress, WooCommerce, Elementor и своей разработки | у каждой темы есть шаги на RU / EN / HE со ссылкой на справку |
| 3 | Оплата: система, место ввода карты, скрипты; блок в Pro для магазинов | проверено на 5 магазинах |
| 4 | Шаги base44 и Lovable, затем Shopify, SITE123, Duda, OpenCart, Konimbo | как в этапе 2 |
| 5 | Шаги Tilda, Webflow, Squarespace, Drupal, Joomla, Bitrix, Magento, PrestaShop, Ghost | по мере появления таких клиентов |

**Проверка этапа 1.** Сохранённые страницы и заголовки: 1–3 сайта на платформу и два ложных случая (обычный сайт с картинкой с Wix; сайт на TanStack не из Lovable). Для языков сервера: ответы Express, Django, `uvicorn`, Tomcat и Jetty, обычный Apache без Java и base44, где Python клиенту не показывается. Тестов на распознавание платформы сейчас нет. Набор общий с этапом B плана качества.

**Выпуск этапа 1:** лаборатория и воркер вместе, затем сайт. Сначала один прогон без писем клиенту.

## 10. Решения пользователя

1. **Балл безопасности.** Если просто не считать заголовки, которыми управляет платформа, сайт на Wix может вместо 72 получить 100, и это неправда. Предложение: на этапе 1 формулу не менять, рядом с баллом писать «часть зависит от платформы». Новую формулу посчитать на контрольном наборе и утвердить отдельно.
2. **Файлы в советах для разработчика.** Можно ли писать «обычно это настраивается в `next.config`»? Предложение: да, со словом «обычно». Это общий совет о технологии, а не утверждение о файлах клиента (PIT-141).
3. **Вопрос клиенту о платформе.** Предложение: на бесплатном аудите не спрашивать; перед платным планом команда подтверждает платформу.
4. **Порядок этапов 2–5.** Предложение: как в таблице, потому что WordPress — половина заявок с известными технологиями.

## 11. Чего не проверили

- Справка base44, Lovable, Duda, Shopify и других открыта только в выдержках поиска. Страницы целиком не читали.
- Konimbo: сайты закрыты защитой, статьи справки противоречат друг другу и старые.
- Не нашли официальных ответов: заголовки безопасности у SITE123, Duda, Tilda, Squarespace, Ghost; аналитика у Lovable и Squarespace.
- Python и Java на сайтах клиентов ещё не встречались, кроме самой платформы base44. Имена серверов в разделе 3.2 без ✓ взяты по памяти: проверить на настоящих ответах.
- Два сайта из 14 без CMS не открылись.
- Тесты и полный аудит не запускались.

## 12. Источники

- **Wix:** [Marketing Integrations](https://support.wix.com/en/article/about-marketing-integrations), [Tag Manager](https://support.wix.com/en/article/connecting-your-google-tag-manager-account-to-your-wix-site), [Event Manager](https://support.wix.com/en/article/using-wix-event-manager); остальные статьи — в `wix-guide.mjs`
- **base44:** [безопасность](https://docs.base44.com/Setting-up-your-app/security-overview), [заголовки](https://docs.base44.com/api-reference/update-security-headers), [SEO](https://docs.base44.com/Performance-and-SEO/SEO-and-search-visibility), [cookie и согласие](https://docs.base44.com/documentation/performance-and-seo/cookies-and-consent), [Google Ads](https://docs.base44.com/api-reference/get-google-ads-tracking-script)
- **Lovable:** [хостинг](https://docs.lovable.dev/features/hosting), [другое размещение](https://docs.lovable.dev/tips-tricks/external-deployment-hosting), [SEO](https://docs.lovable.dev/tips-tricks/seo-geo), [Search Console](https://docs.lovable.dev/integrations/google-search-console)
- **SITE123:** [плагины и свой код](https://site123.com/support/7168957-add-plugins-and-custom-code), [Meta Pixel](https://site123.com/support/8072872-add-the-facebook-pixel-plugin)
- **Duda:** [настройки сайта](https://support.duda.co/hc/en-us/articles/26519963676695-Site-Settings)
- **Tilda:** [robots.txt](https://tilda.cc/ru/answers/a/robots-edit/), [код в HEAD](https://tilda.cc/ru/answers/a/html-in-head/), [аналитика](https://tilda.cc/ru/answers/a/metrika-analytics/)
- **Webflow:** [заголовки](https://help.webflow.com/hc/en-us/articles/33961369170963-Custom-security-headers), [robots.txt](https://help.webflow.com/hc/en-us/articles/41954080897683-Set-robots-txt-rules), [свой код](https://help.webflow.com/hc/en-us/articles/33961357265299-Custom-code-in-head-and-body-tags), [GA4](https://help.webflow.com/hc/en-us/articles/33961293143059-How-do-I-connect-my-Webflow-site-to-Google-Analytics)
- **Squarespace:** [Search Console](https://support.squarespace.com/hc/en-us/articles/205813918-Verify-your-site-with-Google-Search-Console), [robots.txt и сообщения Google](https://support.squarespace.com/hc/en-us/articles/206543207-Understanding-Google-SEO-emails-and-console-errors), [ИИ-боты](https://support.squarespace.com/hc/en-us/articles/360022347072-Request-that-AI-models-exclude-your-site)
- **Shopify:** [robots.txt](https://shopify.dev/docs/storefronts/themes/seo/robots-txt.md), [Meta Pixel](https://help.shopify.com/en/manual/promoting-marketing/analyze-marketing/meta-pixel), [GA4](https://help.shopify.com/en/manual/reports-and-analytics/google-analytics/google-analytics-setup)
- **Konimbo:** [Hybrid](https://konimbo.co.il/pages/25820-konimbohybrid), [Tag Manager](https://konimbo.co.il/pages/29467-gtm)
- **WordPress, WooCommerce:** [фильтр robots.txt](https://developer.wordpress.org/reference/hooks/robots_txt/), [плагин с заголовками (пример)](https://wordpress.org/plugins/hide-my-wp/), [Meta](https://woocommerce.com/document/facebook-for-woocommerce/), [Google](https://woocommerce.com/document/google-for-woocommerce/get-started/setup-and-configuration/)
- **Другие CMS:** [Joomla](https://docs.joomla.org/J4.x:Http_Header_Management), [Drupal Security Kit](https://www.drupal.org/project/seckit), [Magento CSP](https://developer.adobe.com/commerce/php/development/security/content-security-policies), [PrestaShop](https://docs.prestashop-project.org/v.9-documentation/user-guide/configuring-shop/shop-parameters/traffic/seo-and-urls), [Ghost robots.txt](https://ghost.org/help/modifying-robots-txt/), [Ghost Code injection](https://ghost.org/changelog/code-injection.md), [OpenCart, модули защиты форм](https://www.opencart.com/index.php?route=marketplace%2Fextension&filter_search=recaptcha)
- **Next.js:** [headers](https://nextjs.org/docs/app/api-reference/config/next-config-js/headers), [CSP](https://nextjs.org/docs/app/guides/content-security-policy)
- **Серверные языки:** [Express, безопасность](https://expressjs.com/en/advanced/best-practice-security/), [Express, cookie сессии](https://expressjs.com/en/resources/middleware/session/), [Django, настройки](https://docs.djangoproject.com/en/4.2/ref/settings/), [Tomcat, cookie](https://tomcat.apache.org/tomcat-9.0-doc/config/context.html), [Spring Security, заголовки](https://docs.spring.io/spring-security/reference/features/exploits/headers.html), [OWASP, распознавание](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/08-Fingerprint_Web_Application_Framework), [OWASP, имена cookie](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- **Google:** [подтверждение сайта](https://support.google.com/webmasters/answer/9008080?hl=en)
- **Оплата:** [PCI SSC, FAQ 1588](https://www.pcisecuritystandards.org/faqs/1588/), [пояснение PCI SSC](https://blog.pcisecuritystandards.org/faq-clarifies-new-saq-a-eligibility-criteria-for-e-commerce-merchants)
