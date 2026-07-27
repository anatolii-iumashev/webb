# Testimonials

**Референсы:**
- TypeUI: https://www.typeui.sh/prompts/testimonials
- Flowbite: https://flowbite.com/blocks/marketing/social-proof/

**Источник:** TypeUI + Flowbite
**Кол-во паттернов:** 8

Секции с отзывами клиентов. Задача: показать реальный опыт, укрепить доверие через аутентичные цитаты и измеримые результаты.

## Принципы секции отзывов

- **Реальные люди** — фото, имя, должность, компания
- **Конкретные результаты** — «увеличили конверсию на 40%»
- **Разнообразие** — разные роли, индустрии, юзкейсы
- **Звёзды/рейтинг** — визуальный якорь (⭐⭐⭐⭐⭐)
- **Не редактировать** — сохранять естественный язык отзыва
- **Социальное доказательство** — логотипы компаний, должности
- **Адаптивность** — mobile-first, корректно на всех breakpoints
- **Dark mode** — поддержка светлой и тёмной темы

---

## Паттерны

### 1. Three-Column Testimonial Cards

**Название:** Three-Column Testimonial Cards
**Источник:** TypeUI #1 (бесплатный)

**Параметры:**
- **Структура:** 3 карточки в ряд: фото + имя + роль + рейтинг + цитата
- **Когда использовать:** стандартный блок отзывов, универсальный паттерн
- **Тип:** three-column cards
- **Ключевые элементы:** H2 заголовок, 3 карточки (photo, ⭐⭐⭐⭐⭐, quote, name, role @ company)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a three-column testimonial section with the following elements:
- A centered H2 heading: "What our customers say" or similar
- Three testimonial cards in a row (grid grid-cols-1 md:grid-cols-3):
  - Each card: white background, rounded-xl, shadow-sm, p-6 or p-8
  - Star rating (5 stars, yellow/amber color) at the top of each card
  - A quote paragraph in italic or muted text (2-3 sentences)
  - Author section at the bottom: small circular photo (w-10 h-10 rounded-full), name (font-semibold), role and company (text-sm text-muted)
  - Optional: company logo below the author
- Cards should have consistent height (use h-full or flex)
- Use gap-6 or gap-8 between cards
- Use Tailwind CSS, dark mode support, responsive
```

![1-three-column-testimonial-cards.svg](illustrations/testimonials/1-three-column-testimonial-cards.svg)

**Пример макета:**
```
       [H2: What our customers say]
       
 ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
 │ ⭐⭐⭐⭐⭐          │ │ ⭐⭐⭐⭐⭐          │ │ ⭐⭐⭐⭐⭐          │
 │ "Quote text     │ │ "Quote text     │ │ "Quote text     │
 │  goes here..."  │ │  goes here..."  │ │  goes here..."  │
 │                 │ │                 │ │                 │
 │ [●] John Smith  │ │ [●] Sarah Lee   │ │ [●] Mike Chen   │
 │ CEO @ Acme Inc  │ │ CTO @ BetaCorp  │ │ PM @ Gamma Ltd  │
 └─────────────────┘ └─────────────────┘ └─────────────────┘
```

---

### 2. Single Featured Testimonial with Large Quote

**Название:** Single Featured Testimonial with Large Quote
**Источник:** TypeUI #2 (бесплатный)

**Параметры:**
- **Структура:** один крупный отзыв с большой цитатой и фото, центрированный
- **Когда использовать:** один мощный отзыв, фокус на ключевом клиенте, hero-like impact
- **Тип:** single featured
- **Ключевые элементы:** Large decorative quote mark, крупный текст цитаты, фото автора, имя + роль, возможно логотип компании

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a single featured testimonial section with a large quote:
- Centered layout with max-w-3xl or max-w-4xl
- Large decorative opening quote mark (use an SVG or massive text character, text-6xl or larger, colored accent/primary with low opacity)
- The quote itself: large text (text-xl or text-2xl), font-medium or italic, leading-relaxed, 3-5 lines
- Below the quote: a divider or spacing
- Author section: circular photo (w-14 h-14 or larger, rounded-full), name (font-bold), role and company (text-muted)
- Optional: company logo above or below the author
- Generous padding (py-20 to py-32)
- Use Tailwind CSS, dark mode, responsive
```

![2-single-featured-testimonial.svg](illustrations/testimonials/2-single-featured-testimonial.svg)

**Пример макета:**
```
       "
       "This product completely transformed
       "our workflow. We saw a 3x increase
       "in productivity within the first month.
       "It's been a game-changer for our team.
                                "
       
                    [●●●] Jane Cooper
                    VP of Engineering @ Stripe
```

---

### 3. Testimonial Carousel/Slider

**Название:** Testimonial Carousel/Slider
**Источник:** TypeUI #3 (Pro)

**Параметры:**
- **Структура:** карусель отзывов с автоматической или ручной прокруткой
- **Когда использовать:** много отзывов, экономия места, динамичная подача
- **Тип:** carousel / slider
- **Ключевые элементы:** Одна видимая карточка (или 2-3 на десктопе), dots/counter индикатор, prev/next стрелки, autoplay опционально

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a testimonial carousel/slider section:
- A centered H2 heading
- A carousel showing one testimonial at a time (or 2-3 on desktop):
  - Each slide: card with photo, name, role, star rating, quote text
  - Smooth transition between slides (fade or slide)
- Navigation: prev/next arrow buttons on the sides (circular, subtle border/shadow)
- Indicator: dots at the bottom showing current slide and total count
- Optional: auto-play with pause on hover
- Use Tailwind CSS, responsive, dark mode
- Card should have consistent width and padding
```

![3-testimonial-carousel.svg](illustrations/testimonials/3-testimonial-carousel.svg)

**Пример макета:**
```
       [H2: Trusted by industry leaders]
       
   ←  ┌─────────────────────────────────────┐  →
      │ ⭐⭐⭐⭐⭐                              │
      │ "Amazing product. Our team loves it."│
      │                                      │
      │ [●] Alex Rivera • CTO @ TechCo       │
      └─────────────────────────────────────┘
       
                ● ○ ○ ○ ○  (5 testimonials)
```

---

### 4. Testimonial with Case Study Cards

**Название:** Testimonial with Case Study Cards
**Источник:** TypeUI #4 (Pro)

**Параметры:**
- **Структура:** отзыв + метрики кейса (результаты в цифрах) в одной карточке
- **Когда использовать:** конкретные измеримые результаты, B2B, enterprise
- **Тип:** case study cards
- **Ключевые элементы:** Карточка с двумя секциями: testimonial text + results metrics (числа, проценты, графики), фото + имя + роль

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a testimonial section with case study cards showing measurable results:
- 2-3 case study cards in a grid (grid-cols-1 lg:grid-cols-2 or 3)
- Each card contains:
  - Top section: large quote text in italic or medium weight, 2-3 lines
  - Divider
  - Metrics section: 2-3 big numbers (e.g., "40%", "3x", "$2M") with short labels in a horizontal row
  - Author section: photo, name, role, company
- Cards have white bg, rounded-xl, shadow-md, p-8
- Metric numbers should be large, bold, colored (accent/primary color)
- Use Tailwind CSS, dark mode, responsive
```

![4-testimonial-case-study-cards.svg](illustrations/testimonials/4-testimonial-case-study-cards.svg)

**Пример макета:**
```
 ┌──────────────────────────────┐ ┌──────────────────────────────┐
 │ "This tool saved us          │ │ "We scaled from 100 to       │
 │  countless hours..."         │ │  10,000 users seamlessly..." │
 │ ──────────────────────────── │ │ ──────────────────────────── │
 │  40%       3x       $2M     │ │  99.9%     50%       ⚡      │
 │ Faster   Revenue   Saved    │ │ Uptime    Growth    Fast    │
 │ ──────────────────────────── │ │ ──────────────────────────── │
 │ [●] John Smith               │ │ [●] Sarah Lee                │
 │ CEO @ Acme Inc               │ │ CTO @ BetaCorp               │
 └──────────────────────────────┘ └──────────────────────────────┘
```

---

### 5. Video Testimonials Grid

**Название:** Video Testimonials Grid
**Источник:** TypeUI #5 (Pro)

**Параметры:**
- **Структура:** превью видео-отзывов в сетке с кнопкой play
- **Когда использовать:** видео-отзывы, высокая аутентичность, повышение доверия
- **Тип:** video grid
- **Ключевые элементы:** Video thumbnail, centered ▶ play button, name + role overlay, duration badge

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a video testimonials grid section:
- H2 heading centered at the top
- Grid of 2-4 video testimonial cards (grid grid-cols-1 md:grid-cols-2):
  - Each card: a video thumbnail (aspect-video) with rounded corners
  - A centered play button (circular, white/light bg, ▶ triangle inside) overlaid on the thumbnail
  - Dark gradient overlay at the bottom of each thumbnail
  - Overlay text at bottom: author name, role, company in white
  - Optional: a small "2:34" duration badge in top-right corner
- Cards have shadow and rounded corners
- Hover: play button scales up slightly, thumbnail darkens
- Use Tailwind CSS, dark mode, responsive
```

![5-video-testimonials-grid.svg](illustrations/testimonials/5-video-testimonials-grid.svg)

**Пример макета:**
```
       [H2: Hear from our customers]
       
 ┌─────────────────────┐ ┌─────────────────────┐
 │ ┌─────────────────┐ │ │ ┌─────────────────┐ │
 │ │                  │ │ │ │                  │ │
 │ │       ▶          │ │ │ │       ▶          │ │
 │ │                  │ │ │ │                  │ │
 │ │ John Smith       │ │ │ │ Sarah Lee        │ │
 │ │ CEO @ Acme       │ │ │ │ CTO @ BetaCorp   │ │
 │ └─────────────────┘ │ │ └─────────────────┘ │
 └─────────────────────┘ └─────────────────────┘
```

---

### 6. Social Media Embed Testimonials

**Название:** Social Media Embed Testimonials
**Источник:** TypeUI #6 (Pro)

**Параметры:**
- **Структура:** встроенные твиты/посты из соцсетей в виде карточек
- **Когда использовать:** аутентичные отзывы из Twitter/X, LinkedIn, повышение доверия
- **Тип:** social media embeds
- **Ключевые элементы:** Social platform icon + handle, tweet/post text, timestamp, likes/retweets metrics, embedded media (optional)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a social media embed testimonials section:
- H2 heading: "What people are saying" or similar
- Grid of 3-6 social-media-style testimonial cards (grid-cols-1 md:grid-cols-2 lg:grid-cols-3):
  - Each card styled like a tweet/social post:
    - Platform icon (Twitter/X, LinkedIn) + user handle (@username) at top
    - Post text below (2-4 lines)
    - Timestamp: "Mar 15, 2025" or "2 days ago"
    - Engagement metrics: likes (❤), retweets/reposts (🔄) with counts
  - Cards have white bg, border, rounded-xl, p-5
- Cards should look authentic — use a subtle border and the platform's characteristic layout
- Use Tailwind CSS, dark mode, responsive
```

![6-social-media-embed-testimonials.svg](illustrations/testimonials/6-social-media-embed-testimonials.svg)

**Пример макета:**
```
       [H2: What people are saying]
       
 ┌────────────────────┐ ┌────────────────────┐ ┌────────────────────┐
 │ 🐦 @janecooper     │ │ 🔗 Sarah Lee       │ │ 🐦 @mikechen       │
 │ Just switched to   │ │ Proud to share our │ │ This tool is       │
 │ @ProductX and it's │ │ team's results...  │ │ incredible. Our    │
 │ been amazing! 🚀   │ │                    │ │ productivity 📈     │
 │ 12:34 PM · Mar 15  │ │ 2 days ago         │ │ 10:15 AM · Mar 14  │
 │ ❤ 24  🔄 5         │ │ ❤ 156  💬 12      │ │ ❤ 89  🔄 14       │
 └────────────────────┘ └────────────────────┘ └────────────────────┘
```

---

### 7. Split Testimonial with Company Logo

**Название:** Split Testimonial with Company Logo
**Источник:** TypeUI #7 (Pro)

**Параметры:**
- **Структура:** крупный логотип компании + цитата + фото автора в split-раскладке
- **Когда использовать:** enterprise-клиенты, узнаваемые бренды, high-trust сигнал
- **Тип:** split with logo
- **Ключевые элементы:** Left: large company logo; Right: quote + author photo + name + role

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split testimonial section with a prominent company logo:
- Two-column split layout (grid grid-cols-1 lg:grid-cols-2, gap-12)
- Left column: large company logo (centered vertically and horizontally, max-w-xs or w-48), optionally on a subtle background card
- Right column:
  - Large quote text (text-xl or text-2xl, italic, leading-relaxed)
  - Divider or spacing
  - Author section: photo (w-12 h-12 rounded-full), name (font-bold), role, company name
- Optional: a subtle background for the entire section (e.g., bg-gray-50 in light mode)
- Use Tailwind CSS, dark mode, min-h-[400px] for the section
- On mobile: logo on top, quote below
```

![7-split-testimonial-logo.svg](illustrations/testimonials/7-split-testimonial-logo.svg)

**Пример макета:**
```
 ┌──────────────────────┬──────────────────────────────────┐
 │                      │ "Partnering with ProductX has     │
 │                      │  been transformative for our      │
 │    ┌──────────┐      │  business. We've seen a 50%      │
 │    │  STRIPE  │      │  reduction in processing time."  │
 │    │   LOGO   │      │                                  │
 │    └──────────┘      │  [●] Patrick Collison            │
 │                      │  CEO @ Stripe                    │
 └──────────────────────┴──────────────────────────────────┘
```

---

### 8. Testimonial Grid with Role Categories

**Название:** Testimonial Grid with Role Categories
**Источник:** TypeUI #8 (Pro)

**Параметры:**
- **Структура:** отзывы, сгруппированные по ролям (Developer, Manager, Executive, etc.) с вкладками или секциями
- **Когда использовать:** продукт для разных персон, демонстрация ценности для разных ролей
- **Тип:** grid with role categories
- **Ключевые элементы:** Category tabs/buttons (разные роли), фильтруемая сетка отзывов, каждая карточка: роль-бейдж, цитата, фото, имя

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a testimonial section with role-based category filtering:
- Centered H2 heading
- A row of filter tabs/buttons for different roles (e.g., "All", "Developers", "Managers", "Executives", "Designers")
  - Active tab has filled bg (primary color), others are outline/ghost
- Below: grid of testimonial cards (grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3):
  - Each card has a small role badge at top (e.g., "Developer", "Manager")
  - Star rating, quote text, author photo + name + company
  - Cards can be filtered by clicking the tabs
- Tabs should have smooth transition on click
- Use Tailwind CSS, dark mode, responsive
- Cards have white bg, rounded-xl, shadow-sm, p-6
```

![8-testimonial-grid-role-categories.svg](illustrations/testimonials/8-testimonial-grid-role-categories.svg)

**Пример макета:**
```
       [H2: Loved by every role]
       
   [All] [Developers] [Managers] [Executives] [Designers]
       
 ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
 │ [DEVELOPER]     │ │ [MANAGER]       │ │ [EXECUTIVE]     │
 │ ⭐⭐⭐⭐⭐          │ │ ⭐⭐⭐⭐⭐          │ │ ⭐⭐⭐⭐⭐          │
 │ "The API is     │ │ "Team velocity  │ │ "ROI was clear  │
 │  incredible..." │ │  doubled..."    │ │  from day one..."│
 │ [●] Mike Chen   │ │ [●] Sarah Lee   │ │ [●] Jane Cooper │
 │ Sr Dev @ Acme   │ │ Eng Mgr @ Beta  │ │ VP @ Gamma      │
 └─────────────────┘ └─────────────────┘ └─────────────────┘
```

---

## Быстрый выбор паттерна

| № | Паттерн | Тип | Best for | Лицензия |
|---|---------|-----|----------|----------|
| 1 | Three-Column Testimonial Cards | cards | Универсальный блок отзывов | Free |
| 2 | Single Featured Testimonial | featured | Ключевой клиент, мощный отзыв | Free |
| 3 | Testimonial Carousel/Slider | carousel | Много отзывов, экономия места | Pro |
| 4 | Case Study Cards | case study | Измеримые результаты, B2B | Pro |
| 5 | Video Testimonials Grid | video | Видео-отзывы, аутентичность | Pro |
| 6 | Social Media Embeds | social | Twitter/LinkedIn отзывы | Pro |
| 7 | Split Testimonial + Logo | split | Enterprise, узнаваемые бренды | Pro |
| 8 | Grid + Role Categories | categories | Разные персоны, фильтрация | Pro |

---

## Flowbite-референсы (HTML/CSS примеры)

Для реализации на Tailwind CSS смотреть готовые блоки:
- https://flowbite.com/blocks/marketing/social-proof/ — все Social Proof блоки с кодом
- Каждый блок можно скопировать как HTML и адаптировать под проект

## Структура иллюстраций

Нумерация SVG-файлов соответствует нумерации TypeUI для удобства кросс-референсинга.

| # | Превью | Паттерн |
|---|--------|---------|
| 1 | ![1](illustrations/testimonials/1-three-column-testimonial-cards.svg) | Three-Column Testimonial Cards |
| 2 | ![2](illustrations/testimonials/2-single-featured-testimonial.svg) | Single Featured Testimonial |
| 3 | ![3](illustrations/testimonials/3-testimonial-carousel.svg) | Testimonial Carousel/Slider |
| 4 | ![4](illustrations/testimonials/4-testimonial-case-study-cards.svg) | Case Study Cards |
| 5 | ![5](illustrations/testimonials/5-video-testimonials-grid.svg) | Video Testimonials Grid |
| 6 | ![6](illustrations/testimonials/6-social-media-embed-testimonials.svg) | Social Media Embeds |
| 7 | ![7](illustrations/testimonials/7-split-testimonial-logo.svg) | Split Testimonial + Logo |
| 8 | ![8](illustrations/testimonials/8-testimonial-grid-role-categories.svg) | Grid + Role Categories |