# FAQ Sections

**Референсы:**
- TypeUI: https://www.typeui.sh/prompts/faq
- Flowbite: https://flowbite.com/blocks/marketing/faq/

**Источник:** TypeUI + Flowbite
**Кол-во паттернов:** 8

Секции с часто задаваемыми вопросами. Задача: организовать вопросы, дать чёткие ответы, снять неуверенность и направить к действию.

## Принципы

- **Реальные вопросы** — от реальных пользователей, не придуманные
- **Краткие ответы** — 2-4 предложения, суть
- **Plain language** — без маркетинга, честные ответы
- **Structured data** — FAQ schema для SEO (опционально)
- **Link to more** — ссылка на полную базу знаний/документацию
- **Доступность** — контраст, aria-expanded для аккордеонов

---

## Паттерны

### 1. Two-Column FAQ Grid

**Название:** Two-Column FAQ Grid
**Источник:** TypeUI #1 (бесплатный)

**Параметры:**
- **Структура:** вопросы в две колонки (3+3), раскрывающиеся по клику (аккордеон)
- **Когда использовать:** стандартный FAQ с 6+ вопросами, десктоп-first
- **Тип:** two-column grid
- **Ключевые элементы:** H2, 2-column grid, 6 accordion items with ▼, bottom "Still have questions?" link

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a two-column FAQ grid section with:
- A centered H2 headline: "Frequently asked questions"
- A 2-column grid of accordion items (3 per column, 6 total):
  - Each item: question text + chevron ▼ icon on the right
  - Rounded card style: bg-gray-50, border, px-4 py-3
  - Click to expand shows answer text below the question
- Bottom: "Still have questions? Contact us →" link centered
- Use Tailwind CSS, grid grid-cols-1 md:grid-cols-2 gap-4
- Dark mode support, responsive
```

![1-two-column-grid.svg](illustrations/faq/1-two-column-grid.svg)

**Пример макета:**
```
   H2: Frequently asked questions
   
 ┌─────────────────────┬─────────────────────┐
 │ How do I get started? ▼ │ Can I cancel anytime? ▼ │
 ├─────────────────────┼─────────────────────┤
 │ What are the pricing │ How secure is my    │
 │ plans?            ▼ │ data?             ▼ │
 ├─────────────────────┼─────────────────────┤
 │ Is there a free      │ Do you offer        │
 │ trial?            ▼ │ support?          ▼ │
 └─────────────────────┴─────────────────────┘
   
   Still have questions? Contact us →
```

---

### 2. Single-Column Accordion FAQ

**Название:** Single-Column Accordion FAQ
**Источник:** TypeUI #2 (бесплатный)

**Параметры:**
- **Структура:** вопросы один под другим в одной колонке (4-5 вопросов)
- **Когда использовать:** меньше вопросов, mobile-first, простые лендинги
- **Тип:** single-column accordion
- **Ключевые элементы:** H2, 4-5 stacked accordion items with chevron

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a single-column accordion FAQ section with:
- A centered H2 headline at the top
- A single column of 4-5 accordion items stacked vertically:
  - Each item: full-width, question text + ▼ chevron on the right
  - Rounded card style: bg-gray-50, border, px-4 py-3, mb-2
  - Click to expand: answer text slides down
- Max-w-2xl or max-w-3xl centered container
- Use Tailwind CSS, dark mode, responsive
- Ensure accessible: aria-expanded, keyboard navigation
```

![2-single-column-accordion.svg](illustrations/faq/2-single-column-accordion.svg)

**Пример макета:**
```
   H2: Frequently asked questions
   
 ┌─────────────────────────────────────────┐
 │ How do I get started?                 ▼ │
 └─────────────────────────────────────────┘
 ┌─────────────────────────────────────────┐
 │ What are the pricing plans?           ▼ │
 └─────────────────────────────────────────┘
 ┌─────────────────────────────────────────┐
 │ Is there a free trial available?      ▼ │
 └─────────────────────────────────────────┘
 ┌─────────────────────────────────────────┐
 │ Can I cancel my subscription?         ▼ │
 └─────────────────────────────────────────┘
```

---

### 3. FAQ with Categories/Tabs

**Название:** FAQ with Categories/Tabs
**Источник:** TypeUI #3 (Pro)

**Параметры:**
- **Структура:** табы по категориям (Pricing, Features, Security, etc.) + вопросы под активным табом
- **Когда использовать:** много вопросов по разным темам, справочный центр
- **Тип:** tabbed categories
- **Ключевые элементы:** H2, tab row (3-4 tabs), active tab with 3-4 accordion items

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a FAQ section with category tabs:
- A centered H2 headline at the top
- A horizontal row of tab buttons:
  - 3-4 tabs: "Pricing", "Features", "Security", "Support"
  - Active tab: dark bg (bg-gray-900), white text, rounded-full
  - Inactive tabs: bg-gray-100, gray text
- Below the tabs: 3-4 accordion questions for the active category
  - Each: card with question + ▼ chevron
- Clicking a tab switches the visible questions (JavaScript interaction)
- Use Tailwind CSS, dark mode, responsive
```

![3-category-tabs.svg](illustrations/faq/3-category-tabs.svg)

**Пример макета:**
```
      H2: Frequently asked questions
      
   [Pricing]  [Features]  [Security]
   
 ┌─────────────────────────────────────────┐
 │ How much does it cost?                ▼ │
 └─────────────────────────────────────────┘
 ┌─────────────────────────────────────────┐
 │ Is there a free plan?                 ▼ │
 └─────────────────────────────────────────┘
 ┌─────────────────────────────────────────┐
 │ Do you offer discounts for startups?  ▼ │
 └─────────────────────────────────────────┘
```

---

### 4. FAQ with Search Bar

**Название:** FAQ with Search Bar
**Источник:** TypeUI #4 (Pro)

**Параметры:**
- **Структура:** поисковая строка + категории-пилюли + отфильтрованные вопросы
- **Когда использовать:** большая база знаний, help center, много вопросов
- **Тип:** search + filter
- **Ключевые элементы:** H2, search input (with 🔍 icon), category pills, filtered question list

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a FAQ section with a search bar and category filters:
- A centered H2 headline
- A prominent search input:
  - 🔍 icon on the left
  - Placeholder: "Search questions..."
  - Rounded-full or rounded-lg, border, bg-gray-50
  - Full width within max-w-xl
- Below: a row of category filter pills:
  - "All" (active, dark bg), "Account", "Billing", "Privacy"
  - Rounded-full, small
- Below: a list of 3-4 filtered FAQ questions:
  - Each: card with question text (no expand needed in search mode)
- Use Tailwind CSS, dark mode, responsive
```

![4-search-bar.svg](illustrations/faq/4-search-bar.svg)

**Пример макета:**
```
      H2: How can we help?
      
   ┌─────────────────────────────────┐
   │ 🔍 Search questions...          │
   └─────────────────────────────────┘
   
    [All]  [Account]  [Billing]  [Privacy]
   
 ┌─────────────────────────────────────────┐
 │ How do I reset my password?             │
 └─────────────────────────────────────────┘
 ┌─────────────────────────────────────────┐
 │ How do I change my email address?       │
 └─────────────────────────────────────────┘
 ┌─────────────────────────────────────────┐
 │ How do I delete my account?             │
 └─────────────────────────────────────────┘
```

---

### 5. Split FAQ (Questions + Contact CTA)

**Название:** Split FAQ (Questions + Contact CTA)
**Источник:** TypeUI #5 (Pro)

**Параметры:**
- **Структура:** вопросы (аккордеон) слева, CTA-карточка «Still have questions?» справа
- **Когда использовать:** направить к контакту после FAQ, поддержка
- **Тип:** split with contact CTA
- **Ключевые элементы:** Left: H2 + 4 accordion questions; Right: contact card with ? icon + text + CTA button

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split FAQ section with questions and a contact CTA:
- Left column (55-60%):
  - H2 headline
  - 4 accordion questions stacked vertically (card style, ▼ chevron)
- Right column (40-45%):
  - A card with:
    - Circle icon with "?" at top
    - "Still have questions?" heading
    - "Our team is here to help you." subtext
    - "Contact us →" CTA button
  - Card: bg-gray-50, rounded-xl, border, centered text, padding
- Use Tailwind CSS, grid grid-cols-1 lg:grid-cols-5 lg:gap-8 (3:2 ratio)
- Dark mode support
```

![5-split-contact-cta.svg](illustrations/faq/5-split-contact-cta.svg)

**Пример макета:**
```
 ┌─────────────────────────────┬──────────────┐
 │ H2: Frequently asked        │              │
 │     questions               │     (?)      │
 │                             │              │
 │ How do I get started?    ▼  │ Still have   │
 │                             │ questions?   │
 │ What payment methods?    ▼  │              │
 │                             │ Our team is  │
 │ Can I cancel?            ▼  │ here to help │
 │                             │              │
 │ Is my data secure?       ▼  │ [Contact us] │
 └─────────────────────────────┴──────────────┘
```

---

### 6. Centered Minimal FAQ

**Название:** Centered Minimal FAQ
**Источник:** TypeUI #6 (Pro)

**Параметры:**
- **Структура:** несколько вопросов по центру, минималистично — вопрос жирным, ответ серым текстом под ним
- **Когда использовать:** простые продукты, мало вопросов, чистый дизайн
- **Тип:** centered minimal
- **Ключевые элементы:** H2, 3 centered Q&A pairs (question: bold, answer: gray text lines)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered minimal FAQ section with:
- A centered H2 headline
- 3 question-answer pairs centered below:
  - Each question: bold text, slightly larger (e.g., font-semibold text-lg)
  - Each answer: 2 lines of gray/muted text below the question
  - Generous spacing between pairs (mb-8 or mb-10)
- No cards, no borders — pure typography layout
- Max-w-2xl centered container
- Use Tailwind CSS, dark mode, responsive
```

![6-centered-minimal.svg](illustrations/faq/6-centered-minimal.svg)

**Пример макета:**
```
      H2: Frequently asked questions
      
         How does it work?
    Our platform connects to your existing
    tools and automates the workflow.
    
      Is there a free trial?
    Yes! You can try all features free for
    14 days. No credit card required.
    
     What is your refund policy?
    We offer a 30-day money-back guarantee
    if you're not satisfied.
```

---

### 7. FAQ with Expandable Answer Cards

**Название:** FAQ with Expandable Answer Cards
**Источник:** TypeUI #7 (Pro)

**Параметры:**
- **Структура:** вопросы-карточки, ответ раскрывается внутри карточки (один раскрыт по умолчанию)
- **Когда использовать:** премиум-дизайн, больше контента в ответах
- **Тип:** expandable cards
- **Ключевые элементы:** H2, cards with one expanded (showing answer text + ▲), others collapsed (▼)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a FAQ section with expandable answer cards:
- A centered H2 headline
- A single column of 4 question cards:
  - First card: expanded by default
    - Question with ▲ chevron (active state)
    - Answer text visible below with a subtle separator line
    - Card has a stronger border or shadow (ring-2 or shadow-md)
  - Other cards: collapsed
    - Question with ▼ chevron
    - bg-gray-50, lighter border
  - Clicking a collapsed card expands it and collapses others (accordion behavior)
- Cards: rounded-lg, padding, smooth transition
- Use Tailwind CSS, dark mode, responsive
```

![7-expandable-answer-cards.svg](illustrations/faq/7-expandable-answer-cards.svg)

**Пример макета:**
```
      H2: Frequently asked questions
      
 ┌─────────────────────────────────────────┐
 │ How do I get started?                 ▲ │
 │ ─────────────────────────────────────── │
 │ Create an account, connect your tools,  │
 │ and you're ready to go in minutes...    │
 └─────────────────────────────────────────┘
 ┌─────────────────────────────────────────┐
 │ What payment methods are accepted?    ▼ │
 └─────────────────────────────────────────┘
 ┌─────────────────────────────────────────┐
 │ Can I cancel my subscription?         ▼ │
 └─────────────────────────────────────────┘
 ┌─────────────────────────────────────────┐
 │ Is my data secure?                    ▼ │
 └─────────────────────────────────────────┘
```

---

### 8. FAQ as Content Cards

**Название:** FAQ as Content Cards
**Источник:** TypeUI #8 (Pro)

**Параметры:**
- **Структура:** каждый вопрос-ответ в виде карточки с иконкой, заголовком-темой и кратким описанием
- **Когда использовать:** визуальное разделение вопросов по темам, премиум-дизайн
- **Тип:** content cards
- **Ключевые элементы:** H2, 2×2 grid of themed cards (icon + title + description lines)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a FAQ section styled as content cards:
- A centered H2 headline at the top
- A 2×2 grid of themed FAQ cards:
  - Each card:
    - Small circular icon at top-left (emoji or SVG): 🚀, 💳, 🔒, 💬
    - Bold card title (e.g., "Getting Started", "Billing & Plans")
    - 2-3 lines of muted answer text below
  - Cards: bg-gray-50, rounded-xl, border, padding
- Cards are clickable — each could link to a dedicated FAQ category page
- Use Tailwind CSS, grid grid-cols-1 md:grid-cols-2, dark mode
```

![8-content-cards.svg](illustrations/faq/8-content-cards.svg)

**Пример макета:**
```
      H2: Frequently asked questions
      
 ┌─────────────────────┬─────────────────────┐
 │ 🚀                  │ 💳                  │
 │ Getting Started     │ Billing & Plans     │
 │ Learn how to set up │ Find the right plan │
 │ your account and    │ for your team.      │
 │ get started fast.   │                     │
 └─────────────────────┴─────────────────────┘
 ┌─────────────────────┬─────────────────────┐
 │ 🔒                  │ 💬                  │
 │ Security & Privacy  │ Support & Help      │
 │ How we protect your │ Get help when you   │
 │ data and keep it    │ need it from our    │
 │ safe.               │ expert team.        │
 └─────────────────────┴─────────────────────┘
```

---

## Быстрый выбор паттерна

| № | Паттерн | Тип | Best for | Лицензия |
|---|---------|-----|----------|----------|
| 1 | Two-Column FAQ Grid | grid | Стандартный FAQ, 6+ вопросов | Free |
| 2 | Single-Column Accordion | accordion | Mobile-first, мало вопросов | Free |
| 3 | FAQ with Categories/Tabs | tabs | Много вопросов по темам | Pro |
| 4 | FAQ with Search Bar | search | Help center, база знаний | Pro |
| 5 | Split FAQ + Contact CTA | split | Направить к поддержке | Pro |
| 6 | Centered Minimal FAQ | minimal | Простые продукты, чистота | Pro |
| 7 | Expandable Answer Cards | cards | Премиум, много контента | Pro |
| 8 | FAQ as Content Cards | content cards | Визуальное разделение тем | Pro |

## Flowbite-референсы (HTML/CSS примеры)

Для реализации на Tailwind CSS смотреть готовые блоки:
- https://flowbite.com/blocks/marketing/faq/ — все FAQ-блоки с кодом
- Каждый блок можно скопировать как HTML и адаптировать под проект

## Структура иллюстраций

| # | Превью | Паттерн |
|---|--------|---------|
| 1 | ![1](illustrations/faq/1-two-column-grid.svg) | Two-Column FAQ Grid |
| 2 | ![2](illustrations/faq/2-single-column-accordion.svg) | Single-Column Accordion |
| 3 | ![3](illustrations/faq/3-category-tabs.svg) | FAQ with Categories/Tabs |
| 4 | ![4](illustrations/faq/4-search-bar.svg) | FAQ with Search Bar |
| 5 | ![5](illustrations/faq/5-split-contact-cta.svg) | Split FAQ + Contact CTA |
| 6 | ![6](illustrations/faq/6-centered-minimal.svg) | Centered Minimal FAQ |
| 7 | ![7](illustrations/faq/7-expandable-answer-cards.svg) | Expandable Answer Cards |
| 8 | ![8](illustrations/faq/8-content-cards.svg) | FAQ as Content Cards |