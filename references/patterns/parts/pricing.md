# Pricing Sections

**Примеры (первый экран):**
- TypeUI: https://www.typeui.sh/prompts/pricing
- Flowbite: https://flowbite.com/blocks/marketing/pricing/

**Источник:** TypeUI + Flowbite
**Кол-во паттернов:** 20

Ценообразование — одна из самых важных секций для конверсии. Задача: ясно представить планы, выделить лучший вариант и снять возражения.

## Паттерны

### 1. Three Pricing Cards

- **Название:** Three Pricing Cards
- **Источник:** TypeUI #1 (Free)
- **Параметры:**
  - **Структура:** три карточки тарифов в ряд, каждая с ценой, списком фич и CTA
  - **Когда использовать:** стандартный SaaS с 3 тарифами
  - **Тип:** cards-row
  - **Ключевые элементы:** название плана, цена, period, список фич (check-иконки), CTA-кнопка, разделитель или фон карточки
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a pricing section with three horizontal cards using Tailwind CSS. Starter plan ($9/mo, 5 features), Pro plan ($29/mo, 15 features, highlighted as recommended with a "Popular" badge and distinct background/border), Enterprise plan (Custom pricing, unlimited features). Each card includes plan name, price, feature list with check icons, and a CTA button. Use a centered H2 heading "Pricing Plans" and a subheadline above the cards. Cards should be equal height with subtle shadows. The recommended card should be slightly elevated or use a primary color accent.
- **Иллюстрация:**
  ![](illustrations/pricing/1-three-pricing-cards.svg)
- **Пример макета:**
  ```
  [H2: Pricing]
  [P: Subheadline]
  [Card: Starter] [Card: Pro ★] [Card: Enterprise]
    $9/mo            $29/mo            Custom
    5 features       15 features       Unlimited
    [CTA btn]        [CTA btn]         [CTA btn]
  ```

### 2. Featured Middle Pricing Card

- **Название:** Featured Middle Pricing Card
- **Источник:** TypeUI #2 (Pro)
- **Параметры:**
  - **Структура:** три карточки, центральная — выделена цветом/размером с бейджем "Popular"
  - **Когда использовать:** направить пользователя к целевому тарифу
  - **Тип:** cards-row-featured
  - **Ключевые элементы:** центральная карточка крупнее, контрастный фон, бейдж "Most Popular", тень/подъём, scale-эффект
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a three-card pricing section using Tailwind CSS where the middle card is visually featured. The middle card should be slightly taller, use a primary gradient background, have a "Most Popular" badge at the top, and cast a stronger shadow. Side cards use a white/subtle background. Each card contains plan name, monthly price, feature list with checkmarks, and a CTA button. The featured card's CTA uses a solid fill while side cards use outline style. Center the heading "Choose Your Plan" above the cards.
- **Иллюстрация:**
  ![](illustrations/pricing/2-featured-middle-pricing-card.svg)
- **Пример макета:**
  ```
  [H2: Choose Your Plan]
  [P: Subheadline]
  [Card: Basic]  [Card: Pro ★ Popular ★]  [Card: Enterprise]
     $19/mo              $49/mo                  $99/mo
     [Outline btn]       [Solid btn]             [Outline btn]
  ```

### 3. Pricing Table with Billing Toggle

- **Название:** Pricing Table with Billing Toggle
- **Источник:** TypeUI #3 (Pro)
- **Параметры:**
  - **Структура:** таблица с переключателем monthly/yearly, столбцы — тарифы, строки — фичи
  - **Когда использовать:** много тарифов и фич для сравнения
  - **Тип:** table-toggle
  - **Ключевые элементы:** toggle switch (monthly/yearly), yearly discount badge (save 20%), строки фич с check/x/—, sticky header, zebra-striping
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a pricing comparison table with a monthly/yearly billing toggle using Tailwind CSS. Place a styled toggle switch centered above the table with "Monthly" and "Yearly" labels; show "Save 20%" badge next to Yearly. The table has columns for each plan (Starter, Pro, Business, Enterprise) and rows for each feature category. Prices update dynamically concept (show both via JS comment or data-attributes). Use checkmark (✓), cross (✗), and dash (—) icons for feature availability. Highlight the Pro column with a subtle background. Include a CTA row at the bottom of each column.
- **Иллюстрация:**
  ![](illustrations/pricing/3-pricing-table-billing-toggle.svg)
- **Пример макета:**
  ```
  [Monthly ◉——○ Yearly]  Save 20% with yearly
  ┌──────────────┬─────────┬─────────┬──────────┐
  │ Feature      │ Starter │  Pro ★  │ Business │
  ├──────────────┼─────────┼─────────┼──────────┤
  │ Users        │    5    │   20    │    50    │
  │ Storage      │  10 GB  │ 100 GB  │  500 GB  │
  │ API access   │    —    │    ✓    │    ✓     │
  │ Support      │  Email  │  Chat   │ Priority │
  ├──────────────┼─────────┼─────────┼──────────┤
  │ Price/yr     │ $8/mo   │ $24/mo  │ $60/mo   │
  │ CTA          │ [Start] │ [Try]   │[Contact] │
  └──────────────┴─────────┴─────────┴──────────┘
  ```

### 4. Two Pricing Cards with Highlighted Plan

- **Название:** Two Pricing Cards with Highlighted Plan
- **Источник:** TypeUI #4 (Pro)
- **Параметры:**
  - **Структура:** две карточки, одна выделена (рекомендована)
  - **Когда использовать:** простой выбор из двух опций
  - **Тип:** two-cards-highlighted
  - **Ключевые элементы:** две карточки side-by-side, бейдж "Recommended" на одной, разный стиль CTA (solid vs outline), сравнение фич между планами
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a two-card pricing section using Tailwind CSS. Left card: "Hobby" plan ($12/mo, for individuals), right card: "Pro" plan ($35/mo, for teams, highlighted with "Recommended" badge). Each card shows plan name, price, a short description, feature list with check icons, and a CTA button. The recommended card uses a subtle accent border/background and a filled CTA button, while the other uses an outline button. Add a centered heading "Simple Pricing" and subheadline. Ensure both cards are equal height.
- **Иллюстрация:**
  ![](illustrations/pricing/4-two-pricing-cards-highlighted.svg)
- **Пример макета:**
  ```
  [H2: Simple Pricing]
  [P: Choose the plan that fits your needs]
  [Card: Hobby]          [Card: Pro ★ Recommended ★]
    $12/mo                  $35/mo
    For individuals         For teams
    ✓ 5 projects            ✓ Unlimited projects
    ✓ Basic analytics       ✓ Advanced analytics
    [Outline CTA]           [Solid CTA]
  ```

### 5. Split Pricing Card with Feature Grid

- **Название:** Split Pricing Card with Feature Grid
- **Источник:** TypeUI #5 (Pro)
- **Параметры:**
  - **Структура:** слева цена + CTA, справа сетка фич
  - **Когда использовать:** один тариф с детальным описанием
  - **Тип:** split-grid
  - **Ключевые элементы:** левая панель с ценой/CTA (sticky), правая сетка 2×N фич с иконками, единый план, акцент на ценность
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a split pricing layout using Tailwind CSS for a single plan. Left panel (sticky, ~40% width): large price display "$49/mo", short description, CTA button, "No credit card required" note. Right panel (~60% width): 2-column feature grid with icons — each item has an SVG icon, bold title, and short description. Features include: Unlimited Projects, 500GB Storage, Priority Support, Team Collaboration, API Access, Advanced Analytics, Custom Reports, SSO. Use a clean, modern aesthetic with generous whitespace.
- **Иллюстрация:**
  ![](illustrations/pricing/5-split-pricing-card-feature-grid.svg)
- **Пример макета:**
  ```
  ┌──────────────────────┬──────────────────────────┐
  │                      │  Feature Grid (2 cols)   │
  │   $49/mo             │  [icon] Unlimited Proj   │
  │   Everything you     │  [icon] 500GB Storage    │
  │   need to scale      │  [icon] Priority Support │
  │                      │  [icon] Team Collab      │
  │   [Get Started →]    │  [icon] API Access       │
  │   No CC required     │  [icon] Advanced Reports │
  │                      │  ...                     │
  └──────────────────────┴──────────────────────────┘
  ```

### 6. Pricing Comparison Table

- **Название:** Pricing Comparison Table
- **Источник:** TypeUI #6 (Pro)
- **Параметры:**
  - **Структура:** полноценная сравнительная таблица: фича есть/нет/ограничена
  - **Когда использовать:** сложные продукты, enterprise
  - **Тип:** comparison-table
  - **Ключевые элементы:** группировка фич по категориям, иконки check/cross/dash, sticky header, CTA-ряд внизу, возможно — раскрывающиеся секции
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a full-feature comparison table using Tailwind CSS for an enterprise SaaS product. Plans: Free, Starter ($15/mo), Professional ($49/mo), Enterprise (Custom). Group features into categories: "Core Features", "Collaboration", "Security", "Support". Use ✓ for included, — for not included, and "Limited" text for partial access. The Professional column should be highlighted. Each plan column ends with a CTA button row. Use alternating row backgrounds and a sticky table header. Add a "Compare Plans" heading.
- **Иллюстрация:**
  ![](illustrations/pricing/6-pricing-comparison-table.svg)
- **Пример макета:**
  ```
  ┌──────────────────┬──────┬─────────┬───────┬────────────┐
  │ Feature          │ Free │ Starter │ Pro ★ │ Enterprise │
  ├──────────────────┼──────┼─────────┼───────┼────────────┤
  │ Core Features    │      │         │       │            │
  │   Projects       │  1   │   10    │   ∞   │     ∞      │
  │   Storage        │ 1GB  │  50GB   │ 500GB │  Custom    │
  ├──────────────────┼──────┼─────────┼───────┼────────────┤
  │ Collaboration    │      │         │       │            │
  │   Team members   │  —   │    5    │  20   │     ∞      │
  │   Roles          │  —   │  Basic  │  Full │   Full     │
  ├──────────────────┼──────┼─────────┼───────┼────────────┤
  │ CTA              │[Sign]│[Start]  │[Try]  │[Contact]   │
  └──────────────────┴──────┴─────────┴───────┴────────────┘
  ```

### 7. Four Pricing Cards with Enterprise Option

- **Название:** Four Pricing Cards with Enterprise Option
- **Источник:** TypeUI #7 (Pro)
- **Параметры:**
  - **Структура:** 4 карточки (3 стандартных + Enterprise "Contact us")
  - **Когда использовать:** продукт с enterprise-сегментом
  - **Тип:** four-cards-enterprise
  - **Ключевые элементы:** 3 стандартные карточки с фиксированной ценой, 4-я — "Enterprise" с "Contact Sales", отличается стилем (outline/dashed border), иконка здания/организации
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a four-card pricing section using Tailwind CSS. Three standard cards: "Starter" ($19/mo), "Professional" ($49/mo, highlighted with "Popular" badge), "Business" ($99/mo). The fourth card is "Enterprise" with "Let's talk" instead of a price, a building/office icon, and a "Contact Sales" CTA. Use a 4-column grid on desktop, 2×2 on tablet, stacked on mobile. The Enterprise card should have a dashed or differently styled border. Center the heading "Plans for Every Stage" above.
- **Иллюстрация:**
  ![](illustrations/pricing/7-four-pricing-cards-enterprise.svg)
- **Пример макета:**
  ```
  [H2: Plans for Every Stage]
  [Card: Starter] [Card: Pro ★Popular★] [Card: Business] [Card: Enterprise]
      $19/mo            $49/mo               $99/mo           Let's talk
      [CTA]             [CTA]                [CTA]            [Contact Sales]
  ```

### 8. Tabbed Pricing Card

- **Название:** Tabbed Pricing Card
- **Источник:** TypeUI #8 (Pro)
- **Параметры:**
  - **Структура:** табы для переключения между категориями тарифов (по юзкейсам)
  - **Когда использовать:** продукт для разных сегментов (индивидуалы/команды/компании)
  - **Тип:** tabbed-cards
  - **Ключевые элементы:** табы-переключатели над карточками, плавная анимация смены, разные наборы планов под каждый таб, активный таб подчёркнут
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a tabbed pricing section using Tailwind CSS with three tabs: "Individuals", "Teams", "Enterprise". Each tab reveals a different set of pricing cards. Use pill-style tabs centered above the cards. The active tab has a filled background, inactive tabs are outlined. For "Individuals": two cards (Free, Pro $12/mo). For "Teams": three cards (Starter $29/mo, Growth $59/mo, Scale $99/mo). For "Enterprise": one card with custom pricing and a "Contact us" CTA. Add smooth opacity transitions between tab switches. Include a heading "Pricing for everyone".
- **Иллюстрация:**
  ![](illustrations/pricing/8-tabbed-pricing-card.svg)
- **Пример макета:**
  ```
  [H2: Pricing for everyone]
  [Tab: Individuals ●] [Tab: Teams ○] [Tab: Enterprise ○]
  ─────────────────────────────────────────────────────
  [Card: Free]          [Card: Pro]
    $0/mo                 $12/mo
    [Get Started]         [Subscribe]
  ```

### 9. Pricing Table with Filters

- **Название:** Pricing Table with Filters
- **Источник:** TypeUI #9 (Pro)
- **Параметры:**
  - **Структура:** фильтры по фичам/объёму поверх таблицы цен
  - **Когда использовать:** гибкое ценообразование по использованию
  - **Тип:** table-filters
  - **Ключевые элементы:** фильтры-переключатели (напр. "Show only: API / Storage / Support"), динамическое выделение ячеек таблицы, план подстраивается под выбор
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a pricing table with feature filters using Tailwind CSS. Above the table, place filter toggle buttons: "All Features", "API & Integrations", "Storage & Data", "Support & SLAs". When a filter is active, highlight relevant rows in the table with a subtle accent background. Plans: Free, Growth ($25/mo), Business ($65/mo), Enterprise (Custom). Feature rows include: API calls/month, Storage limit, Integration count, Support type, SLA uptime, SSO, Audit logs. Use check/cross/dash icons. The Growth column is the recommended plan with a light highlight.
- **Иллюстрация:**
  ![](illustrations/pricing/9-pricing-table-filters.svg)
- **Пример макета:**
  ```
  [Filters: ● All  ○ API  ○ Storage  ○ Support]
  ┌─────────────────┬──────┬─────────┬──────────┬────────────┐
  │ Feature         │ Free │ Growth★ │ Business │ Enterprise │
  ├─────────────────┼──────┼─────────┼──────────┼────────────┤
  │ API calls/mo    │ 1K   │  50K    │  500K    │  Custom    │
  │ Storage         │ 1GB  │  25GB   │  250GB   │  Custom    │
  │ ...             │      │         │          │            │
  └─────────────────┴──────┴─────────┴──────────┴────────────┘
  ```

### 10. Split Benefits and Pricing

- **Название:** Split Benefits and Pricing
- **Источник:** TypeUI #10 (Pro)
- **Параметры:**
  - **Структура:** левая колонка — преимущества/ценность, правая — цены
  - **Когда использовать:** обосновать ценность перед показом цены
  - **Тип:** split-benefits
  - **Ключевые элементы:** левая сторона — иконки + заголовки + описания ценности (3-4 пункта), правая — карточки тарифов, визуальный баланс
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a split pricing layout using Tailwind CSS. Left column (~45%): "Why choose us" section with 4 value propositions — each has an SVG icon, bold title, and short description (e.g., "No Hidden Fees — Transparent pricing, pay only for what you use"). Right column (~55%): pricing cards — "Starter" ($19/mo) and "Professional" ($49/mo, highlighted with "Best Value" badge). Use a vertical divider between columns. Cards should be stacked vertically on the right. Heading: "Transparent pricing, real value".
- **Иллюстрация:**
  ![](illustrations/pricing/10-split-benefits-pricing.svg)
- **Пример макета:**
  ```
  ┌─────────────────────────┬──────────────────┐
  │ Why choose us           │                  │
  │                         │ [Card: Starter]  │
  │ [icon] No Hidden Fees   │   $19/mo         │
  │ Transparent pricing...  │   [CTA]          │
  │                         │                  │
  │ [icon] Scale as You Go  │ [Card: Pro ★]    │
  │ Flexible plans...       │   $49/mo         │
  │                         │   [CTA]          │
  │ [icon] 24/7 Support     │                  │
  │ Always here to help...  │                  │
  └─────────────────────────┴──────────────────┘
  ```

### 11. Pricing Cards with Seat Slider

- **Название:** Pricing Cards with Seat Slider
- **Источник:** TypeUI #11 (Pro)
- **Параметры:**
  - **Структура:** карточки + слайдер количества мест/пользователей, цена динамическая
  - **Когда использовать:** per-seat pricing
  - **Тип:** cards-seat-slider
  - **Ключевые элементы:** range slider с текущим значением, динамическая цена = seats × per-seat-price, подсветка цены при изменении, метки на слайдере (5, 10, 25, 50, 100+)
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a pricing section with a seat slider using Tailwind CSS. At the top: a range slider (1–100 seats) with tick marks at 1, 5, 10, 25, 50, 100. Below: pricing cards for two plans — "Pro" ($15/seat/mo) and "Enterprise" ($30/seat/mo). The displayed price updates dynamically: "5 seats × $15 = $75/mo". The Pro card is recommended with a "Popular" badge. Each card shows: per-seat price, total price (updates with slider), feature list, and CTA. Add a heading "Pay for what you need" and a note "All prices in USD, billed monthly".
- **Иллюстрация:**
  ![](illustrations/pricing/11-pricing-cards-seat-slider.svg)
- **Пример макета:**
  ```
  [H2: Pay for what you need]
  [Team size: ●━━━━━━━○ 25 seats]
  
  [Card: Pro ★Popular★]          [Card: Enterprise]
    $15/seat/mo                    $30/seat/mo
    25 × $15 = $375/mo            25 × $30 = $750/mo
    ✓ Advanced features            ✓ Everything in Pro
    ✓ Priority support             ✓ SSO + Audit logs
    [Start free trial]             [Contact sales]
  ```

### 12. Selectable Pricing Cards with Plan Picker

- **Название:** Selectable Pricing Cards with Plan Picker
- **Источник:** TypeUI #12 (Pro)
- **Параметры:**
  - **Структура:** карточки как radio-кнопки, выбор плана подсвечивается
  - **Когда использовать:** интерактивный выбор тарифа
  - **Тип:** selectable-cards
  - **Ключевые элементы:** карточки с radio-индикатором (точка/галочка), выделение выбранной (border + фон), единая CTA-кнопка внизу («Continue with [plan]»), hover-эффект
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate selectable pricing cards using Tailwind CSS. Three cards act as radio-button-like selectors: "Basic" ($9/mo), "Standard" ($29/mo), "Premium" ($49/mo). On click, the selected card gets a primary-colored border, subtle background tint, and a checkmark indicator in the top-right corner. Below the cards, a single "Continue with [Selected Plan]" button appears. The Standard card has a "Most Popular" badge by default. Each card shows: plan name, price, 4-5 key features. Use cursor-pointer and smooth transition on selection. Heading: "Select your plan".
- **Иллюстрация:**
  ![](illustrations/pricing/12-selectable-pricing-cards-plan-picker.svg)
- **Пример макета:**
  ```
  [H2: Select your plan]
  ┌────────────┐  ┌────────────┐  ┌────────────┐
  │ ○ Basic    │  │ ● Standard │  │ ○ Premium  │
  │ $9/mo      │  │ $29/mo ★   │  │ $49/mo     │
  │ · Feature  │  │ · Feature  │  │ · Feature  │
  │ · Feature  │  │ · Feature  │  │ · Feature  │
  └────────────┘  └────────────┘  └────────────┘
  [Continue with Standard →]
  ```

### 13. Airy Pricing Cards with Feature Icons

- **Название:** Airy Pricing Cards with Feature Icons
- **Источник:** TypeUI #13 (Pro)
- **Параметры:**
  - **Структура:** "воздушные" карточки с иконками фич, много пространства
  - **Когда использовать:** премиум-продукты, дизайн-ориентированные
  - **Тип:** airy-cards-icons
  - **Ключевые элементы:** крупные иконки фич, щедрые отступы (p-8+), мягкие тени, rounded-xl+, тонкие разделители, минималистичный текст
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate airy, premium pricing cards using Tailwind CSS with generous whitespace. Three cards: "Lite" ($19/mo), "Plus" ($39/mo, recommended), "Pro" ($69/mo). Each card has: rounded-2xl corners, p-8 padding, soft shadow-lg, large feature icons (h-10 w-10) with colored backgrounds, brief feature descriptions, and a CTA. The recommended card has a subtle gradient border (border-2 border-indigo-400). Use an icons+text feature layout instead of a plain list — each feature is an icon, bold label, and short description. Heading: "Beautifully simple pricing".
- **Иллюстрация:**
  ![](illustrations/pricing/13-airy-pricing-cards-feature-icons.svg)
- **Пример макета:**
  ```
  [H2: Beautifully simple pricing]
  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
  │                 │  │  ★ Recommended  │  │                 │
  │  Lite           │  │  Plus           │  │  Pro            │
  │  $19/mo         │  │  $39/mo         │  │  $69/mo         │
  │                 │  │                 │  │                 │
  │  🚀 Projects    │  │  🚀 Unlimited   │  │  🚀 Unlimited   │
  │  10 active      │  │  projects       │  │  projects       │
  │                 │  │                 │  │                 │
  │  💾 Storage     │  │  💾 100 GB      │  │  💾 500 GB      │
  │  5 GB           │  │  storage        │  │  storage        │
  │                 │  │                 │  │                 │
  │  [Get Lite]     │  │  [Get Plus]     │  │  [Get Pro]      │
  └─────────────────┘  └─────────────────┘  └─────────────────┘
  ```

### 14. Split Pricing with Value Props

- **Название:** Split Pricing with Value Props
- **Источник:** TypeUI #14 (Pro)
- **Параметры:**
  - **Структура:** левая сторона — ценностные пропозиции, правая — цена + CTA
  - **Когда использовать:** high-ticket продукты
  - **Тип:** split-value-props
  - **Ключевые элементы:** крупный заголовок цены, trust-элементы (гарантия, отзывы, логотипы клиентов), список ценностных пропозиций с иконками, одна CTA
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a split pricing layout for a high-ticket product using Tailwind CSS. Right panel (sticky): large price "$299", "/month" label, primary CTA button "Start Free Trial", trust signals below — "30-day money-back guarantee", star rating (4.9/5), "No credit card required". Left panel: 5 value propositions with bold icons and descriptions — "All-in-one platform", "Dedicated account manager", "White-glove onboarding", "99.9% SLA", "Unlimited everything". Add client logo strip at the bottom of left panel. Heading: "Enterprise-grade, simple pricing".
- **Иллюстрация:**
  ![](illustrations/pricing/14-split-pricing-value-props.svg)
- **Пример макета:**
  ```
  ┌───────────────────────────────┬──────────────────┐
  │ Enterprise-grade,             │                  │
  │ simple pricing                │    $299/mo       │
  │                               │                  │
  │ 🏆 All-in-one platform        │ [Start Free Trial]│
  │ Everything you need in one    │                  │
  │ place.                        │ ⭐ 4.9/5 rating   │
  │                               │ ↩ 30-day guarantee│
  │ 👨‍💼 Dedicated account manager  │ 🔒 No CC required │
  │ Personal support.             │                  │
  │                               │                  │
  │ 🚀 White-glove onboarding     │                  │
  │ ...                           │                  │
  │                               │                  │
  │ 📊 99.9% SLA                  │                  │
  │ ...                           │                  │
  │                               │                  │
  │ ♾️ Unlimited everything        │                  │
  │ ...                           │                  │
  └───────────────────────────────┴──────────────────┘
  ```

### 15. Two-Column Intro with Dual Pricing Cards

- **Название:** Two-Column Intro with Dual Pricing Cards
- **Источник:** TypeUI #15 (Pro)
- **Параметры:**
  - **Структура:** вступительный текст на две колонки, под ним две карточки цен
  - **Когда использовать:** два основных плана
  - **Тип:** two-col-intro-dual-cards
  - **Ключевые элементы:** двухколоночныйイントロ (заголовок + описание), две карточки под ним, горизонтальный или вертикальный layout карточек
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a pricing section with a two-column intro and two pricing cards using Tailwind CSS. Top section: two-column layout — left: H2 heading "Simple, transparent pricing", right: paragraph describing the pricing philosophy and a link "Compare all features →". Below: two pricing cards side by side — "Monthly" ($29/mo, pay as you go) and "Annual" ($24/mo billed yearly, save 17%, with "Best Deal" badge). Each card includes: plan name, price, billing period, 5-6 feature checkmarks, and a CTA button. Use a light background for the entire section.
- **Иллюстрация:**
  ![](illustrations/pricing/15-two-column-intro-dual-pricing.svg)
- **Пример макета:**
  ```
  ┌──────────────────────┬──────────────────────────┐
  │ Simple, transparent  │ We believe pricing should │
  │ pricing              │ be clear. No hidden fees. │
  │                      │ [Compare all features →]  │
  └──────────────────────┴──────────────────────────┘
  
  [Card: Monthly]              [Card: Annual ★Best Deal★]
    $29/mo                       $24/mo (billed $288/yr)
    Pay as you go                Save 17%
    [Start monthly]              [Start annual]
  ```

### 16. Four Pricing Cards with Illustrated Header

- **Название:** Four Pricing Cards with Illustrated Header
- **Источник:** TypeUI #16 (Pro)
- **Параметры:**
  - **Структура:** иллюстрация/иконка в хедере каждой карточки, 4 тарифа
  - **Когда использовать:** визуальное различие тарифов
  - **Тип:** four-cards-illustrated
  - **Ключевые элементы:** крупная иконка/иллюстрация вверху каждой карточки, цветовая дифференциация по планам, 4 карточки в ряд
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate four pricing cards with illustrated headers using Tailwind CSS. Each card has a distinct colored icon/illustration area at the top: "Starter" (blue rocket icon), "Growth" (green chart icon), "Business" (purple building icon), "Enterprise" (orange globe icon). Prices: $19/mo, $49/mo, $99/mo, Custom. The Growth card is recommended with a "Most Popular" badge. Each card shows: large icon in colored circle, plan name, price, 5 features, CTA. Use a 4-column grid on desktop that collapses gracefully. Heading: "Find your perfect fit".
- **Иллюстрация:**
  ![](illustrations/pricing/16-four-pricing-cards-illustrated-header.svg)
- **Пример макета:**
  ```
  [H2: Find your perfect fit]
  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
  │   🚀     │  │   📈     │  │   🏢     │  │   🌐     │
  │ Starter  │  │ Growth★  │  │ Business │  │Enterprise│
  │ $19/mo   │  │ $49/mo   │  │ $99/mo   │  │ Custom   │
  │ · feat   │  │ · feat   │  │ · feat   │  │ · feat   │
  │ [Start]  │  │ [Try]    │  │ [Buy]    │  │[Contact] │
  └──────────┘  └──────────┘  └──────────┘  └──────────┘
  ```

### 17. Stacked Pricing Rows

- **Название:** Stacked Pricing Rows
- **Источник:** TypeUI #17 (Pro)
- **Параметры:**
  - **Структура:** тарифы горизонтальными рядами (не карточками)
  - **Когда использовать:** сравнение планов по строкам
  - **Тип:** stacked-rows
  - **Ключевые элементы:** широкие горизонтальные полосы — план + цена слева, фичи по центру, CTA справа, alternating background или разделители
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate stacked pricing rows using Tailwind CSS (not cards). Each plan is a horizontal row spanning full width: plan name and price on the left, 3-4 key feature badges/tags in the center, CTA button on the right. Plans: "Free" ($0), "Pro" ($15/mo, highlighted row with subtle background), "Team" ($30/user/mo), "Enterprise" (Custom). Use alternating row backgrounds, rounded-lg on each row, and a subtle border. The Pro row should have a "Popular" tag next to the plan name. Add a header row with labels. Heading: "Compare plans".
- **Иллюстрация:**
  ![](illustrations/pricing/17-stacked-pricing-rows.svg)
- **Пример макета:**
  ```
  [H2: Compare plans]
  ┌──────────────────────────────────────────────────────────┐
  │ Free    $0    │ [Basic] [1GB] [Email]       │ [Sign Up]  │
  ├──────────────────────────────────────────────────────────┤
  │ Pro ★  $15/mo│ [Pro] [50GB] [Chat] [API]    │ [Start]    │
  ├──────────────────────────────────────────────────────────┤
  │ Team   $30/u │ [Team] [500GB] [Priority]    │ [Contact]  │
  ├──────────────────────────────────────────────────────────┤
  │ Enterprise   │ [Custom] [∞] [Dedicated]     │ [Let's Talk]│
  └──────────────────────────────────────────────────────────┘
  ```

### 18. Selectable Plans with Detail Panel

- **Название:** Selectable Plans with Detail Panel
- **Источник:** TypeUI #18 (Pro)
- **Параметры:**
  - **Структура:** выбираемые планы + панель деталей выбранного плана
  - **Когда использовать:** сложные тарифы с различающимися условиями
  - **Тип:** selectable-detail-panel
  - **Ключевые элементы:** компактные селекторы планов сверху/слева, детальная панель справа/снизу с полным списком фич, динамическое обновление при смене выбора
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a pricing layout with selectable plans and a detail panel using Tailwind CSS. Top row: three compact plan selectors (like tabs or small cards) — "Starter", "Professional", "Enterprise". Clicking a plan highlights it and updates the detail panel below. The detail panel shows: plan name, full price breakdown, complete feature list with descriptions, and a prominent CTA button. The Professional plan is pre-selected and marked "Recommended". Use smooth transitions. Heading: "Choose the right plan for your team".
- **Иллюстрация:**
  ![](illustrations/pricing/18-selectable-plans-detail-panel.svg)
- **Пример макета:**
  ```
  [H2: Choose the right plan for your team]
  ┌──────────┐  ┌──────────────┐  ┌──────────┐
  │ Starter  │  │ Professional●│  │Enterprise│
  │ $19/mo   │  │ $49/mo  ★    │  │ Custom   │
  └──────────┘  └──────────────┘  └──────────┘
  ┌─────────────────────────────────────────────────────────┐
  │ Professional — $49/mo                                   │
  │                                                         │
  │ Everything you need for growing teams:                  │
  │ ✓ Up to 20 team members                                 │
  │ ✓ 100GB storage                                         │
  │ ✓ Priority email support                                │
  │ ✓ Advanced analytics & reporting                        │
  │ ✓ API access (1000 req/min)                             │
  │ ✓ Custom integrations                                   │
  │                                                         │
  │ [Start 14-day free trial →]   No credit card required   │
  └─────────────────────────────────────────────────────────┘
  ```

### 19. Pricing Cards with Expandable Comparison

- **Название:** Pricing Cards with Expandable Comparison
- **Источник:** TypeUI #19 (Pro)
- **Параметры:**
  - **Структура:** карточки + раскрывающаяся таблица сравнения внизу
  - **Когда использовать:** сначала простота, потом детали
  - **Тип:** cards-expandable-comparison
  - **Ключевые элементы:** 3-4 карточки сверху (ключевая инфа), кнопка/ссылка "Compare all features ↓", раскрывающаяся панель с полной таблицей, плавная анимация раскрытия
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate pricing cards with an expandable comparison table using Tailwind CSS. Top section: three simplified pricing cards — "Basic" ($9/mo), "Pro" ($29/mo, highlighted), "Business" ($79/mo). Each card shows only: plan name, price, 3 top features, CTA. Below the cards: a centered "Compare all features ↓" toggle button. When clicked, a full-width comparison table expands with smooth height animation. The table has all feature rows with ✓/— indicators across the three plans. Use a chevron icon that rotates on expand. Heading: "Simple pricing, full transparency".
- **Иллюстрация:**
  ![](illustrations/pricing/19-pricing-cards-expandable-comparison.svg)
- **Пример макета:**
  ```
  [H2: Simple pricing, full transparency]
  [Card: Basic]  [Card: Pro ★]  [Card: Business]
    $9/mo          $29/mo          $79/mo
    · Top feat     · Top feat      · Top feat
    · Top feat     · Top feat      · Top feat
    · Top feat     · Top feat      · Top feat
    [CTA]          [CTA]           [CTA]
  
  [Compare all features ↓] (click to expand)
  ┌─────────────────┬────────┬────────┬──────────┐
  │ All Features    │ Basic  │ Pro ★  │ Business │
  ├─────────────────┼────────┼────────┼──────────┤
  │ ...full table...│        │        │          │
  └─────────────────┴────────┴────────┴──────────┘
  ```

### 20. Bento Features with Offer Card

- **Название:** Bento Features with Offer Card
- **Источник:** TypeUI #20 (Pro)
- **Параметры:**
  - **Структура:** bento-сетка фич + выделенная карточка с ценой/оффером
  - **Когда использовать:** акцент на ценности перед ценой
  - **Тип:** bento-offer
  - **Ключевые элементы:** bento-сетка (плитки разного размера) с фичами/преимуществами, одна крупная плитка — оффер с ценой и CTA, визуальный контраст офферной плитки
- **Промпт (для AI-генерации HTML/Tailwind):**
  > Generate a bento-grid pricing layout using Tailwind CSS. Use a CSS grid with varying cell spans to create a bento arrangement. Include 5-6 feature tiles of different sizes: "Unlimited Projects" (1×1), "Team Collaboration" (1×1), "Advanced Security" (2×1), "24/7 Support" (1×1), "API Access" (1×1). One prominent tile (2×2 or large) is the offer card: "$29/mo", "Pro Plan — Everything you need", feature highlights, and a bold CTA button. The offer tile should have a gradient background or distinct color. All tiles have rounded-xl, subtle borders/shadows. Heading: "Everything included, one simple price".
- **Иллюстрация:**
  ![](illustrations/pricing/20-bento-features-offer-card.svg)
- **Пример макета:**
  ```
  [H2: Everything included, one simple price]
  ┌──────────┬──────────┬──────────────────┐
  │ ∞        │ 👥       │                  │
  │ Projects │ Team     │  ★ Pro Plan      │
  │          │ Collab   │  $29/mo          │
  ├──────────┼──────────│  · Unlimited     │
  │ 🔒       │ 24/7     │  · Priority help │
  │ Security │ Support  │  · All features  │
  ├──────────┴──────────│  [Get Started →] │
  │ 🔌 API Access       │                  │
  └─────────────────────┴──────────────────┘
  ```

## Принципы

- **Выделить Recommended план** — визуально (цвет, размер, бейдж)
- **Годовая экономия** — показывать скидку при yearly billing
- **Снять возражения** — money-back guarantee, free trial, no credit card
- **Feature comparison** — что включено в каждый план
- **FAQ рядом** — ответы на частые вопросы о ценах

## Сводная таблица паттернов

| # | Название | Тип | Тип UI | SVG |
|---|----------|-----|--------|-----|
| 1 | Three Pricing Cards | cards-row | Free | ![](illustrations/pricing/1-three-pricing-cards.svg) |
| 2 | Featured Middle Pricing Card | cards-row-featured | Pro | ![](illustrations/pricing/2-featured-middle-pricing-card.svg) |
| 3 | Pricing Table with Billing Toggle | table-toggle | Pro | ![](illustrations/pricing/3-pricing-table-billing-toggle.svg) |
| 4 | Two Pricing Cards with Highlighted Plan | two-cards-highlighted | Pro | ![](illustrations/pricing/4-two-pricing-cards-highlighted.svg) |
| 5 | Split Pricing Card with Feature Grid | split-grid | Pro | ![](illustrations/pricing/5-split-pricing-card-feature-grid.svg) |
| 6 | Pricing Comparison Table | comparison-table | Pro | ![](illustrations/pricing/6-pricing-comparison-table.svg) |
| 7 | Four Pricing Cards with Enterprise Option | four-cards-enterprise | Pro | ![](illustrations/pricing/7-four-pricing-cards-enterprise.svg) |
| 8 | Tabbed Pricing Card | tabbed-cards | Pro | ![](illustrations/pricing/8-tabbed-pricing-card.svg) |
| 9 | Pricing Table with Filters | table-filters | Pro | ![](illustrations/pricing/9-pricing-table-filters.svg) |
| 10 | Split Benefits and Pricing | split-benefits | Pro | ![](illustrations/pricing/10-split-benefits-pricing.svg) |
| 11 | Pricing Cards with Seat Slider | cards-seat-slider | Pro | ![](illustrations/pricing/11-pricing-cards-seat-slider.svg) |
| 12 | Selectable Pricing Cards with Plan Picker | selectable-cards | Pro | ![](illustrations/pricing/12-selectable-pricing-cards-plan-picker.svg) |
| 13 | Airy Pricing Cards with Feature Icons | airy-cards-icons | Pro | ![](illustrations/pricing/13-airy-pricing-cards-feature-icons.svg) |
| 14 | Split Pricing with Value Props | split-value-props | Pro | ![](illustrations/pricing/14-split-pricing-value-props.svg) |
| 15 | Two-Column Intro with Dual Pricing Cards | two-col-intro-dual-cards | Pro | ![](illustrations/pricing/15-two-column-intro-dual-pricing.svg) |
| 16 | Four Pricing Cards with Illustrated Header | four-cards-illustrated | Pro | ![](illustrations/pricing/16-four-pricing-cards-illustrated-header.svg) |
| 17 | Stacked Pricing Rows | stacked-rows | Pro | ![](illustrations/pricing/17-stacked-pricing-rows.svg) |
| 18 | Selectable Plans with Detail Panel | selectable-detail-panel | Pro | ![](illustrations/pricing/18-selectable-plans-detail-panel.svg) |
| 19 | Pricing Cards with Expandable Comparison | cards-expandable-comparison | Pro | ![](illustrations/pricing/19-pricing-cards-expandable-comparison.svg) |
| 20 | Bento Features with Offer Card | bento-offer | Pro | ![](illustrations/pricing/20-bento-features-offer-card.svg) |
