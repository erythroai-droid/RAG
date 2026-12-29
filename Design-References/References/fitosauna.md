---
title: "Fitosauna"
slug: "fitosauna"
type: website
source: "https://fitosauna.com/"
date: 2026-12-29
tags: ["light-mode", "quiet-luxury", "wellness", "d2c", "ecommerce", "editorial", "nordic-minimal", "warm-cream", "espresso-brown", "amber-accent", "hairline-ui", "sharp-geometry", "wordpress", "woocommerce"]
stack: ["wordpress", "woocommerce", "custom-theme", "swiper", "fancybox", "css-custom-properties"]
mood: "Nordic quiet-luxury wellness D2C: warm sunlit cream parchment #FCF6EC, roasted cedar espresso #27221A, honey amber #D2942D accents, architectural 0px hairline buttons paired with detached circular arrow triggers, and tactile botanical photography"
preview: "Assets/fitosauna/desktop.jpg"
---

# 🪵 Референс: Fitosauna

> **Vibe & Mood:** Органический скандинавский Quiet-Luxury D2C (домашние фитосауны ручной работы из термоосины, Латвия). Теплая пергаментная база (`#FCF6EC`) и овсяная подложка (`#F3EDE2`), глубокий кофейно-кедровый текст (`#27221A`), медово-янтарный акцент (`#D2942D`), строгие архитектурные прямоугольники с волосяной рамкой `1px` в паре с отдельными круглыми кнопками-стрелками и солнечная ботаническая фотография с мягкими тенями листвы.  
> **Источник:** [https://fitosauna.com/](https://fitosauna.com/)  
> **Связи базы знаний:** [[foundations-colors|Цвета и Темы]] · [[foundations-typography|Типографика]] · [[foundations-geometry|Сетки и Отступы]] · [[foundations-animations|Анимации и Микровзаимодействия]]

---

## 📸 1. Визуальный слой (Visual Preview)

### Десктопная версия: Главы интерфейса (Desktop Chapters, 1440px)

#### 01. Hero & Architectural Header (`Relieve stress at home`)
Полноэкранный фотографический Hero с мягкими косыми тенями листвы на теплой штукатурной стене и кедровой бочкой в центре композиции. Вверху — сегментированная `1px`-шапка (`[ = MENU | EN ]`), логотип-слово по центру и иконки WhatsApp + корзины справа. Слева — крупный заголовок с плотным трекингом и фирменная пара CTA (`[ CHOOSE RELAXATION ]` + круглая кнопка `( -> )`). В правом нижнем углу — плашка шоурила `DISCOVER OUR SHOWREEL'26` с кнопкой Play.
![[Assets/fitosauna/01-hero.jpg]]

---

#### 02. Editorial Story Statement (`Fitosauna is here to make stress relief possible`)
Полноширинная кинематографичная фото-перебивка с мягким теплым скрамом и центрированной редакционной типографикой, в которую встроен фирменный четырехлепестковый янтарный знак (`#D2942D`).
![[Assets/fitosauna/02-editorial-statement.jpg]]

---

#### 03. Benefits Showcase & Numbered Carousel (`01 / 07`)
Светлая кремовая глава (`#FCF6EC`) с верхней волосяной линией, узким прописным надзаголовком `IMPROVE HEALTH WHILE RELAXING`, выразительным заголовком, двойной кнопкой `GET A CONSULTATION` + `( -> )` и счетчиком-прогрессбаром `01 / 07` над горизонтальной галереей карточек преимуществ (`Relaxation`, `Sleep`, `Recovery`, `Mind clarity`, `Easy routine`, `Aromatherapy`, `Trusted therapy`).
![[Assets/fitosauna/03-benefits-carousel.jpg]]

---

#### 04. Interior & Craftsmanship Showcase (`Designed for European Homes`)
Широкоформатные интерьерные кадры сауны в живом европейском интерьере, подчеркивающие компактный силуэт бочки, натуральное дерево и стальные обручи.
![[Assets/fitosauna/04-craft-detail.jpg]]

---

#### 05. Lifestyle Context (`Designed for European Homes` — Living Room)
Подача продукта как предмета интерьерного дизайна, а не утилитарного оборудования: естественный солнечный свет, текстиль, лен и живые растения.
![[Assets/fitosauna/05-european-homes.jpg]]

---

#### 06. Interactive Numbered Feature List (`01` – `05`)
Минималистичный аккордеон/список ключевых характеристик (`01 MINIMAL FOOTPRINT`, `02 PLUG & PLAY INSTALLATION`, `03 LOW ENERGY USE`, `04 DISCREET PRESENCE`, `05 FLEXIBLE COMFORT`) с `1px` горизонтальными разделителями и крошечными индикаторами-точками справа.
![[Assets/fitosauna/06-certificates.jpg]]

---

#### 07. Trust Badges (`01 CE` / `02 Handmade in Latvia`) & Thumbnail-Indexed Reviews
Горизонтальная витрина сертификатов в чистой модульной сетке с тонкими вертикальными разделителями и прогресс-линией, переходящая в карусель отзывов клиентов с пронумерованными миниатюрами `(01)`–`(06)` и 5-звездочным рейтингом.
![[Assets/fitosauna/07-testimonials-cta.jpg]]

---

#### 08. Editorial Footer & Newsletter (`Explore wellness at home with Fitosauna`)
Воздушный кремовый футер с янтарными заголовками секций (`SIGN UP FOR OUR EMAILS`, `COMPANY`, `SOCIAL MEDIA`, `CONTACT`) в `Archivo Narrow` и строгим прямоугольным инпутом подписки с контрастной темной кнопкой `SUBSCRIBE`.
![[Assets/fitosauna/08-footer-newsletter.jpg]]

---

#### 09. Legal Info, EU Funding & Full-Bleed Masked Wordmark (`FITOSAUNA`)
Нижняя часть футера с реквизитами, логотипами программ ЕС и мощным финальным аккордом — гигантской надписью `FITOSAUNA` на всю ширину экрана поверх затемненной интерьерной фотографии.
![[Assets/fitosauna/09-footer-wordmark.jpg]]

---

## 🎯 2. Дизайн-токены (Design Tokens)

### Цветовая палитра (Sunlit Parchment + Roasted Cedar + Honey Amber)
Палитра намеренно исключает стерильный белый `#FFFFFF` и холодный черный `#000000` в пользу органических природных оттенков дерева, льна и теплого дневного света.

| Роль токена | CSS переменная / HEX | Назначение / Примечание |
| :--- | :--- | :--- |
| **Background Main** | `--color-beige`: `#FCF6EC` | Основная теплая пергаментная подложка страницы |
| **Surface Secondary** | `--color-gray`: `#F3EDE2` | Вторичные карточки, мягкие плашки, светлые контейнеры |
| **Ink Primary** | `--color-brown`: `#27221A` | Заголовки, основной текст, активные иконки, темная кнопка `SUBSCRIBE` |
| **Border Hairline (Dark)** | `--color-brown-20`: `rgba(39, 34, 26, 0.2)` / `#D1CCC2` | Волосяные `1px` границы аккордеонов, таблиц и кнопок на светлом фоне |
| **Border Hairline (Light)** | `--color-beige-20`: `rgba(252, 246, 236, 0.2)` | Границы шапки и кнопок поверх фотографий в Hero |
| **Accent Amber** | `--color-orange`: `#D2942D` | Заголовки колонок футера, фирменный знак, акцентные выделения |
| **Accent Hover** | `#B37D23` | Состояние hover для янтарных элементов |
| **Muted Ink** | `#A7A198` | Неактивные пункты списка `01–05`, сноски, юридический текст |

> **HEX-сводка ключевых токенов:** `#FCF6EC` · `#F3EDE2` · `#D1CCC2` · `#A7A198` · `#27221A` · `#D2942D` · `#B37D23`

---

### Типографическая система (Grotesque + Condensed Technical Eyebrows)
* **Display & Headings:** `Swizzy Trial`, `Archivo`, sans-serif — плотный геометрический гротеск с мягким отрицательным трекингом (`-0.03em`) и компактным интерлиньяжем (`1.02–1.08`).
* **Condensed Eyebrows, Buttons & Indices:** `Archivo Narrow`, sans-serif — узкий прописной гротеск (`uppercase`, `letter-spacing: 0.04em`, `12px–14px`) для навигации (`MENU`, `EN`), надзаголовков (`IMPROVE HEALTH WHILE RELAXING`), счетчиков (`01 / 07`) и кнопок (`CHOOSE RELAXATION`).
* **Body Copy:** `Archivo` / `Plus Jakarta Sans`, `16px–18px`, `line-height: 1.55`.
* **Шкала размеров:**
  - `H1 Hero:` `~72px–84px`, `line-height: 1.0`, плотный трекинг
  - `H2 Section:` `44px–56px`, `line-height: 1.06`
  - `Eyebrow / Button:` `12px–13px`, `Archivo Narrow`, `uppercase`, `font-weight: 500`
  - `Footer Wordmark:` `clamp(64px, 14vw, 220px)` на всю ширину экрана

---

### Геометрия и фирменные приемы (Sharp Rectangles + Circular Triggers)
* **Контраст форм (`0px` vs `9999px`):** Вся система строится на диалоге идеально острых прямоугольников (`border-radius: 0px` у фото, инпутов, сегментов шапки и текстовых кнопок) и идеально круглых триггеров действий (`border-radius: 9999px` у кнопок-стрелок `( -> )`, иконки корзины и кнопки Play).
* **Сегментированная шапка:** `[ = MENU | EN ]` и `[ WhatsApp | EN | = MENU ]` объединены в общую тонкую рамку `1px` с внутренними вертикальными перегородками — отсылка к швейцарской журнальной верстке.
* **Отсутствие теней:** Глубина создается не `box-shadow`, а естественным светом в фотографии и тонкими `1px`-линиями.

---

## 🧠 3. Архитектурный и UX-анализ (Patterns for AI Agents)

### 1. Двойная кнопка «Прямоугольник + Круглая стрелка»
* Вместо стандартной кнопки `padding + icon` используется пара из прямоугольного текстового блока (`border: 1px solid`) и примыкающей с зазором `4px` круглой кнопки со стрелкой. При ховере круг мягко заливается цветом текста или янтарем `#D2942D`, создавая тактильный люксовый отклик.

### 2. Редакционный ритм D2C вместо «магазина-витрины»
* Сайт продает дорогой физический продукт (€2000+), поэтому первые 60% страницы посвящены не ценам, а **эмоции, ритуалу восстановления, интерьеру и инженерной простоте** (обычная розетка, меньше энергии чем чайник, сертификация CE, ручная сборка в Латвии).

### 3. Нумерация и индексная навигация (`01 / 07`, `(01)–(06)`)
* Каждая интерактивная секция (карусель пользы, список преимуществ, сертификаты, отзывы с фото-миниатюрами) имеет строгую двузначную нумерацию и тонкую линию прогресса, что придает органическому бренду ощущение инженерной точности.

---

## 💻 4. Эталонный код компонентов (React + Tailwind CSS)

```tsx
import React from 'react';
import { ArrowRight, Play, Menu, ShoppingBag } from 'lucide-react';

export function FitosaunaHeroAndFeature() {
  return (
    <div className="w-full bg-[#FCF6EC] text-[#27221A] font-['Archivo',sans-serif]">
      {/* Architectural Hero */}
      <section className="relative w-full min-h-[820px] bg-[#5C5347] text-[#FCF6EC] overflow-hidden flex flex-col justify-between p-6 md:p-10">
        {/* Top Segmented Hairline Header */}
        <header className="relative z-10 flex items-center justify-between">
          <div className="inline-flex items-stretch border border-[#FCF6EC]/35 text-xs tracking-[0.06em] uppercase font-['Archivo_Narrow',sans-serif]">
            <button className="px-4 py-2.5 flex items-center gap-2 border-r border-[#FCF6EC]/35 hover:bg-[#FCF6EC]/10 transition-colors">
              <Menu className="w-3.5 h-3.5" />
              <span>Menu</span>
            </button>
            <button className="px-3.5 py-2.5 hover:bg-[#FCF6EC]/10 transition-colors">EN</button>
          </div>

          <a href="/" className="text-lg tracking-[0.22em] font-light uppercase">
            FITOSAUNA
          </a>

          <div className="inline-flex items-center gap-2">
            <button className="w-10 h-10 rounded-full border border-[#FCF6EC]/35 flex items-center justify-center hover:bg-[#FCF6EC]/10 transition-colors">
              <ShoppingBag className="w-4 h-4" />
            </button>
          </div>
        </header>

        {/* Left Editorial Title + Split CTA */}
        <div className="relative z-10 max-w-xl my-auto py-16">
          <h1 className="text-5xl sm:text-7xl font-medium leading-[0.98] tracking-[-0.03em] mb-8">
            Relieve stress
            <br />
            at home
          </h1>

          {/* Signature Rectangular + Circular Arrow Button Pair */}
          <a href="#saunas" className="group inline-flex items-center gap-2">
            <span className="px-7 py-3.5 border border-[#FCF6EC]/50 text-xs uppercase tracking-[0.08em] font-['Archivo_Narrow',sans-serif] group-hover:bg-[#FCF6EC] group-hover:text-[#27221A] transition-colors">
              Choose relaxation
            </span>
            <span className="w-11 h-11 rounded-full border border-[#FCF6EC]/50 flex items-center justify-center group-hover:bg-[#D2942D] group-hover:border-[#D2942D] group-hover:text-[#FCF6EC] transition-all">
              <ArrowRight className="w-4 h-4" />
            </span>
          </a>
        </div>

        {/* Bottom Caption & Showreel Card */}
        <div className="relative z-10 flex flex-col sm:flex-row sm:items-end justify-between gap-6">
          <p className="max-w-xs text-sm sm:text-base leading-snug text-[#FCF6EC]/90">
            Fitosauna® steam sauna is designed for people who want to support their health during quiet moments of rest.
          </p>

          <button className="group inline-flex items-center gap-4 border border-[#FCF6EC]/35 bg-[#27221A]/35 backdrop-blur-sm p-2.5 pr-4 hover:border-[#FCF6EC]/70 transition-colors">
            <div className="w-16 h-12 bg-[#D2942D]/30 shrink-0" />
            <div className="text-left font-['Archivo_Narrow',sans-serif] text-[11px] uppercase tracking-[0.06em] leading-tight">
              Discover our
              <br />
              Showreel&apos;26
            </div>
            <span className="w-8 h-8 rounded-full bg-[#FCF6EC] text-[#27221A] flex items-center justify-center group-hover:scale-105 transition-transform">
              <Play className="w-3 h-3 fill-current ml-0.5" />
            </span>
          </button>
        </div>
      </section>

      {/* Light Parchment Numbered Accordion Section */}
      <section className="max-w-[1360px] mx-auto px-6 md:px-10 py-20">
        <div className="border-t border-[#27221A]/20 pt-4 mb-10">
          <span className="text-xs uppercase tracking-[0.08em] font-['Archivo_Narrow',sans-serif] text-[#D2942D]">
            Designed for European homes
          </span>
        </div>

        <div className="divide-y divide-[#27221A]/15 border-y border-[#27221A]/15">
          {[
            { num: '01', title: 'Minimal footprint', active: false },
            { num: '02', title: 'Plug & play installation', active: true },
            { num: '03', title: 'Low energy use', active: false },
            { num: '04', title: 'Discreet presence', active: false },
            { num: '05', title: 'Flexible comfort', active: false }
          ].map((item) => (
            <div
              key={item.num}
              className={`py-4 flex items-center justify-between font-['Archivo_Narrow',sans-serif] text-sm tracking-[0.06em] uppercase ${
                item.active ? 'text-[#27221A] font-medium' : 'text-[#27221A]/35'
              }`}
            >
              <div className="flex items-center gap-8">
                <span>{item.num}</span>
                <span>{item.title}</span>
              </div>
              <span className={`w-1.5 h-1.5 rounded-full ${item.active ? 'bg-[#27221A]' : 'bg-[#27221A]/25'}`} />
            </div>
          ))}
        </div>
      </section>
    </div>
  );
}
```

---

## 🤖 5. Инструкция для AI-агентов (Prompt Ingestion)

```text
При генерации интерфейсов в стиле «Fitosauna»:
1. Используй теплую пергаментную палитру: фон #FCF6EC, вторичные поверхности #F3EDE2, текст #27221A (без чистого #FFFFFF и #000000), акцент — медовый янтарь #D2942D.
2. Типографика: плотный гротеск Archivo/Swizzy для заголовков + узкий прописной Archivo Narrow для надзаголовков, навигации, счетчиков (01 / 07) и кнопок.
3. Геометрия: острые углы (0px) для фотографий, инпутов и текстовых кнопок в паре с идеально круглыми (rounded-full) кнопками-стрелками и волосяными 1px границами rgba(39,34,26,0.2).
4. Избегай теней (box-shadow): создавай иерархию через светлую фотографию, тонкие разделители и щедрый воздух.
```
