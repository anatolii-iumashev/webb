# Social Proof Sections

**Референсы:**
- TypeUI: https://www.typeui.sh/prompts/social-proof
- Flowbite: https://flowbite.com/blocks/marketing/social-proof/

**Источник:** TypeUI + Flowbite
**Кол-во паттернов:** 11

Секции социального доказательства — цифры, рейтинги, награды. Задача: подтвердить ценность продукта через измеримые результаты и признание.

## Принципы

- **Конкретные цифры** — не «Thousands», а «12,847»
- **Релевантные метрики** — то, что важно целевой аудитории
- **Источник** — по возможности указывать источник данных
- **Визуальное выделение** — крупный шрифт для цифр
- **Социальное доказательство** — логотипы клиентов, отзывы, рейтинги (опционально)

---

## Паттерны

### 1. Centered Social Proof Stats Row

**Название:** Centered Social Proof Stats Row
**Источник:** TypeUI #1 (бесплатный)

**Параметры:**
- **Структура:** центрированная строка из 3-4 метрик (цифра + подпись), H2 заголовок сверху, CTA снизу
- **Когда использовать:** ключевые показатели продукта, credibility boost на лендинге
- **Тип:** centered stats row
- **Ключевые элементы:** H2, 3-4 stat cards (число + label), CTA button

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered social proof stats row section with:
- A centered H2 headline: "Trusted by teams worldwide"
- A row of 4 stat cards below, each containing:
  - A large bold number (e.g., "10M+", "99.9%", "500+", "4.9★")
  - A small muted label below (e.g., "Downloads", "Uptime", "Integrations", "Rating")
- Cards with subtle background (bg-gray-50), rounded corners, light border
- A primary CTA button below the stats row
- Use Tailwind CSS, grid grid-cols-2 md:grid-cols-4, dark mode support
- Max-w-4xl centered container, py-16 to py-24
```

![1-centered-stats-row.svg](illustrations/social-proof/1-centered-stats-row.svg)

**Пример макета:**
```
       H2: Trusted by teams worldwide
       
  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
  │  10M+  │  │ 99.9%  │  │  500+  │  │  4.9★  │
  │Downloads│  │ Uptime │  │Integrat│  │ Rating │
  └────────┘  └────────┘  └────────┘  └────────┘
       
            [Get started →]
```

---

### 2. Framed Social Proof Stats Card

**Название:** Framed Social Proof Stats Card
**Источник:** TypeUI #2 (бесплатный)

**Параметры:**
- **Структура:** метрики внутри одной крупной карточки с пунктирной рамкой
- **Когда использовать:** акцент на одной группе показателей, единый блок доверия
- **Тип:** framed card
- **Ключевые элементы:** H2, framed card, 3 stats with dividers, trust label

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a framed social proof stats card section with:
- A centered H2 headline above
- A single large card with a dashed/subtle border (border-dashed or ring-1)
- Inside: 3 horizontal stats separated by vertical dividers
  - Each stat: large number + small label below
- A small trust label/badge below the card (e.g., "Trusted by 10,000+ teams")
- Card should have rounded-xl, bg-gray-50, generous padding
- Use Tailwind CSS, dark mode, max-w-2xl centered
```

![2-framed-stats-card.svg](illustrations/social-proof/2-framed-stats-card.svg)

**Пример макета:**
```
       H2: Our impact in numbers
       
  ┌ - - - - - - - - - - - - - - - - - - - - ┐
  │  10M+      │    99.9%     │    500+      │
  │ Downloads  │    Uptime    │ Integrations │
  └ - - - - - - - - - - - - - - - - - - - - ┘
       
         Trusted by 10,000+ teams
```

---

### 3. Social Proof Carousel With Stats Row

**Название:** Social Proof Carousel With Stats Row
**Источник:** TypeUI #3 (Pro)

**Параметры:**
- **Структура:** карусель отзывов сверху + строка метрик снизу + CTA
- **Когда использовать:** комбинация отзывов и цифр, максимальное соцдоказательство
- **Тип:** carousel + stats
- **Ключевые элементы:** Testimonial carousel (text + author), carousel dots, 4 stat cards, CTA

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a social proof carousel with stats row section:
- Top: a testimonial carousel with:
  - Quote text in italic ("This product transformed our workflow.")
  - Author attribution below (name, title, company)
  - Carousel navigation dots (5 dots, first one active)
- Below: a row of 4 stat cards with:
  - Large number + small label in each card
  - Cards with bg-gray-50, rounded-lg, border
- Bottom: primary CTA button centered
- Use Tailwind CSS, grid grid-cols-2 md:grid-cols-4 for stats
- Dark mode support
```

![3-carousel-stats-row.svg](illustrations/social-proof/3-carousel-stats-row.svg)

**Пример макета:**
```
 ┌─────────────────────────────────────────┐
 │  "This product transformed our          │
 │   workflow." — Jane D., CTO at TechCorp │
 │         ● ○ ○ ○ ○                       │
 └─────────────────────────────────────────┘
       
  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
  │  10M+  │  │ 99.9%  │  │  500+  │  │  4.9★  │
  │Downloads│  │ Uptime │  │Integrat│  │ Rating │
  └────────┘  └────────┘  └────────┘  └────────┘
       
            [Get started →]
```

---

### 4. Centered Social Proof Stats Panel

**Название:** Centered Social Proof Stats Panel
**Источник:** TypeUI #4 (Pro)

**Параметры:**
- **Структура:** панель с метриками по центру, на контрастном тёмном фоне
- **Когда использовать:** выделенная секция с цифрами, сильный визуальный контраст
- **Тип:** centered dark panel
- **Ключевые элементы:** Dark background panel (bg-gray-900), white heading, 4 stat cards on dark, CTA

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered social proof stats panel on a dark background:
- A dark container (bg-gray-900 or bg-neutral-900) with rounded-xl, generous padding
- White/light H2 heading: "Trusted by industry leaders"
- A row of 4 stat cards with dark-card styling:
  - Cards: bg-gray-800, rounded-lg
  - Numbers: white, large, bold
  - Labels: gray-400, small
- A light/outline CTA button at the bottom
- Use Tailwind CSS, responsive grid, dark mode
```

![4-centered-stats-panel.svg](illustrations/social-proof/4-centered-stats-panel.svg)

**Пример макета:**
```
 ┌──────────────────────────────────────────┐
 │                                          │
 │     Trusted by industry leaders          │
 │                                          │
 │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────┐│
 │  │  10M+  │ │ 99.9%  │ │  500+  │ │4.9★││
 │  │Downloads│ │ Uptime │ │Integrat│ │Rate││
 │  └────────┘ └────────┘ └────────┘ └────┘│
 │            [Learn more →]                │
 └──────────────────────────────────────────┘
```

---

### 5. Rule-Aligned Social Proof Stats

**Название:** Rule-Aligned Social Proof Stats
**Источник:** TypeUI #5 (Pro)

**Параметры:**
- **Структура:** метрики, выровненные по горизонтальным линиям с вертикальными разделителями
- **Когда использовать:** строгий корпоративный стиль, enterprise
- **Тип:** rule-aligned
- **Ключевые элементы:** H2, horizontal rules (top/bottom), 3 stats separated by vertical dividers, CTA

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a rule-aligned social proof stats section with:
- A centered H2 headline
- A stats row bounded by horizontal lines (border-t and border-b)
- 3 stats inside, separated by vertical dividers (border-r or border-l)
- Each stat: large bold number centered, small label below
- Clean, minimal corporate aesthetic
- A CTA button below the stats row
- Use Tailwind CSS, text-center, dark mode
```

![5-rule-aligned-stats.svg](illustrations/social-proof/5-rule-aligned-stats.svg)

**Пример макета:**
```
       Our platform by the numbers
  ──────────────────────────────────────
    10M+      │    99.9%     │    500+
   Downloads  │  Uptime SLA  │ Integrations
  ──────────────────────────────────────
            [Get started →]
```

---

### 6. Divided Social Proof Intro With Stats Grid

**Название:** Divided Social Proof Intro With Stats Grid
**Источник:** TypeUI #6 (Pro)

**Параметры:**
- **Структура:** вступление/текст в левой половине, сетка метрик 2×2 в правой, логотипы клиентов снизу
- **Когда использовать:** асимметричная подача, storytelling + цифры
- **Тип:** divided / asymmetric
- **Ключевые элементы:** Left: H2 + intro text + CTA; Right: 2×2 stat grid; Bottom: client logos row

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a divided social proof section with intro text and stats grid:
- Left column (40-50%): 
  - H2 headline about results/impact
  - 2-3 lines of supporting text
  - CTA button (e.g., "Learn more →")
- Right column (50-60%):
  - A 2×2 grid of stat cards (4 stats total)
  - Cards: bg-gray-50, rounded-lg, number + label
- Bottom: a row of client logos/text (e.g., "Trusted by: Stripe · Shopify · Airbnb · Netflix")
- Use Tailwind CSS, grid grid-cols-1 lg:grid-cols-2, dark mode
```

![6-divided-intro-stats-grid.svg](illustrations/social-proof/6-divided-intro-stats-grid.svg)

**Пример макета:**
```
 ┌─────────────────────┬─────────────────────┐
 │ H2: Driving real    │ ┌──────┐ ┌──────┐   │
 │     results         │ │ 10M+ │ │99.9% │   │
 │ Supporting text     │ │Downl.│ │Uptime│   │
 │ about the metrics   │ └──────┘ └──────┘   │
 │ [Learn more →]      │ ┌──────┐ ┌──────┐   │
 │                     │ │ 500+ │ │4.9★  │   │
 │                     │ │Integr│ │Rating│   │
 │                     │ └──────┘ └──────┘   │
 └─────────────────────┴─────────────────────┘
  Trusted by: Stripe · Shopify · Airbnb · Netflix
```

---

### 7. Two-Column Social Proof Narrative With Stats Row

**Название:** Two-Column Social Proof Narrative With Stats Row
**Источник:** TypeUI #7 (Pro)

**Параметры:**
- **Структура:** нарратив (текст) в две колонки сверху + строка метрик снизу + CTA
- **Когда использовать:** storytelling + цифры, контент-тяжёлые лендинги
- **Тип:** narrative + stats
- **Ключевые элементы:** Two-column text block, 3 stats with dividers, horizontal rule, CTA

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a two-column narrative section with a stats row:
- Top: two-column text block (like a mini article/story)
  - Each column: 3-4 lines of narrative text about the product/impact
- Below: a horizontal divider, then a stats row:
  - 3 stats with vertical dividers between them
  - Each: large number + label
- Bottom: CTA button centered
- Clean, editorial style
- Use Tailwind CSS, grid grid-cols-2 for text, dark mode
```

![7-two-col-narrative-stats.svg](illustrations/social-proof/7-two-col-narrative-stats.svg)

**Пример макета:**
```
 ┌──────────────────────┬──────────────────────┐
 │ Our platform has     │ Teams using our      │
 │ helped thousands of  │ product report an    │
 │ companies scale...   │ average of 3x ROI... │
 └──────────────────────┴──────────────────────┘
  ─────────────────────────────────────────────
    10M+      │    99.9%     │    500+
   Downloads  │    Uptime    │ Integrations
  ─────────────────────────────────────────────
               [Start free trial →]
```

---

### 8. Centered Social Proof Stats Grid

**Название:** Centered Social Proof Stats Grid
**Источник:** TypeUI #8 (Pro)

**Параметры:**
- **Структура:** сетка метрик 3×2 (или больше), центрированный H2 сверху
- **Когда использовать:** много показателей, комплексное соцдоказательство
- **Тип:** centered grid
- **Ключевые элементы:** H2, 3×2 grid of stat cards (6 stats), bg-gray-50 cards

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered social proof stats grid section with:
- A centered H2 headline at the top
- A 3-column by 2-row grid of stat cards (6 total):
  - Each card: large bold number (e.g., "10M+", "99.9%", "500+", "4.9★", "$10M+", "24/7")
  - Small muted label below each number
  - Cards: bg-gray-50, rounded-lg, border, equal padding
- Use Tailwind CSS, grid grid-cols-2 md:grid-cols-3, dark mode
- No CTA needed — pure stats display
```

![8-centered-stats-grid.svg](illustrations/social-proof/8-centered-stats-grid.svg)

**Пример макета:**
```
      H2: Why teams choose us
       
  ┌────────┐ ┌────────┐ ┌────────┐
  │  10M+  │ │ 99.9%  │ │  500+  │
  │Downloads│ │ Uptime │ │Integrat│
  └────────┘ └────────┘ └────────┘
  ┌────────┐ ┌────────┐ ┌────────┐
  │  4.9★  │ │ $10M+  │ │  24/7  │
  │ Rating │ │ Saved  │ │Support │
  └────────┘ └────────┘ └────────┘
```

---

### 9. Split Social Proof Stats With Illustration

**Название:** Split Social Proof Stats With Illustration
**Источник:** TypeUI #9 (Pro)

**Параметры:**
- **Структура:** метрики слева (список) + иллюстрация/график в правой колонке
- **Когда использовать:** визуальное подкрепление цифр, data-driven продукты
- **Тип:** split with illustration
- **Ключевые элементы:** Left: 3 stats (vertical list) + CTA; Right: chart/illustration/graph

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split social proof section with stats and illustration:
- Left column (40-50%):
  - 3 stats displayed vertically (large number + label)
  - Stats stacked with generous spacing
  - CTA button at the bottom
- Right column (50-60%):
  - An illustration/graph/chart area (can use placeholder with bar chart or trend line)
  - Rounded container with subtle bg-gray-100
- Use Tailwind CSS, grid grid-cols-1 lg:grid-cols-2, gap-8
- Dark mode support
```

![9-split-stats-illustration.svg](illustrations/social-proof/9-split-stats-illustration.svg)

**Пример макета:**
```
 ┌────────────────────┬──────────────────────┐
 │                    │                      │
 │  10M+ Downloads    │   ██████             │
 │                    │   ██████  ██████     │
 │  99.9% Uptime      │   ██████  ██████     │
 │                    │   ██████  ██████     │
 │  500+ Integrations │   Chart / Graph      │
 │                    │                      │
 │  [Get started →]   │                      │
 └────────────────────┴──────────────────────┘
```

---

### 10. Social Proof Bento Showcase

**Название:** Social Proof Bento Showcase
**Источник:** TypeUI #10 (Pro)

**Параметры:**
- **Структура:** bento-сетка: отзывы + метрики + логотипы + награды в разных ячейках
- **Когда использовать:** комплексное соцдоказательство, всё в одном месте
- **Тип:** bento grid
- **Ключевые элементы:** Testimonial cell, stats cells, logo row cell, award/badge cell, second testimonial cell

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a bento-grid social proof showcase section with:
- A bento-style layout with varying card sizes:
  - Large testimonial card (quote + author + company)
  - Small stat card (number + label)
  - Small stat card (number + label)
  - Wide logo row card (e.g., "🔷 Stripe  🔶 Shopify  ⬛ Airbnb")
  - Medium award/badge card (e.g., "🏆 G2 Leader · 2025")
  - Full-width second testimonial or quote card at bottom
- Cards: bg-gray-50, rounded-xl, subtle border
- Use Tailwind CSS, CSS grid with varied col-span and row-span
- Dark mode support
```

![10-bento-showcase.svg](illustrations/social-proof/10-bento-showcase.svg)

**Пример макета:**
```
 ┌───────────────────────┬──────┬──────────┐
 │ "Amazing product —    │ 10M+ │  99.9%   │
 │  a game changer!"     │ Users│  Uptime  │
 │ — Sarah L., DataInc   │      │          │
 ├───────────────────────┴──────┴──────────┤
 │ 🔷 Stripe  🔶 Shopify  ⬛ Airbnb         │
 ├──────────────────────────┬──────────────┤
 │ 🏆 G2 Leader · 2025      │ "5/5 — Best  │
 │                          │  decision"   │
 └──────────────────────────┴──────────────┘
```

---

### 11. Split Social Proof Intro With Stat List

**Название:** Split Social Proof Intro With Stat List
**Источник:** TypeUI #11 (Pro)

**Параметры:**
- **Структура:** список метрик с чекмарками слева + крупная цифра/карточка справа
- **Когда использовать:** последовательная подача, акцент на главной цифре
- **Тип:** split with stat list
- **Ключевые элементы:** Left: intro text + 3 stat items with checkmarks + CTA; Right: large hero number card

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split social proof section with a stat list and hero number:
- Left column (55-60%):
  - H2 or intro text (2-3 lines)
  - 3 stat items with checkmark icons:
    - Each: ✓ icon + bold number + short description line
  - CTA button at bottom
- Right column (40-45%):
  - A large dark card (bg-gray-900, rounded-xl)
  - Contains one massive percentage/number (e.g., "98%")
  - With supporting text below ("of customers recommend us")
- Use Tailwind CSS, grid grid-cols-1 lg:grid-cols-2, dark mode
```

![11-split-intro-stat-list.svg](illustrations/social-proof/11-split-intro-stat-list.svg)

**Пример макета:**
```
 ┌───────────────────────┬─────────────────┐
 │ H2: Why 10,000+       │                 │
 │     teams choose us   │                 │
 │                       │      98%        │
 │ ✓ 10M+ Downloads      │   of customers  │
 │   From global users   │   recommend us  │
 │                       │                 │
 │ ✓ 99.9% Uptime SLA    │                 │
 │   Guaranteed uptime   │                 │
 │                       │                 │
 │ ✓ 500+ Integrations   │                 │
 │   Native integrations │                 │
 │                       │                 │
 │ [Get started →]       │                 │
 └───────────────────────┴─────────────────┘
```

---

## Быстрый выбор паттерна

| № | Паттерн | Тип | Best for | Лицензия |
|---|---------|-----|----------|----------|
| 1 | Centered Stats Row | centered | Ключевые показатели | Free |
| 2 | Framed Stats Card | framed card | Единый блок доверия | Free |
| 3 | Carousel + Stats Row | carousel | Отзывы + цифры | Pro |
| 4 | Centered Stats Panel | dark panel | Визуальный контраст | Pro |
| 5 | Rule-Aligned Stats | corporate | Enterprise, строгий стиль | Pro |
| 6 | Divided Intro + Stats Grid | asymmetric | Storytelling + цифры | Pro |
| 7 | Two-Column Narrative + Stats | narrative | Контент-тяжёлые лендинги | Pro |
| 8 | Centered Stats Grid | grid | Много показателей | Pro |
| 9 | Split Stats + Illustration | split | Визуальное подкрепление | Pro |
| 10 | Bento Showcase | bento | Комплексное соцдоказательство | Pro |
| 11 | Split Intro + Stat List | split list | Акцент на главной цифре | Pro |

## Flowbite-референсы (HTML/CSS примеры)

Для реализации на Tailwind CSS смотреть готовые блоки:
- https://flowbite.com/blocks/marketing/social-proof/ — все Social Proof блоки с кодом
- Каждый блок можно скопировать как HTML и адаптировать под проект

## Структура иллюстраций

| # | Превью | Паттерн |
|---|--------|---------|
| 1 | ![1](illustrations/social-proof/1-centered-stats-row.svg) | Centered Stats Row |
| 2 | ![2](illustrations/social-proof/2-framed-stats-card.svg) | Framed Stats Card |
| 3 | ![3](illustrations/social-proof/3-carousel-stats-row.svg) | Carousel + Stats Row |
| 4 | ![4](illustrations/social-proof/4-centered-stats-panel.svg) | Centered Stats Panel |
| 5 | ![5](illustrations/social-proof/5-rule-aligned-stats.svg) | Rule-Aligned Stats |
| 6 | ![6](illustrations/social-proof/6-divided-intro-stats-grid.svg) | Divided Intro + Stats Grid |
| 7 | ![7](illustrations/social-proof/7-two-col-narrative-stats.svg) | Two-Column Narrative + Stats |
| 8 | ![8](illustrations/social-proof/8-centered-stats-grid.svg) | Centered Stats Grid |
| 9 | ![9](illustrations/social-proof/9-split-stats-illustration.svg) | Split Stats + Illustration |
| 10 | ![10](illustrations/social-proof/10-bento-showcase.svg) | Bento Showcase |
| 11 | ![11](illustrations/social-proof/11-split-intro-stat-list.svg) | Split Intro + Stat List |