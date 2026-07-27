# Content Sections

**Референсы:**
- TypeUI: https://www.typeui.sh/prompts/content
- Flowbite: https://flowbite.com/blocks/marketing/content/

**Источник:** TypeUI + Flowbite
**Кол-во паттернов:** 12

Контентные секции — блоки для организации информации, статей, описаний. Задача: структурировать информацию, поддержать иерархию и провести пользователя через страницу.

## Принципы контентных секций

- **Чёткая иерархия** — H2 → H3 → текст, каждый уровень визуально различим
- **Сканируемость** — пользователи сканируют, а не читают; заголовки и визуальные якоря
- **Визуальные якоря** — изображения, иконки, разделители направляют взгляд
- **Дыхание** — достаточно отступов между смысловыми блоками (не менее 48-64px)
- **Один фокус на секцию** — не пытаться сказать всё сразу, одна идея = одна секция
- **Ритм** — чередование форматов (текст → карточки → изображение → метрики) удерживает внимание

---

## Паттерны

### 1. Split Content With Video CTA

**Название:** Split Content Section with Video and CTA
**Источник:** TypeUI #1 (бесплатный)

**Параметры:**
- **Структура:** текст слева (заголовок + буллиты + CTA), видео/плеер справа с подписью
- **Когда использовать:** объяснить продукт или фичу через видео, demo-driven контент
- **Тип:** split / video
- **Ключевые элементы:** H2, bullet points (3-5), CTA button, video thumbnail with play button, caption

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split content section with text on the left and a video thumbnail on the right:
- Left column (50%):
  - Small overline/label above the heading
  - H2 heading (e.g., "How it works" or "See it in action")
  - 3-4 bullet points with small icons and short descriptions
  - A CTA button at the bottom
- Right column (50%):
  - A video thumbnail image with rounded corners (rounded-xl)
  - A centered play button overlay (circle with triangle)
  - A short caption below the video (e.g., "Watch the 2-min demo")
- Use grid grid-cols-1 lg:grid-cols-2 with gap-12
- On mobile: video on top, text below (or vice versa)
- Use Tailwind CSS, dark mode support
```

![](illustrations/content/1-split-content-video-cta.svg)

**Пример макета:**
```
┌──────────────────────────┬──────────────────────────┐
│ OVERLINE / Label         │                          │
│ H2: How it works         │   ┌───────────────────┐  │
│                          │   │                   │  │
│ ◆ Bullet point one       │   │   Video Thumbnail  │  │
│ ◆ Bullet point two       │   │                   │  │
│ ◆ Bullet point three     │   │       ▶ PLAY       │  │
│ ◆ Bullet point four      │   │                   │  │
│                          │   └───────────────────┘  │
│ [CTA Button →]           │   Watch the 2-min demo   │
└──────────────────────────┴──────────────────────────┘
```

---

### 2. Centered Timeline Content Section

**Название:** Centered Timeline Content Section
**Источник:** TypeUI #2 (Pro)

**Параметры:**
- **Структура:** центрированный заголовок, вертикальная линия-ось, события слева и справа в шахматном порядке
- **Когда использовать:** история компании, roadmap развития, хронология проекта, процесс
- **Тип:** centered / timeline
- **Ключевые элементы:** H2 заголовок, вертикальная осевая линия, узлы на линии, блоки событий слева/справа, даты/номера

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered vertical timeline content section:
- Centered H2 heading and optional subheading at the top
- A vertical timeline with a centered line (left-1/2, border-l-2, accent color)
- Timeline nodes: small circles (w-4 h-4) on the center line, alternating left and right content blocks
- Each timeline event block:
  - Date or step number (bold, accent color)
  - Event title (H3 level)
  - Short description (1-2 lines)
  - Optional: icon or small image
- Events alternate sides: odd = left, even = right
- On mobile: all events align to the left side
- Use Tailwind CSS, relative+absolute positioning for nodes, dark mode
```

![](illustrations/content/2-centered-timeline.svg)

**Пример макета:**
```
          H2: Our journey
          P: From idea to launch
          
   2021 ──◆── Launch v1.0
                │
   Q1 2022 ────◆─── 10K users
                │
   Q3 2022 ──◆── Series A
                │
   2023 ────◆─── Global expansion
```

---

### 3. Centered Header With Staggered Image Grid

**Название:** Centered Header with Staggered Image Grid
**Источник:** TypeUI #3 (Pro)

**Параметры:**
- **Структура:** центрированный заголовок + шахматная (staggered) сетка изображений разного размера
- **Когда использовать:** портфолио, галерея работ, showcase продукта, визуальный сторителлинг
- **Тип:** centered / gallery
- **Ключевые элементы:** H2, P subheadline, сетка из 5-6 изображений разного формата (широкое + квадратное + узкое), staggered offsets

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered header section with a staggered image grid below:
- Centered H2 heading and subheadline at top
- A staggered/asymmetric image grid (5-6 images) below:
  - Row 1: one wide image (span 2 cols) + one square image
  - Row 2 (offset): one square image + one tall/wide image (span 2 cols)
  - Images have rounded corners (rounded-lg or rounded-xl)
  - Subtle gap between images (gap-4 or gap-6)
  - Images can have different aspect ratios for visual interest
- Use CSS Grid with span utilities (col-span-2, row-span-2)
- On mobile: simpler 2-column grid, all images equal size
- Use Tailwind CSS, dark mode
```

![](illustrations/content/3-centered-staggered-image-grid.svg)

**Пример макета:**
```
       H2: Our latest projects
       P: Exploring the boundaries of design
       
   ┌──────────────┐ ┌────────┐
   │  Image 1     │ │ Image  │
   │  (wide)      │ │   2    │
   └──────────────┘ └────────┘
        ┌────────┐ ┌──────────────┐
        │ Image  │ │  Image 4     │
        │   3    │ │  (wide)      │
        └────────┘ └──────────────┘
   ┌──────────────┐
   │  Image 5     │  (extra wide)
   └──────────────┘
```

---

### 4. Split Intro With Stat Row

**Название:** Split Intro Section with Statistics Row
**Источник:** TypeUI #4 (Pro)

**Параметры:**
- **Структура:** split-вступление (текст + большое изображение), ниже — строка из 4-5 метрик
- **Когда использовать:** about-страница, презентация результатов компании, credibility section
- **Тип:** split with stats
- **Ключевые элементы:** Left: H2 + P + CTA; Right: team/office image; Bottom: 4-5 stat blocks (number + label), разделительная линия

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split intro section with a statistics row below:
- Top section (split layout):
  - Left column: small overline, H2 heading, paragraph (2-3 lines), CTA button
  - Right column: large image (team photo, office, or product)
- A horizontal divider line between the split section and the stats
- Bottom section: a row of 4-5 statistics:
  - Each stat: large bold number + small descriptive label
  - In a flex/grid row with equal spacing
  - Optional: subtle icons above each number
- Numbers can use count-up animation (JavaScript)
- Use Tailwind CSS, grid grid-cols-1 lg:grid-cols-2 for split, grid-cols-2 md:grid-cols-4 for stats
```

![](illustrations/content/4-split-intro-stat-row.svg)

**Пример макета:**
```
┌──────────────────────┬──────────────────────┐
│ OVERLINE             │                      │
│ H2: About our team   │   Team photo /       │
│ P: We are a team...  │   Office image       │
│ [Join us →]          │                      │
└──────────────────────┴──────────────────────┘
────────────────────────────────────────────────
   150+        50+         99.9%        24/7
   Employees  Countries   Uptime SLA   Support
```

---

### 5. Two-Column Editorial Content Section

**Название:** Two-Column Editorial Content Section
**Источник:** TypeUI #5 (Pro)

**Параметры:**
- **Структура:** контент в две колонки, как в журнале или газете, с буквицей/капителью
- **Когда использовать:** длинные тексты, статьи, кейсы, white papers, about us
- **Тип:** editorial / two-column
- **Ключевые элементы:** H2 заголовок, две текстовые колонки равной ширины, drop cap (большая первая буква), разделитель между колонками

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a two-column editorial content section:
- Section heading (H2) at the top spanning full width
- Two equal-width text columns below:
  - Left column: first portion of the article text, starting with a drop cap (large first letter, e.g., text-7xl, float-left, leading-tight)
  - Right column: continuation of the text
  - A subtle vertical divider between columns (border-l)
- Text paragraphs in each column (3-5 paragraphs of 3-5 lines each)
- Use CSS columns or grid grid-cols-1 md:grid-cols-2 with gap-8
- On mobile: single column, drop cap preserved
- Use Tailwind CSS, dark mode, proper line-height (leading-relaxed)
```

![](illustrations/content/5-two-column-editorial.svg)

**Пример макета:**
```
H2: The future of remote work

┌──────────────────────┬──────────────────────┐
│                      │                      │
│ "Lorem ipsum dolor   │  consectetur         │
│  sit amet, consect-  │  adipiscing elit.    │
│  etur adipiscing     │  Sed do eiusmod      │
│  elit. Sed do        │  tempor incididunt   │
│  eiusmod tempor      │  ut labore et        │
│  incididunt ut       │  dolore magna        │
│  labore et dolore    │  aliqua. Ut enim     │
│  magna aliqua...     │  ad minim veniam...  │
│                      │                      │
└──────────────────────┴──────────────────────┘
```

---

### 6. Two-Column Diamond Media Content Section

**Название:** Two-Column Diamond Media Content Section
**Источник:** TypeUI #6 (Pro)

**Параметры:**
- **Структура:** две колонки с крупным «бриллиантовым» (ромбовидным) медиа-элементом слева и текстом справа
- **Когда использовать:** акцент на визуальном контенте с нестандартной формой, creative showcase
- **Тип:** split / diamond media
- **Ключевые элементы:** Left: ромбовидное/крупное изображение (или в нестандартной обрезке); Right: H2 + P + CTA

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a two-column section with a prominent diamond/custom-shaped media element:
- Left column (45-50%):
  - A large media element with an unusual shape:
    - Use clip-path or rotate-45 on a square container to create a diamond/rhombus
    - The image inside the diamond shape
    - Or use a large circular/rounded image as an alternative
  - The shape should be visually striking and dominate the left side
- Right column (50-55%):
  - Small overline/badge
  - H2 heading
  - Body text (2-3 paragraphs)
  - CTA button
- The diamond should overflow slightly or create visual tension
- Use Tailwind CSS, clip-path utilities, dark mode
- On mobile: image (simplified shape) on top, text below
```

![](illustrations/content/6-two-column-diamond-media.svg)

**Пример макета:**
```
┌───────────────────────┬──────────────────────┐
│          /\           │ OVERLINE             │
│        /    \         │ H2: Design-driven    │
│       / MEDIA \       │     development      │
│       \        /      │                      │
│        \      /       │ P: Body text about   │
│          \  /         │    the approach...   │
│           \/          │                      │
│                       │ [Learn more →]       │
└───────────────────────┴──────────────────────┘
```

---

### 7. Centered Header With Card Row and Stats Bar

**Название:** Centered Header with Card Row and Statistics Bar
**Источник:** TypeUI #7 (Pro)

**Параметры:**
- **Структура:** заголовок по центру → ряд из 3 карточек → полоса со статистикой внизу
- **Когда использовать:** многоуровневая подача информации, features + social proof в одной секции
- **Тип:** centered / cards + stats
- **Ключевые элементы:** H2 centered, 3 feature cards (icon + title + desc), разделитель, stats bar (4 метрики)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered content section with a card row and a stats bar:
- Centered H2 heading and subheadline at the top
- A row of 3 cards below:
  - Each card: small icon (colored circle or SVG), card title (bold), short description (1-2 lines)
  - Cards have white background, subtle border (border), rounded corners (rounded-xl), shadow-sm
  - Cards are equal width in a grid grid-cols-1 md:grid-cols-3
- A horizontal divider below the cards
- A stats bar at the bottom: 4 statistics in a row
  - Each: large bold number + small label below
  - Centered text within each stat block
- Use Tailwind CSS, dark mode
- Optional: subtle hover effect on cards (shadow-md transition)
```

![](illustrations/content/7-centered-header-card-row-stats.svg)

**Пример макета:**
```
        H2: Why choose us
        P: Thousands of teams trust our platform
        
 ┌──────────┐  ┌──────────┐  ┌──────────┐
 │  🚀       │  │  ⚡       │  │  🔒       │
 │ Feature 1 │  │ Feature 2 │  │ Feature 3 │
 │ Short desc│  │ Short desc│  │ Short desc│
 └──────────┘  └──────────┘  └──────────┘
 ─────────────────────────────────────────
    10K+         99.9%       4.9★       50+
   Customers    Uptime     Rating     Countries
```

---

### 8. Centered Chapter List Content Section

**Название:** Centered Chapter List Content Section
**Источник:** TypeUI #8 (Pro)

**Параметры:**
- **Структура:** список «глав» с крупными номерами, заголовками и краткими описаниями, разделённых линиями
- **Когда использовать:** гайды, документация, how-to статьи, roadmap, таблица содержания
- **Тип:** centered / chapter list
- **Ключевые элементы:** H2, пронумерованные главы (01, 02, 03...), заголовок главы + краткое описание, разделительные линии

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered chapter list content section:
- Centered H2 heading at the top (e.g., "Table of contents" or "What you'll learn")
- A vertical list of 4-6 chapters/items:
  - Each chapter has:
    - Large chapter number (text-2xl or text-3xl, accent color, bold) — "01", "02", etc.
    - Chapter title (bold, larger text) next to or below the number
    - Short description line below the title (muted text)
  - Horizontal separators (border-t, muted) between chapters
- Numbers aligned to the left, titles indented after the number
- Generous padding between chapters (py-5 to py-6)
- Use Tailwind CSS, dark mode
- On mobile: slightly smaller numbers, full-width layout
```

![](illustrations/content/8-centered-chapter-list.svg)

**Пример макета:**
```
     H2: What you'll learn in this guide
     
 01  Getting started with the platform
     Set up your account and configure your workspace
     ──────────────────────────────────────────────
 02  Building your first project
     Create, configure, and launch your initial project
     ──────────────────────────────────────────────
 03  Advanced features and integrations
     Connect with third-party tools and automate workflows
     ──────────────────────────────────────────────
 04  Analytics and reporting
     Track performance metrics and generate custom reports
```

---

### 9. Product Hero With Split Detail Band

**Название:** Product Hero with Split Detail Band
**Источник:** TypeUI #9 (Pro)

**Параметры:**
- **Структура:** герой-баннер продукта (широкая плашка с заголовком и CTA) + ниже — 2×2 сетка деталей/фич
- **Когда использовать:** страница конкретного продукта/фичи, product detail page
- **Тип:** product hero + detail grid
- **Ключевые элементы:** Hero banner (badge + H2 + CTA), 2×2 grid of detail cards (icon + title + desc)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a product hero section with a split detail band below:
- Top: a wide hero-style banner with:
  - Background with accent color (bg-blue-50 or gradient)
  - Small badge/pill (e.g., "New feature")
  - H2 headline about the product/feature
  - Supporting subheadline
  - CTA button
  - Rounded corners (rounded-xl)
- Bottom: a 2×2 grid of detail/feature cards:
  - Each card: small colored icon, bold title, short description (1-2 lines)
  - Cards in grid grid-cols-1 md:grid-cols-2 with gap-6
  - White bg, subtle border, rounded-lg
- The hero banner and detail grid should have consistent spacing
- Use Tailwind CSS, dark mode
```

![](illustrations/content/9-product-hero-split-detail-band.svg)

**Пример макета:**
```
┌──────────────────────────────────────────────┐
│ [New feature]                                │
│ H2: Introducing AI-powered analytics         │
│ P: Get deeper insights from your data        │
│                                 [Try now →]  │
└──────────────────────────────────────────────┘

 ┌──────────────────┐  ┌──────────────────┐
 │ 🔮 Smart insights │  │ ⚡ Real-time data │
 │ AI analyzes your  │  │ See changes as    │
 │ data automatically│  │ they happen       │
 └──────────────────┘  └──────────────────┘
 ┌──────────────────┐  ┌──────────────────┐
 │ 📊 Custom reports │  │ 🔗 Integrations   │
 │ Build dashboards  │  │ Connect 50+ tools │
 │ in minutes        │  │ natively          │
 └──────────────────┘  └──────────────────┘
```

---

### 10. Editorial Hero With Split Article Content

**Название:** Editorial Hero with Split Article Content
**Источник:** TypeUI #10 (Pro)

**Параметры:**
- **Структура:** крупная featured-статья слева + список статей справа, ниже — двухколоночный текст
- **Когда использовать:** медиа-сайты, блоги, журналы, новостные платформы
- **Тип:** editorial / article grid
- **Ключевые элементы:** Featured post card (large, image + category + title), recent articles list (4 items), two-column text below

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create an editorial hero section with split article layout:
- Top section (grid grid-cols-1 lg:grid-cols-3):
  - Left (col-span-1): large featured article card with:
    - Background image or dark bg
    - Category tag (e.g., "Technology")
    - Article title (white text, bold, 2-3 lines)
    - Short excerpt
  - Right (col-span-2): list of 4 recent articles in a vertical stack:
    - Each article: title (bold), date or category
    - Subtle top border between articles
    - Clean, minimal list style
- Bottom section: two-column article text (grid-cols-2):
  - Left column: first portion of article body
  - Right column: continuation
- Use Tailwind CSS, dark mode
```

![](illustrations/content/10-editorial-hero-split-article.svg)

**Пример макета:**
```
┌──────────────────┬──────────────────────────┐
│ ┌──────────────┐ │ Article 2    May 14     │
│ │              │ │ ─────────────────────── │
│ │  Featured    │ │ Article 3    May 13     │
│ │  Image       │ │ ─────────────────────── │
│ │              │ │ Article 4    May 12     │
│ └──────────────┘ │ ─────────────────────── │
│ TECHNOLOGY       │ Article 5    May 11     │
│ The Future of    │                          │
│ AI in Design     │                          │
└──────────────────┴──────────────────────────┘
────────────────────────────────────────────────
 Column 1 text...        Column 2 text...
 Continuation of         Additional details
 the article body...     and context...
```

---

### 11. Narrative Header With Three-Card Grid

**Название:** Narrative Header with Three-Card Grid
**Источник:** TypeUI #11 (Pro)

**Параметры:**
- **Структура:** повествовательный заголовок-вступление + сетка из 3 карточек + продолжение текста
- **Когда использовать:** storytelling, кейсы, истории успеха, customer success stories
- **Тип:** narrative / card grid
- **Ключевые элементы:** H2 narrative heading, 3 cards (image + title + description), continuation text below

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a narrative content section with a three-card grid:
- A narrative-style H2 heading centered at the top (storytelling tone)
- Optional subheadline paragraph introducing the narrative
- A row of 3 cards in the middle:
  - Each card:
    - Image or illustration at the top (rounded-t-lg)
    - Card title (bold) below the image
    - Short description (1-2 lines)
  - Cards have rounded corners, shadow, white bg
  - Grid grid-cols-1 md:grid-cols-3 with gap-8
- Below the cards: continuation of the narrative text (2-3 paragraphs, full width)
- The cards serve as visual anchors/illustrations for the narrative
- Use Tailwind CSS, dark mode
- Optional: subtle hover lift effect on cards (translateY on hover)
```

![](illustrations/content/11-narrative-header-three-card-grid.svg)

**Пример макета:**
```
   H2: How ACME Corp scaled from 0 to 1M users
   P: A story of persistence, iteration, and customer focus
   
 ┌──────────┐  ┌──────────┐  ┌──────────┐
 │  Image   │  │  Image   │  │  Image   │
 │─────────│  │─────────│  │─────────│
 │  The     │  │  The     │  │  The     │
 │  Problem │  │  Pivot   │  │  Growth  │
 │  Short   │  │  Short   │  │  Short   │
 │  desc... │  │  desc... │  │  desc... │
 └──────────┘  └──────────┘  └──────────┘
   
   In the early days, the team faced significant challenges
   with their legacy infrastructure. After a strategic pivot
   in Q2 2023, they rebuilt the platform from the ground up...
```

---

### 12. Headline Bento Grid With Featured Card

**Название:** Headline Bento Grid with Featured Card
**Источник:** TypeUI #12 (Pro)

**Параметры:**
- **Структура:** заголовок + bento-сетка с одной крупной featured-карточкой и несколькими малыми
- **Когда использовать:** комбинированная подача разнородного контента, feature overview, dashboard-style
- **Тип:** bento grid / featured
- **Ключевые элементы:** H2, asymmetric bento grid, 1 large featured card (spans 2 cols) + 3-4 smaller cards, mixed content types

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a headline section with a bento grid featuring one large card:
- Centered H2 heading and subheadline at the top
- A bento grid below (asymmetric grid layout):
  - 1 large featured card spanning 2 columns and rows (col-span-2, row-span-2):
    - Background with accent color or image
    - Card title, description, and CTA button inside
    - Prominent visual treatment (gradient, shadow, or image)
  - 3-4 smaller cards filling remaining slots:
    - Each: icon, title, short description
    - Different sizes possible (some taller, some wider)
    - White bg, subtle border
  - Grid layout: grid-cols-1 md:grid-cols-3 with varying row-spans
- Cards have rounded-xl corners
- Use Tailwind CSS, dark mode
- The bento grid should feel visually balanced despite asymmetry
```

![](illustrations/content/12-headline-bento-grid-featured.svg)

**Пример макета:**
```
     H2: Everything you need to ship faster
     P: A complete platform for modern teams
     
 ┌───────────────────────────┬──────────────┐
 │                           │  ⚡ Feature 1 │
 │   FEATURED CARD           │  Short desc  │
 │   (2 cols × 2 rows)       ├──────────────┤
 │                           │  🔒 Feature 2 │
 │   H3 + Desc + CTA         │  Short desc  │
 │                           │              │
 └───────────────────────────┴──────────────┘
 ┌──────────────┬──────────────────────────┐
 │ 🚀 Feature 3 │  📊 Feature 4            │
 │ Short desc   │  Short description       │
 └──────────────┴──────────────────────────┘
```

---

## Быстрый выбор паттерна

| № | Паттерн | Тип | Best for | Лицензия |
|---|---------|-----|----------|----------|
| 1 | Split Content + Video CTA | split video | Demo-driven, explainer | Free |
| 2 | Centered Timeline | timeline | История, roadmap, процесс | Pro |
| 3 | Centered + Staggered Image Grid | gallery | Портфолио, галерея | Pro |
| 4 | Split Intro + Stat Row | split stats | About-страница, credibility | Pro |
| 5 | Two-Column Editorial | editorial | Статьи, кейсы, white papers | Pro |
| 6 | Diamond Media + Text | split media | Визуальный акцент, creative | Pro |
| 7 | Centered + Cards + Stats Bar | cards stats | Features + social proof | Pro |
| 8 | Centered Chapter List | chapter list | Гайды, how-to, документация | Pro |
| 9 | Product Hero + Detail Band | product detail | Страница фичи/продукта | Pro |
| 10 | Editorial Hero + Articles | editorial grid | Блоги, медиа, новости | Pro |
| 11 | Narrative + Three-Card Grid | narrative | Storytelling, кейсы | Pro |
| 12 | Bento Grid + Featured Card | bento grid | Feature overview, dashboard | Pro |

---

## Принципы контентных секций (чек-лист)

- [x] **Чёткая иерархия** — H2 → H3 → текст, каждый уровень визуально различим
- [x] **Сканируемость** — пользователи сканируют, а не читают; заголовки и якоря
- [x] **Визуальные якоря** — изображения, иконки, разделители направляют взгляд
- [x] **Дыхание** — достаточно отступов между смысловыми блоками (48-64px)
- [x] **Один фокус на секцию** — не пытаться сказать всё сразу
- [x] **Ритм** — чередование форматов удерживает внимание
- [x] **Адаптивность** — mobile-first, корректно на всех breakpoints
- [x] **Dark mode** — поддержка светлой и тёмной темы
- [x] **Доступность** — контраст, alt-тексты, aria-лейблы

## Flowbite-референсы (HTML/CSS примеры)

Для реализации на Tailwind CSS смотреть готовые блоки:
- https://flowbite.com/blocks/marketing/content/ — все Content-блоки с кодом
- Каждый блок можно скопировать как HTML и адаптировать под проект

## Структура иллюстраций

Нумерация SVG-файлов соответствует нумерации TypeUI для удобства кросс-референсинга.

| # | Превью | Паттерн |
|---|--------|---------|
| 1 | ![](illustrations/content/1-split-content-video-cta.svg) | Split Content + Video CTA |
| 2 | ![](illustrations/content/2-centered-timeline.svg) | Centered Timeline |
| 3 | ![](illustrations/content/3-centered-staggered-image-grid.svg) | Staggered Image Grid |
| 4 | ![](illustrations/content/4-split-intro-stat-row.svg) | Split Intro + Stat Row |
| 5 | ![](illustrations/content/5-two-column-editorial.svg) | Two-Column Editorial |
| 6 | ![](illustrations/content/6-two-column-diamond-media.svg) | Diamond Media Content |
| 7 | ![](illustrations/content/7-centered-header-card-row-stats.svg) | Card Row + Stats Bar |
| 8 | ![](illustrations/content/8-centered-chapter-list.svg) | Chapter List |
| 9 | ![](illustrations/content/9-product-hero-split-detail-band.svg) | Product Hero + Detail Band |
| 10 | ![](illustrations/content/10-editorial-hero-split-article.svg) | Editorial + Articles |
| 11 | ![](illustrations/content/11-narrative-header-three-card-grid.svg) | Narrative + Three Cards |
| 12 | ![](illustrations/content/12-headline-bento-grid-featured.svg) | Bento Grid + Featured |