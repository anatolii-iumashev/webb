# Feature Sections

**Примеры (первый экран):**
- TypeUI: https://www.typeui.sh/prompts/feature
- Flowbite: https://flowbite.com/blocks/marketing/feature/

**Источник:** TypeUI + Flowbite
**Кол-во паттернов:** 16

Секции с преимуществами и возможностями продукта. Задача: ясно показать, как продукт решает проблемы пользователя.

## Паттерны

### 1. Six-Block Feature Grid
- **Название:** Six-Block Feature Grid
- **Источник:** TypeUI #1 (Free)
- **Параметры:**
  - **Структура:** сетка 2×3 или 3×2, каждая ячейка — иконка + заголовок + описание
  - **Когда использовать:** перечисление ключевых фич
  - **Тип:** Grid-based
  - **Ключевые элементы:** иконки в едином стиле, краткие заголовки, лаконичные описания
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS feature section with a centered heading and subtitle, followed by a 2×3 responsive grid of 6 feature cards. Each card contains a small SVG icon (blue-500), a bold title, and a short muted description. On mobile, stack to 1 column. Background: white/light gray. Use rounded-xl cards with subtle shadow.
- **Иллюстрация:**
  ![](illustrations/feature/1-six-block-feature-grid.svg)
- **Пример макета:**
  ```
  [H2: Everything you need]
  [P: Subheadline]
  [Icon] [Icon] [Icon]
  [Title] [Title] [Title]
  [Desc]  [Desc]  [Desc]
  [Icon] [Icon] [Icon]
  [Title] [Title] [Title]
  [Desc]  [Desc]  [Desc]
  ```

### 2. Split Feature Card Layout
- **Название:** Split Feature Card Layout
- **Источник:** TypeUI #2 (Pro)
- **Параметры:**
  - **Структура:** две колонки — слева контент (заголовок, описание, CTA), справа карточка с фичами
  - **Когда использовать:** основной фокус на одном наборе фич
  - **Тип:** Split-layout
  - **Ключевые элементы:** крупный заголовок, accent-метка, карточки с иконками, декоративный блок справа
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS split feature section. Left side: section label (accent badge), large bold headline, description text, and feature items each with an icon and label. Right side: a decorative card with embedded mini cards showing feature previews. Use a 2-column responsive grid (stacks on mobile). Background: gray-50.
- **Иллюстрация:**
  ![](illustrations/feature/2-split-feature-card-layout.svg)
- **Пример макета:**
  ```
  [Badge: Features]                  ┌─────────────────────┐
  [H2: Powerful tools]               │  ┌───────────────┐  │
  [P: Description text...]           │  │ Feature card 1 │  │
  [Icon] Feature 1                   │  └───────────────┘  │
  [Icon] Feature 2                   │  ┌───────────────┐  │
  [Icon] Feature 3                   │  │ Feature card 2 │  │
                                     │  └───────────────┘  │
                                     └─────────────────────┘
  ```

### 3. Nine-Cell Feature Matrix
- **Название:** Nine-Cell Feature Matrix
- **Источник:** TypeUI #3 (Pro)
- **Параметры:**
  - **Структура:** матрица 3×3, плотная подача фич
  - **Когда использовать:** много фич, технический продукт
  - **Тип:** Dense grid
  - **Ключевые элементы:** компактные карточки, иконки, единая сетка
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS 3×3 feature matrix with a centered heading and subtitle. Each cell has a small colored SVG icon, a bold title, and a short description. Use a responsive grid: 3 cols on desktop, 2 on tablet, 1 on mobile. Cards: bg-white, rounded-lg, border, p-4.
- **Иллюстрация:**
  ![](illustrations/feature/3-nine-cell-feature-matrix.svg)
- **Пример макета:**
  ```
  [H2: Complete feature set]
  [P: Subheadline]
  ┌──────────┬──────────┬──────────┐
  │ [I] Title│ [I] Title│ [I] Title│
  │  Desc    │  Desc    │  Desc    │
  ├──────────┼──────────┼──────────┤
  │ [I] Title│ [I] Title│ [I] Title│
  │  Desc    │  Desc    │  Desc    │
  ├──────────┼──────────┼──────────┤
  │ [I] Title│ [I] Title│ [I] Title│
  │  Desc    │  Desc    │  Desc    │
  └──────────┴──────────┴──────────┘
  ```

### 4. Three-Column Feature Lists
- **Название:** Three-Column Feature Lists
- **Источник:** TypeUI #4 (Pro)
- **Параметры:**
  - **Структура:** три колонки со списками фич, каждая со своим заголовком категории
  - **Когда использовать:** категоризация фич по направлениям
  - **Тип:** Categorized lists
  - **Ключевые элементы:** цветные заголовки категорий, списки с иконками, разделители
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS three-column feature section. Each column has a colored category header, then a stack of feature items (icon + title + short text). Use a 3-col grid on desktop, 1 column on mobile. Color-code each category: blue, pink, green. Cards: white bg, border, rounded-lg.
- **Иллюстрация:**
  ![](illustrations/feature/4-three-column-feature-lists.svg)
- **Пример макета:**
  ```
  [H2: Solutions for every team]
  [P: Subheadline]
  ┌─ Category 1 ─┐ ┌─ Category 2 ─┐ ┌─ Category 3 ─┐
  │ [I] Feature   │ │ [I] Feature   │ │ [I] Feature   │
  │ [I] Feature   │ │ [I] Feature   │ │ [I] Feature   │
  │ [I] Feature   │ │ [I] Feature   │ │ [I] Feature   │
  └───────────────┘ └───────────────┘ └───────────────┘
  ```

### 5. Eight Feature Cards Grid
- **Название:** Eight Feature Cards Grid
- **Источник:** TypeUI #5 (Pro)
- **Параметры:**
  - **Структура:** 8 карточек в сетке 4×2 или 2×4
  - **Когда использовать:** богатый набор возможностей
  - **Тип:** Extended grid
  - **Ключевые элементы:** 8 равных карточек, иконки, заголовки, CTA внизу
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS section with a centered heading, subtitle, then a 4×2 responsive grid of 8 feature cards. Each card: rounded-lg, bg-white, border, p-5, with a blue icon, bold title, and short description. Below the grid, a centered blue CTA button "Explore All Features". Mobile: 1 column.
- **Иллюстрация:**
  ![](illustrations/feature/5-eight-feature-cards-grid.svg)
- **Пример макета:**
  ```
  [H2: Everything you need to ship faster]
  [P: Subheadline]
  ┌─────────┬─────────┬─────────┬─────────┐
  │ [I] F1  │ [I] F2  │ [I] F3  │ [I] F4  │
  ├─────────┼─────────┼─────────┼─────────┤
  │ [I] F5  │ [I] F6  │ [I] F7  │ [I] F8  │
  └─────────┴─────────┴─────────┴─────────┘
            [Explore All Features →]
  ```

### 6. Split Feature Section with Illustration
- **Название:** Split Feature Section with Illustration
- **Источник:** TypeUI #6 (Pro)
- **Параметры:**
  - **Структура:** изображение/иллюстрация в одной половине, фичи в другой
  - **Когда использовать:** визуальное объяснение продукта
  - **Тип:** Media + features split
  - **Ключевые элементы:** крупная иллюстрация/график, accent-метка, карточки фич
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS split feature section. Left half: a large illustration area (rounded-xl, blue-50 bg, placeholder for a chart/illustration SVG). Right half: accent tag, bold headline, descriptive text, then a vertical stack of 3 feature cards (white bg, border, icon + title + short text). 2-col on desktop, stack on mobile.
- **Иллюстрация:**
  ![](illustrations/feature/6-split-feature-section-with-illustration.svg)
- **Пример макета:**
  ```
  ┌─────────────────────┬──────────────────────────┐
  │                     │ [Badge: Analytics]        │
  │   [Illustration /   │ [H2: Powerful insights]   │
  │    Chart graphic]   │ ┌──────────────────────┐  │
  │                     │ │ [I] Real-time data   │  │
  │                     │ │ [I] Custom reports   │  │
  │                     │ │ [I] Team sharing     │  │
  │                     │ └──────────────────────┘  │
  └─────────────────────┴──────────────────────────┘
  ```

### 7. Centered Two-Feature Grid
- **Название:** Centered Two-Feature Grid
- **Источник:** TypeUI #7 (Pro)
- **Параметры:**
  - **Структура:** две крупные карточки фич рядом, центрированные
  - **Когда использовать:** два главных преимущества
  - **Тип:** Dual showcase
  - **Ключевые элементы:** две равноразмерные карточки, крупные иконки, CTA в каждой
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS centered section with a heading and subtitle, then 2 large feature cards side by side. Each card: rounded-2xl, bg-white, border, p-8, large colored icon (circle bg), bold title, description, and a colored "Learn more" button. Cards use different accent colors (blue and green). Mobile: stack.
- **Иллюстрация:**
  ![](illustrations/feature/7-centered-two-feature-grid.svg)
- **Пример макета:**
  ```
            [H2: Two ways to get started]
            [P: Subheadline]
     ┌─────────────────┐  ┌─────────────────┐
     │      (●)        │  │      (●)        │
     │   For Teams     │  │  For Individuals│
     │   Description   │  │   Description   │
     │  [Learn more →] │  │  [Learn more →] │
     └─────────────────┘  └─────────────────┘
  ```

### 8. Split Feature Intro with Card Rows
- **Название:** Split Feature Intro with Card Rows
- **Источник:** TypeUI #8 (Pro)
- **Параметры:**
  - **Структура:** вступление слева, ряды карточек фич справа
  - **Когда использовать:** асимметричная подача
  - **Тип:** Asymmetric split
  - **Ключевые элементы:** широкий левый блок с текстом, стопка горизонтальных карточек справа
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS asymmetric feature section. Left column (narrower): accent badge, large headline, descriptive paragraph. Right column (wider): 3 horizontal feature cards stacked vertically, each with a colored icon, title, and description. Cards: bg-white, border, rounded-lg, hover:shadow-md. 2-col on desktop, stack on mobile.
- **Иллюстрация:**
  ![](illustrations/feature/8-split-feature-intro-with-card-rows.svg)
- **Пример макета:**
  ```
  ┌────────────────────┬───────────────────────────┐
  │ [Badge: Platform]  │ ┌───────────────────────┐ │
  │ [H2: Built for     │ │ [I] Feature 1 ...desc │ │
  │  scale]            │ └───────────────────────┘ │
  │ [P: Description    │ ┌───────────────────────┐ │
  │  text spanning     │ │ [I] Feature 2 ...desc │ │
  │  multiple lines]   │ └───────────────────────┘ │
  │                    │ ┌───────────────────────┐ │
  │                    │ │ [I] Feature 3 ...desc │ │
  │                    │ └───────────────────────┘ │
  └────────────────────┴───────────────────────────┘
  ```

### 9. Asymmetric Feature Bento Grid
- **Название:** Asymmetric Feature Bento Grid
- **Источник:** TypeUI #9 (Pro)
- **Параметры:**
  - **Структура:** bento-сетка разного размера — крупные и мелкие карточки
  - **Когда использовать:** современный дизайн, Apple-стиль
  - **Тип:** Bento grid
  - **Ключевые элементы:** карточки разного размера, крупная карточка-герой, мелкие акцентные карточки
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS bento grid feature section. Use CSS grid with varying spans: one large card spanning 2 cols and 2 rows, two medium cards (1 col, 1 row each), and one wide card spanning 2 cols at the bottom. Each card: bg-white, rounded-2xl, border, p-6, with icon, title, and description. The large card has extra visual emphasis (subtle gradient bg or larger icon). Responsive: single column on mobile.
- **Иллюстрация:**
  ![](illustrations/feature/9-asymmetric-feature-bento-grid.svg)
- **Пример макета:**
  ```
  ┌───────────────────────┬─────────────────┐
  │                       │ ┌─────────────┐ │
  │   Large Hero Feature  │ │ Small Card 1│ │
  │   (2×2 span)          │ └─────────────┘ │
  │                       │ ┌─────────────┐ │
  │                       │ │ Small Card 2│ │
  │                       │ └─────────────┘ │
  ├───────────────────────┴─────────────────┤
  │         Wide Feature Card (2×1)         │
  └─────────────────────────────────────────┘
  ```

### 10. Two-Column Feature List with CTA
- **Название:** Two-Column Feature List with CTA
- **Источник:** TypeUI #10 (Pro)
- **Параметры:**
  - **Структура:** два столбца фич + CTA внизу
  - **Когда использовать:** прямой путь к конверсии
  - **Тип:** Two-column list
  - **Ключевые элементы:** два столбца по 3 фичи, цветной CTA-баннер/кнопка внизу
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS feature section with a centered heading, two-column grid of feature items (3 per column, each with icon + title + description), and a full-width blue CTA banner at the bottom with text and a rounded button. Cards: hover:bg-gray-50, rounded-lg, p-3. Mobile: single column.
- **Иллюстрация:**
  ![](illustrations/feature/10-two-column-feature-list-with-cta.svg)
- **Пример макета:**
  ```
  [H2: Why choose us]
  ┌──────────────────┬──────────────────┐
  │ [I] Feature A    │ [I] Feature D    │
  │ [I] Feature B    │ [I] Feature E    │
  │ [I] Feature C    │ [I] Feature F    │
  └──────────────────┴──────────────────┘
  ┌──────────────────────────────────────┐
  │    Ready to start?  [Get Started →]  │
  └──────────────────────────────────────┘
  ```

### 11. Alternating Split Features with Diamond Media
- **Название:** Alternating Split Features with Diamond Media
- **Источник:** TypeUI #11 (Pro)
- **Параметры:**
  - **Структура:** чередующиеся секции: текст слева → медиа справа → медиа слева → текст справа
  - **Когда использовать:** пошаговое объяснение, storytelling
  - **Тип:** Alternating rows
  - **Ключевые элементы:** 3+ чередующихся ряда, каждый с иллюстрацией и текстом, нумерация или иконки шагов
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS alternating feature section with 3 rows. Odd rows: text content (badge, heading, description, step icon) on the left, illustration placeholder (blue-50 rounded-xl bg) on the right. Even rows: reversed — illustration on the left, text on the right. Each row is a 2-col responsive grid with gap-12, py-16. Mobile: text then illustration for all rows.
- **Иллюстрация:**
  ![](illustrations/feature/11-alternating-split-features-with-diamond-media.svg)
- **Пример макета:**
  ```
  ┌────────────────────┬─────────────────────┐
  │ [Badge: Step 1]    │                     │
  │ [H3: Connect data] │  [Illustration A]   │
  │ [P: Description]   │                     │
  └────────────────────┴─────────────────────┘
  ┌────────────────────┬─────────────────────┐
  │                    │ [Badge: Step 2]     │
  │ [Illustration B]   │ [H3: Analyze]       │
  │                    │ [P: Description]    │
  └────────────────────┴─────────────────────┘
  ┌────────────────────┬─────────────────────┐
  │ [Badge: Step 3]    │                     │
  │ [H3: Share results]│ [Illustration C]    │
  │ [P: Description]   │                     │
  └────────────────────┴─────────────────────┘
  ```

### 12. Segmented Feature Cards with Layered UI Mockups
- **Название:** Segmented Feature Cards with Layered UI Mockups
- **Источник:** TypeUI #12 (Pro)
- **Параметры:**
  - **Структура:** сегментированные карточки + мокапы интерфейса
  - **Когда использовать:** SaaS с визуальным UI
  - **Тип:** Segmented showcase
  - **Ключевые элементы:** табы/сегменты переключения, мокап UI слева, карточки фич справа
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS segmented feature section. Top: pill-style segment tabs (Product, Engineering, Design). Below: split layout — left side shows a layered UI mockup card (dark header bar, content rows) with bg-gray-900 header and several content blocks; right side shows a vertical stack of 3 feature cards with icons. Use rounded-xl, border, white bg cards. Mobile: stack everything.
- **Иллюстрация:**
  ![](illustrations/feature/12-segmented-feature-cards-with-layered-ui-mockups.svg)
- **Пример макета:**
  ```
          [Product] [Engineering] [Design]
  ┌─────────────────────┬──────────────────────┐
  │  ┌───────────────┐  │ ┌──────────────────┐ │
  │  │ ●●● UI Header │  │ │ [I] Live preview │ │
  │  │ ───────────── │  │ └──────────────────┘ │
  │  │ Content rows  │  │ ┌──────────────────┐ │
  │  │ ───────────── │  │ │ [I] Components   │ │
  │  │ [CTA button]  │  │ └──────────────────┘ │
  │  └───────────────┘  │ ┌──────────────────┐ │
  │                     │ │ [I] Export code  │ │
  │                     │ └──────────────────┘ │
  └─────────────────────┴──────────────────────┘
  ```

### 13. Dashboard Showcase with Feature Stack
- **Название:** Dashboard Showcase with Feature Stack
- **Источник:** TypeUI #13 (Pro)
- **Параметры:**
  - **Структура:** крупный скриншот дашборда + стек фич сбоку
  - **Когда использовать:** аналитические и dashboard-продукты
  - **Тип:** Dashboard + features
  - **Ключевые элементы:** крупное изображение дашборда с графиками, стек карточек фич, CTA
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS dashboard showcase section. Left side: a large UI mockup card with a dark header bar, a chart area with line/bar graphics, and table rows. Right side: accent badge, heading, and a vertical stack of 4 feature cards with icons. Below the stack, a blue CTA button "View dashboard". Use rounded-xl, shadow-lg for the mockup. Mobile: mockup first, then features.
- **Иллюстрация:**
  ![](illustrations/feature/13-dashboard-showcase-with-feature-stack.svg)
- **Пример макета:**
  ```
  ┌──────────────────────────────┬──────────────────────┐
  │ ┌──────────────────────────┐ │ [Badge: Analytics]   │
  │ │ ⚫⚫⚫ Dashboard Header  │ │ [H2: Real-time data] │
  │ │ ┌──────────┬───────────┐ │ │ ┌────────────────┐   │
  │ │ │ Chart    │ Mini stats│ │ │ │ [I] Live data  │   │
  │ │ │ area     │ ● ● ● ●   │ │ │ └────────────────┘   │
  │ │ │ ╱╲ ╱╲   │           │ │ │ ┌────────────────┐   │
  │ │ │ ╲╱ ╲╱   │           │ │ │ │ [I] Reports    │   │
  │ │ └──────────┴───────────┘ │ │ └────────────────┘   │
  │ │ ─────────────────────── │ │ │ ┌────────────────┐   │
  │ │ Table row 1              │ │ │ │ [I] Alerts     │   │
  │ │ Table row 2              │ │ │ └────────────────┘   │
  │ │ Table row 3              │ │ │ [View dashboard →]  │
  │ └──────────────────────────┘ │                      │
  └──────────────────────────────┴──────────────────────┘
  ```

### 14. Crosshair Feature Grid
- **Название:** Crosshair Feature Grid
- **Источник:** TypeUI #14 (Pro)
- **Параметры:**
  - **Структура:** центральный элемент + фичи по четырём сторонам (крест)
  - **Когда использовать:** продукт-платформа, экосистема
  - **Тип:** Hub-and-spoke
  - **Ключевые элементы:** центральный хаб с названием продукта, 4 карточки вокруг, соединительные линии
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS crosshair feature grid. Center: a large rounded-2xl blue-600 card with the platform/product name. Surrounding it on 4 sides (top, right, bottom, left), position 4 feature cards with icons, titles, and descriptions. Use dashed connecting lines (CSS borders or SVG) from the center to each card. Cards: bg-white, border, rounded-xl, p-4. On mobile, show as a vertical stack with the center card first.
- **Иллюстрация:**
  ![](illustrations/feature/14-crosshair-feature-grid.svg)
- **Пример макета:**
  ```
               ┌─────────────────┐
               │ [I] Integrations│
               │    Description  │
               └───────┬─────────┘
                       │
  ┌─────────────────┐  │  ┌─────────────────┐
  │ [I] Security    │──┼──│ [I] Performance │
  │    Description  │  │  │    Description  │
  └─────────────────┘  │  └─────────────────┘
                 ┌─────┴─────┐
                 │   YOUR    │
                 │  PLATFORM │
                 └─────┬─────┘
                       │
               ┌───────┴─────────┐
               │ [I] Scalability │
               │    Description  │
               └─────────────────┘
  ```

### 15. Three Feature Showcase Cards
- **Название:** Three Feature Showcase Cards
- **Источник:** TypeUI #15 (Pro)
- **Параметры:**
  - **Структура:** три крупные карточки с детальным описанием
  - **Когда использовать:** фокус на трёх главных возможностях
  - **Тип:** Trio showcase
  - **Ключевые элементы:** 3 равноразмерные карточки, крупные иконки в цветных кругах, CTA в каждой
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS three-card showcase section with a centered heading and subtitle. Below: 3 large feature cards in a responsive row (3-col desktop, 1-col mobile). Each card: rounded-2xl, bg-white, border, p-8, with a large circle-bg icon area (different colors: blue, green, amber), bold title, multi-line description, and a colored "Explore" button at the bottom. Add hover:shadow-lg transition.
- **Иллюстрация:**
  ![](illustrations/feature/15-three-feature-showcase-cards.svg)
- **Пример макета:**
  ```
         [H2: Everything you need to build]
         [P: Subheadline]
  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
  │              │ │              │ │              │
  │    ( ● )     │ │    ( ● )     │ │    ( ● )     │
  │              │ │              │ │              │
  │  Feature A   │ │  Feature B   │ │  Feature C   │
  │  Description │ │  Description │ │  Description │
  │  lines...    │ │  lines...    │ │  lines...    │
  │              │ │              │ │              │
  │ [Explore →]  │ │ [Explore →]  │ │ [Explore →]  │
  └──────────────┘ └──────────────┘ └──────────────┘
  ```

### 16. Split Media Band with Numbered Features
- **Название:** Split Media Band with Numbered Features
- **Источник:** TypeUI #16 (Pro)
- **Параметры:**
  - **Структура:** полоса с медиа + нумерованный список фич
  - **Когда использовать:** пошаговая презентация
  - **Тип:** Numbered list + media
  - **Ключевые элементы:** иллюстрация/медиа слева, нумерованные фичи справа, финальный CTA
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a Tailwind CSS split section. Left: a media band (rounded-xl, blue-50 bg) with layered illustration cards. Right: accent badge, heading, then 3 numbered feature items (each with a blue number badge, title, description) stacked vertically. Below the list, a blue CTA button "Start free trial →". 2-col responsive grid, mobile: media then features.
- **Иллюстрация:**
  ![](illustrations/feature/16-split-media-band-with-numbered-features.svg)
- **Пример макета:**
  ```
  ┌─────────────────────┬──────────────────────────┐
  │                     │ [Badge: How it works]     │
  │  ┌───────────────┐  │ [H2: Get started in      │
  │  │  Media card   │  │      minutes]            │
  │  │  (illustration│  │ ┌──────────────────────┐  │
  │  │   or graphic) │  │ │ ① Connect your data  │  │
  │  └───────────────┘  │ └──────────────────────┘  │
  │                     │ ┌──────────────────────┐  │
  │  ┌───────────────┐  │ │ ② Customize dashboard│  │
  │  │  Secondary    │  │ └──────────────────────┘  │
  │  │  media card   │  │ ┌──────────────────────┐  │
  │  └───────────────┘  │ │ ③ Share with team    │  │
  │                     │ └──────────────────────┘  │
  │                     │ ┌──────────────────────┐  │
  │                     │ │ [Start free trial →] │  │
  │                     │ └──────────────────────┘  │
  └─────────────────────┴──────────────────────────┘
  ```

## Принципы

- **Benefit > Feature** — показывать пользу, не просто функциональность
- **Иконки** — узнаваемые, единый стиль
- **Правило трёх** — оптимально 3-6 фич в герое/основной секции
- **Одна идея на карточку** — не смешивать

## Сводная таблица

| # | Название | Источник | Тип | Превью |
|---|----------|----------|-----|--------|
| 1 | Six-Block Feature Grid | TypeUI #1 (Free) | Grid-based | ![](illustrations/feature/1-six-block-feature-grid.svg) |
| 2 | Split Feature Card Layout | TypeUI #2 (Pro) | Split-layout | ![](illustrations/feature/2-split-feature-card-layout.svg) |
| 3 | Nine-Cell Feature Matrix | TypeUI #3 (Pro) | Dense grid | ![](illustrations/feature/3-nine-cell-feature-matrix.svg) |
| 4 | Three-Column Feature Lists | TypeUI #4 (Pro) | Categorized lists | ![](illustrations/feature/4-three-column-feature-lists.svg) |
| 5 | Eight Feature Cards Grid | TypeUI #5 (Pro) | Extended grid | ![](illustrations/feature/5-eight-feature-cards-grid.svg) |
| 6 | Split Feature Section with Illustration | TypeUI #6 (Pro) | Media + features split | ![](illustrations/feature/6-split-feature-section-with-illustration.svg) |
| 7 | Centered Two-Feature Grid | TypeUI #7 (Pro) | Dual showcase | ![](illustrations/feature/7-centered-two-feature-grid.svg) |
| 8 | Split Feature Intro with Card Rows | TypeUI #8 (Pro) | Asymmetric split | ![](illustrations/feature/8-split-feature-intro-with-card-rows.svg) |
| 9 | Asymmetric Feature Bento Grid | TypeUI #9 (Pro) | Bento grid | ![](illustrations/feature/9-asymmetric-feature-bento-grid.svg) |
| 10 | Two-Column Feature List with CTA | TypeUI #10 (Pro) | Two-column list | ![](illustrations/feature/10-two-column-feature-list-with-cta.svg) |
| 11 | Alternating Split Features with Diamond Media | TypeUI #11 (Pro) | Alternating rows | ![](illustrations/feature/11-alternating-split-features-with-diamond-media.svg) |
| 12 | Segmented Feature Cards with Layered UI Mockups | TypeUI #12 (Pro) | Segmented showcase | ![](illustrations/feature/12-segmented-feature-cards-with-layered-ui-mockups.svg) |
| 13 | Dashboard Showcase with Feature Stack | TypeUI #13 (Pro) | Dashboard + features | ![](illustrations/feature/13-dashboard-showcase-with-feature-stack.svg) |
| 14 | Crosshair Feature Grid | TypeUI #14 (Pro) | Hub-and-spoke | ![](illustrations/feature/14-crosshair-feature-grid.svg) |
| 15 | Three Feature Showcase Cards | TypeUI #15 (Pro) | Trio showcase | ![](illustrations/feature/15-three-feature-showcase-cards.svg) |
| 16 | Split Media Band with Numbered Features | TypeUI #16 (Pro) | Numbered list + media | ![](illustrations/feature/16-split-media-band-with-numbered-features.svg) |
