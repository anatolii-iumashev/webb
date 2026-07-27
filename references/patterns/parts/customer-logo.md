# Customer Logo Sections

**Референсы:**
- TypeUI: https://www.typeui.sh/prompts/customer-logo
- Flowbite: https://flowbite.com/blocks/marketing/social-proof/

**Источник:** TypeUI + Flowbite
**Кол-во паттернов:** 10

Секции с логотипами клиентов/партнёров для построения доверия. Задача: показать, что известные бренды используют продукт.

## Принципы лого-секции

- **Монохромные логотипы** — не отвлекают от контента
- **Равные отступы** — логотипы выровнены и равномерно распределены
- **Заголовок-подпись** — "Trusted by..." или "Used by..."
- **Не перегружать** — 5-8 логотипов оптимально

---

## Паттерны

### 1. Single Row Logo Strip

**Название:** Single Row Logo Strip
**Источник:** TypeUI #1 (Free)

**Параметры:**
- **Структура:** строка из 5-6 логотипов, серые/монохромные
- **Когда использовать:** стандартное соцдоказательство
- **Тип:** single-row
- **Ключевые элементы:** H2/P heading, 5-6 monochrome logo placeholders in a flex row

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a logo strip section for social proof with the following elements:
- A centered heading: "Trusted by innovative teams worldwide" (muted, text-sm or text-base)
- A horizontal row of 5-6 monochrome logo placeholders below
- Each logo: gray rounded rectangle placeholder (w-24 h-12, bg-gray-100, rounded-lg)
- Use flex flex-wrap justify-center with gap-8 or gap-12
- Logos should be evenly spaced, grayscale (filter grayscale), muted opacity
- On mobile: wrap to 2-3 rows, reduce gap
- Use Tailwind CSS, dark mode support, py-16 to py-20
```

![1-single-row-logo-strip.svg](illustrations/customer-logo/1-single-row-logo-strip.svg)

**Пример макета:**
```
       [P: Trusted by innovative teams worldwide]
  [Logo1] [Logo2] [Logo3] [Logo4] [Logo5] [Logo6]
```

---

### 2. Multi-Row Logo Grid

**Название:** Multi-Row Logo Grid
**Источник:** TypeUI #2 (Free)

**Параметры:**
- **Структура:** сетка логотипов в 2-3 ряда
- **Когда использовать:** много клиентов, нужно показать breadth
- **Тип:** multi-row grid
- **Ключевые элементы:** Centered heading, 2-3 rows of 4-5 logos each, grid layout

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a multi-row logo grid section:
- Centered heading: "Join 500+ companies using our platform"
- A grid of 10-15 logo placeholders arranged in 2-3 rows
- Each logo: w-20 h-14 bg-gray-100 rounded-lg placeholder
- Use CSS grid: grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-6
- All logos monochrome: filter grayscale, opacity-70 hover:opacity-100 transition
- Max-w-5xl container, centered
- Use Tailwind CSS, dark mode, py-16
```

![2-multi-row-logo-grid.svg](illustrations/customer-logo/2-multi-row-logo-grid.svg)

**Пример макета:**
```
       H2: Join 500+ companies
  [L1] [L2] [L3] [L4] [L5]
  [L6] [L7] [L8] [L9] [L10]
```

---

### 3. Logo Cards with Case Study Links

**Название:** Logo Cards with Case Study Links
**Источник:** TypeUI #3 (Free)

**Параметры:**
- **Структура:** логотип + название компании + ссылка на кейс
- **Когда использовать:** ведёт к детальным кейсам, доказательная база
- **Тип:** cards with links
- **Ключевые элементы:** Grid of cards, each with logo, company name, "Read case study" CTA

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a logo card grid linking to case studies:
- Centered heading: "See how companies succeed with us"
- A grid of 6 cards, each containing:
  - Company logo (rounded rect placeholder, bg-gray-100)
  - Company name below logo (text-sm, font-medium)
  - "Read case study →" link (text-xs, text-blue-600)
- Cards: bg-white, border, rounded-xl, p-4, hover:shadow-md transition
- grid grid-cols-2 md:grid-cols-3 gap-4
- Use Tailwind CSS, dark mode, py-16
```

![3-logo-cards-case-study.svg](illustrations/customer-logo/3-logo-cards-case-study.svg)

**Пример макета:**
```
 ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
 │   [Logo]    │ │   [Logo]    │ │   [Logo]    │
 │  Acme Corp  │ │  Globex Inc │ │  Initech    │
 │ [Read case] │ │ [Read case] │ │ [Read case] │
 └─────────────┘ └─────────────┘ └─────────────┘
```

---

### 4. Animated Logo Carousel

**Название:** Animated Logo Carousel
**Источник:** TypeUI #4 (Free)

**Параметры:**
- **Структура:** автоматическая карусель логотипов
- **Когда использовать:** много логотипов, экономия места
- **Тип:** carousel
- **Ключевые элементы:** Auto-scrolling row, left/right arrows, navigation dots, smooth animation

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create an animated logo carousel section:
- Centered heading: "Featured in"
- A horizontally scrolling carousel of logo placeholders
- Visible area shows 4-5 logos at a time
- Left and right navigation arrows (rounded buttons with chevron icons)
- Navigation dots below showing current position
- Logos: uniform size (w-28 h-16), grayscale, rounded-lg
- Implement auto-scroll with CSS animation (marquee) or simple JS carousel
- Use overflow-hidden container, max-w-4xl, py-12
- Tailwind CSS, dark mode
```

![4-animated-logo-carousel.svg](illustrations/customer-logo/4-animated-logo-carousel.svg)

**Пример макета:**
```
  H2: Featured in
  <  [L1] [L2] [L3] [L4] [L5] [L6]  >
              ● ○ ○ ○
```

---

### 5. Logo Grid with Industry Labels

**Название:** Logo Grid with Industry Labels
**Источник:** TypeUI #5 (Pro)

**Параметры:**
- **Структура:** логотипы, сгруппированные по индустриям
- **Когда использовать:** продукт для разных вертикалей
- **Тип:** grouped with labels
- **Ключевые элементы:** Industry section headers (colored badges), logos grouped underneath

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a logo grid section grouped by industry:
- Centered heading: "Trusted across industries"
- Groups of logos organized by industry verticals:
  - Each group has a colored badge label: "Healthcare", "Finance", "E-commerce", "SaaS"
  - 3-4 logos below each label
- Badges: text-xs, px-3 py-1, rounded-full, bg-blue-100 text-blue-700 etc.
- Grid layout: columns for each industry group
- Divider or spacing between groups
- Use Tailwind CSS, dark mode, grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8
```

![5-logo-grid-industry-labels.svg](illustrations/customer-logo/5-logo-grid-industry-labels.svg)

**Пример макета:**
```
  Healthcare          Finance           E-commerce
  [L1] [L2] [L3]    [L4] [L5] [L6]    [L7] [L8] [L9]
```

---

### 6. Centered Logo Section with Quote

**Название:** Centered Logo Section with Quote
**Источник:** TypeUI #6 (Pro)

**Параметры:**
- **Структура:** логотипы + цитата от одного из клиентов
- **Когда использовать:** усилить соцдоказательство отзывом
- **Тип:** centered with testimonial
- **Ключевые элементы:** Logo row at top, testimonial quote below with avatar/name/role

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered logo section with a customer testimonial:
- Top: row of 5-6 monochrome logos (grayscale, centered, gap-8)
- Below: a centered testimonial block:
  - Large quotation mark icon (text-4xl, text-gray-300)
  - Quote text: "This product transformed how we..." (text-lg, italic, max-w-2xl)
  - Avatar (circle, w-12 h-12, bg-gray-200), name, and role below the quote
- Optional: "Read more stories →" link at the bottom
- Generous vertical spacing, bg-gray-50 section background
- Use Tailwind CSS, dark mode, py-20
```

![6-centered-logo-quote.svg](illustrations/customer-logo/6-centered-logo-quote.svg)

**Пример макета:**
```
      [L1] [L2] [L3] [L4] [L5]
      
         "This product transformed how we work..."
                    — Jane Doe, CTO at Acme
```

---

### 7. Split Logo and Stat Section

**Название:** Split Logo and Stat Section
**Источник:** TypeUI #7 (Pro)

**Параметры:**
- **Структура:** логотипы + ключевые метрики (NPS, retention, etc.)
- **Когда использовать:** цифры + бренды для максимального соцдоказательства
- **Тип:** split with stats
- **Ключевые элементы:** Left: logo grid 2-3 rows of 3; Right: 3 stat cards with big numbers

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split section with logos on the left and stats on the right:
- Left (60%): Grid of 6 logo placeholders in 2 rows of 3
  - Logos monochrome, w-20 h-14, bg-gray-100, rounded-lg
- Right (40%): Vertical stack of 3 stat cards:
  - Each: large number (text-3xl, font-bold) + label (text-sm, muted)
  - Cards with subtle border, rounded-lg, p-4
  - Example stats: "99.9% Uptime", "NPS 78", "4.8/5 Rating"
- Vertical divider between left and right
- On mobile: logo grid on top, stats below
- Use Tailwind CSS, dark mode, grid grid-cols-1 lg:grid-cols-5 gap-8
```

![7-split-logo-stat.svg](illustrations/customer-logo/7-split-logo-stat.svg)

**Пример макета:**
```
 ┌──────────────────────┬──────────────────┐
 │ [L1] [L2] [L3]       │  ┌────────────┐  │
 │ [L4] [L5] [L6]       │  │ 99.9%      │  │
 │                      │  │ Uptime SLA │  │
 │                      │  └────────────┘  │
 │                      │  ┌────────────┐  │
 │                      │  │ 4.8/5      │  │
 │                      │  │ Avg Rating │  │
 │                      │  └────────────┘  │
 └──────────────────────┴──────────────────┘
```

---

### 8. Featured Logo with Smaller Supporting Logos

**Название:** Featured Logo with Smaller Supporting Logos
**Источник:** TypeUI #8 (Pro)

**Параметры:**
- **Структура:** один крупный "якорный" логотип + несколько меньших
- **Когда использовать:** флагманский клиент, enterprise anchor
- **Тип:** featured + supporting
- **Ключевые элементы:** One large prominent logo (2x width), 4 smaller logos below

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a logo section with one featured anchor logo and supporting logos:
- Top: one large, prominent logo placeholder (w-40 h-16, bg-gray-100, rounded-xl, centered)
  - This is the "flagship" or most recognized client
- Below: a row of 4 smaller logo placeholders (w-20 h-12, bg-gray-100, rounded-lg)
- The featured logo should have a subtle highlight (slightly different bg or border)
- Centered layout, generous spacing between featured and supporting rows
- Optional badge: "Flagship customer" near the large logo
- Use Tailwind CSS, dark mode, py-16
```

![8-featured-logo-supporting.svg](illustrations/customer-logo/8-featured-logo-supporting.svg)

**Пример макета:**
```
       ┌──────────────────────────┐
       │     Flagship Client      │
       └──────────────────────────┘
    [Logo2] [Logo3] [Logo4] [Logo5]
```

---

### 9. Dark Background Logo Strip

**Название:** Dark Background Logo Strip
**Источник:** TypeUI #9 (Pro)

**Параметры:**
- **Структура:** логотипы на тёмном фоне (белые/светлые версии)
- **Когда использовать:** тёмная тема, контрастная секция
- **Тип:** dark theme
- **Ключевые элементы:** Dark bg (slate-900/gray-900), inverted white/gray logo placeholders

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a dark background logo strip section:
- Dark background: bg-gray-900 or bg-slate-900
- Centered heading in white: "Trusted by industry leaders"
- Row of 5-6 logo placeholders with light/inverted styling:
  - bg-gray-700, border-gray-600, rounded-lg
  - Light text/icons instead of dark
- Same monochrome principle but inverted for dark bg
- The section should create visual contrast with adjacent light sections
- Use Tailwind CSS, py-16, text-white
```

![9-dark-background-logo-strip.svg](illustrations/customer-logo/9-dark-background-logo-strip.svg)

**Пример макета:**
```
 ┌──────────────────────────────────────────┐ (dark bg)
 │  P: Trusted by industry leaders          │
 │  [Logo1] [Logo2] [Logo3] [Logo4] [Logo5]│
 └──────────────────────────────────────────┘
```

---

### 10. Logo Section with Industry Icons

**Название:** Logo Section with Industry Icons
**Источник:** TypeUI #10 (Pro)

**Параметры:**
- **Структура:** логотипы + иконки индустрий
- **Когда использовать:** показать покрытие разных секторов с визуальными метками
- **Тип:** logos with industry tags
- **Ключевые элементы:** Logo cards with small colored industry icon badges

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a logo grid where each logo has an industry icon badge:
- Centered heading: "Serving every sector"
- Grid of 8 logo cards, each with:
  - Logo placeholder (w-24 h-16, bg-gray-100, rounded-lg)
  - Small colored circle/badge with industry icon below right of the logo
  - Icons represent: Healthcare (cross), Finance (chart), E-commerce (cart), SaaS (cloud), etc.
- Badge colors vary by industry (blue, amber, green, pink, etc.)
- grid grid-cols-2 md:grid-cols-4 gap-6
- Use Tailwind CSS, dark mode, py-16
```

![10-logo-section-industry-icons.svg](illustrations/customer-logo/10-logo-section-industry-icons.svg)

**Пример макета:**
```
 ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
 │  [Logo]  │ │  [Logo]  │ │  [Logo]  │ │  [Logo]  │
 │     ●H   │ │     ●F   │ │     ●E   │ │     ●M   │
 └──────────┘ └──────────┘ └──────────┘ └──────────┘
```

---

## Быстрый выбор паттерна

| № | Паттерн | Тип | Best for | Лицензия |
|---|---------|-----|----------|----------|
| 1 | Single Row Logo Strip | single-row | Стандартное соцдоказательство | Free |
| 2 | Multi-Row Logo Grid | grid | Много клиентов | Free |
| 3 | Logo Cards + Case Study Links | cards | Доказательная база, кейсы | Free |
| 4 | Animated Logo Carousel | carousel | Много логотипов, экономия места | Free |
| 5 | Logo Grid + Industry Labels | grouped | Разные вертикали | Pro |
| 6 | Centered Logo + Quote | centered quote | Усиление отзывом | Pro |
| 7 | Split Logo + Stats | split stats | Цифры + бренды | Pro |
| 8 | Featured Logo + Supporting | featured | Флагманский клиент | Pro |
| 9 | Dark Background Logo Strip | dark | Тёмная тема, контраст | Pro |
| 10 | Logo + Industry Icons | icon-tagged | Покрытие секторов | Pro |

---

## Принципы лого-секции (чек-лист)

- [x] **Монохромные логотипы** — grayscale, не отвлекают от контента
- [x] **Равные отступы** — логотипы выровнены и равномерно распределены
- [x] **Заголовок-подпись** — "Trusted by..." или "Used by..."
- [x] **Не перегружать** — 5-8 логотипов оптимально
- [x] **Адаптивность** — mobile-first, wrap на маленьких экранах
- [x] **Dark mode** — поддержка светлой и тёмной темы
- [x] **Доступность** — alt-тексты для логотипов, aria-label для ссылок

## Flowbite-референсы (HTML/CSS примеры)

Для реализации на Tailwind CSS смотреть готовые блоки:
- https://flowbite.com/blocks/marketing/social-proof/ — все Social Proof блоки с кодом

## Структура иллюстраций

| # | Превью | Паттерн |
|---|--------|---------|
| 1 | ![1](illustrations/customer-logo/1-single-row-logo-strip.svg) | Single Row Logo Strip |
| 2 | ![2](illustrations/customer-logo/2-multi-row-logo-grid.svg) | Multi-Row Logo Grid |
| 3 | ![3](illustrations/customer-logo/3-logo-cards-case-study.svg) | Logo Cards + Case Study Links |
| 4 | ![4](illustrations/customer-logo/4-animated-logo-carousel.svg) | Animated Logo Carousel |
| 5 | ![5](illustrations/customer-logo/5-logo-grid-industry-labels.svg) | Logo Grid + Industry Labels |
| 6 | ![6](illustrations/customer-logo/6-centered-logo-quote.svg) | Centered Logo + Quote |
| 7 | ![7](illustrations/customer-logo/7-split-logo-stat.svg) | Split Logo + Stats |
| 8 | ![8](illustrations/customer-logo/8-featured-logo-supporting.svg) | Featured Logo + Supporting |
| 9 | ![9](illustrations/customer-logo/9-dark-background-logo-strip.svg) | Dark Background Logo Strip |
| 10 | ![10](illustrations/customer-logo/10-logo-section-industry-icons.svg) | Logo + Industry Icons |
