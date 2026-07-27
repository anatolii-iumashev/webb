# Hero Sections

**Референсы:**
- TypeUI: https://www.typeui.sh/prompts/hero
- Flowbite: https://flowbite.com/blocks/marketing/hero/

**Источник:** TypeUI + Flowbite
**Кол-во паттернов:** 17

Герой-секция — первый экран страницы. Задача: мгновенно захватить внимание, донести ценностное предложение и направить к действию.

## Принципы герой-секции

- **Один главный заголовок** — ценностное предложение в 5-10 слов
- **Одна главная CTA** — что должен сделать пользователь
- **Визуальная иерархия** — заголовок > подзаголовок > кнопка > изображение
- **Above the fold** — всё важное видно без скролла
- **Социальное доказательство** — аватарки, логотипы, цифры (опционально)

---

## Паттерны

### 1. Centered Hero with Badge, CTAs, and Featured Image

**Название:** Centered Hero Section with Badge, CTAs, and Featured Image
**Источник:** TypeUI #1 (бесплатный)

**Параметры:**
- **Структура:** центрированный текст, бейдж сверху (новинка/анонс), 1-2 CTA кнопки, крупное изображение/мокап снизу
- **Когда использовать:** универсальный паттерн для SaaS, стартапов, лендингов
- **Тип:** centered
- **Ключевые элементы:** Badge, H1, P subheadline, 2 CTA кнопки, Dashboard/product mockup

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered hero section for a SaaS landing page with the following elements:
- A small badge/pill at the top with text "New feature 🚀" (rounded-full, bg accent color)
- A bold H1 headline (5-10 words communicating the main value proposition)
- A subheadline paragraph in muted text (1-2 lines, 15-25 words)
- Two CTA buttons side by side: primary (filled) and secondary (outline)
- A large product screenshot or dashboard mockup image below the text
- Use max-w-3xl centered container, generous padding (py-20 to py-32)
- Use Tailwind CSS, dark mode support, responsive
```

![1-centered-hero-badge-ctas.svg](illustrations/hero/1-centered-hero-badge-ctas.svg)

**Пример макета:**
```
       [BADGE: New feature 🚀]
       [H1: Value proposition]
       [P: Subheadline — 1-2 строки]
       [CTA Button] [Secondary Button]
       
       [Dashboard screenshot / product mockup]
```

---

### 2. Split Hero with Image and CTA Content

**Название:** Split Hero Section with Image and CTA Content
**Источник:** TypeUI #2 (бесплатный)

**Параметры:**
- **Структура:** две колонки — слева текст + CTA, справа изображение/иллюстрация
- **Когда использовать:** когда есть сильный визуал продукта, photo-first подход
- **Тип:** split / two-column
- **Ключевые элементы:** H1, P, CTA button(s), крупное изображение справа

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split (two-column) hero section with:
- Left column (50% width): headline H1, supporting paragraph, 1-2 CTA buttons, social proof (e.g., "Trusted by 10,000+ teams")
- Right column (50% width): a product image/illustration/screenshot filling the space
- Vertically centered content in both columns
- Use grid grid-cols-1 lg:grid-cols-2 with gap-12
- On mobile: stack vertically (image first or second — choose what fits)
- Use Tailwind CSS, dark mode support
```

![2-split-hero-image-cta.svg](illustrations/hero/2-split-hero-image-cta.svg)

**Пример макета:**
```
┌──────────────────────┬──────────────────────┐
│ H1: Value prop       │                      │
│ P: Description       │   Product image /    │
│ [CTA Button]         │   illustration       │
│ Trusted by X teams   │                      │
└──────────────────────┴──────────────────────┘
```

---

### 3. Fullscreen Video Hero with Overlay Content

**Название:** Fullscreen Video Hero Section with Overlay Content
**Источник:** TypeUI #4 (Pro)

**Параметры:**
- **Структура:** фоновое видео на весь экран, поверх — текст + CTA с полупрозрачным оверлеем
- **Когда использовать:** иммерсивные продукты, креативные индустрии, powerful first impression
- **Тип:** full-bleed / video background
- **Ключевые элементы:** Background video, dark overlay (bg-black/50), centered text + CTA

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a fullscreen video background hero section:
- A muted, looping background video covering the entire viewport (object-cover, absolute inset-0)
- A dark semi-transparent overlay on top of the video (bg-black/50 or bg-black/60)
- Centered content on top of overlay: H1 headline, subheadline paragraph, primary CTA button
- Make the section min-h-screen or h-screen
- Ensure text is white/light-colored for contrast against dark overlay
- Use Tailwind CSS, responsive
- Include a fallback background image for mobile where video may not autoplay
```

![4-fullscreen-video-hero.svg](illustrations/hero/4-fullscreen-video-hero.svg)

**Пример макета:**
```
┌─────────────────────────────────────────────┐
│  ░░░░ BACKGROUND VIDEO ░░░░░░░░░░░░░░░░░░░ │
│  ░░░░ ▓▓▓▓▓▓ OVERLAY ▓▓▓▓▓▓▓▓▓▓▓▓ ░░░░░░░ │
│  ░░░░   H1: Value prop        ░░░░░░░░░░░░ │
│  ░░░░   P: Subheadline        ░░░░░░░░░░░░ │
│  ░░░░   [CTA Button]          ░░░░░░░░░░░░ │
└─────────────────────────────────────────────┘
```

---

### 4. Hero with Stats and Converter Panel

**Название:** Hero Section with Stats and Converter Panel
**Источник:** TypeUI #7 (Pro)

**Параметры:**
- **Структура:** текст + CTA, под ними строка метрик (users, revenue, etc.) или интерактивный конвертер
- **Когда использовать:** когда важны цифры (SaaS, финтех), калькуляторы ROI
- **Тип:** centered with stats
- **Ключевые элементы:** H1, P, CTA, 3-5 stat cards (число + label), possibly converter/calculator

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a hero section with centered content and a stats/metrics row:
- Centered H1 headline and subheadline paragraph
- 1-2 CTA buttons below the text
- A row of 4-5 stat cards below the CTAs, each with:
  - Large bold number (e.g., "100K+", "$2.4M", "99.9%")
  - Small label text below the number (e.g., "Active users", "Revenue generated", "Uptime")
- Optional: an interactive converter/calculator panel (e.g., ROI calculator, currency converter)
- Cards should have subtle border/shadow, rounded corners
- Use Tailwind CSS, grid grid-cols-2 md:grid-cols-4, dark mode
```

![7-hero-stats-converter.svg](illustrations/hero/7-hero-stats-converter.svg)

**Пример макета:**
```
       H1: Value proposition
       P: Subheadline
       [CTA Button]
       
 ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
 │ 100K+│ │ $2.4M│ │ 99.9%│ │ 50+  │ │ 24/7 │
 │Users │ │Revenue│ │Uptime│ │Countries│Support│
 └──────┘ └──────┘ └──────┘ └──────┘ └──────┘
```

---

### 5. Split Hero with Feature Blocks and Portrait Image

**Название:** Split Hero Section with Feature Blocks and Portrait Image
**Источник:** TypeUI #5 (Pro)

**Параметры:**
- **Структура:** слева портрет/фото основателя, справа блоки с ключевыми фичами
- **Когда использовать:** персональный бренд, founder-led компании, personal portfolio
- **Тип:** split / portrait
- **Ключевые элементы:** Portrait photo (left), Feature blocks (right), each with icon + title + short desc

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split hero section with a portrait image and feature blocks:
- Left side: large portrait photo of founder/person (rounded corners, object-cover, fills height)
- Right side: H1 about the person/mission, then 3-4 feature blocks
- Each feature block: small icon (SVG), bold title, short description
- Blocks stacked vertically with subtle separators or spacing
- Optional: social proof badges or stats below features
- On mobile: image on top, content below
- Use Tailwind CSS, dark mode, min-h-screen for full-viewport impact
```

![5-split-hero-feature-blocks.svg](illustrations/hero/5-split-hero-feature-blocks.svg)

**Пример макета:**
```
┌──────────────┬──────────────────────────┐
│              │ H1: Founder-led mission  │
│  Portrait    │ ┌──────────────────────┐ │
│  photo       │ │ 🚀 Feature 1 — desc  │ │
│              │ │ ⚡ Feature 2 — desc  │ │
│              │ │ 🔒 Feature 3 — desc  │ │
│              │ └──────────────────────┘ │
└──────────────┴──────────────────────────┘
```

---

### 6. Split Hero with Stats and Login Card

**Название:** Split Hero with Stats and Login Card
**Источник:** TypeUI #14 (Pro)

**Параметры:**
- **Структура:** слева текст + метрики + CTA, справа форма логина/регистрации
- **Когда использовать:** продукт с аккаунтом, SaaS с self-serve онбордингом
- **Тип:** split with form
- **Ключевые элементы:** Left: H1 + P + stats + CTA; Right: login/signup form card

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split hero section with content on the left and a login/signup card on the right:
- Left column (50%): 
  - H1 headline about the product
  - Supporting paragraph
  - 2-3 stats/numbers for social proof
  - One primary CTA button
- Right column (50%):
  - A card with login/signup form (email input, password input, submit button)
  - "Sign in" or "Create account" heading
  - Optional: "Or continue with Google/GitHub" SSO buttons
- Card should have shadow, rounded corners (rounded-xl), white bg
- On mobile: stack vertically with form below content
- Use Tailwind CSS, dark mode
```

![14-split-hero-stats-login.svg](illustrations/hero/14-split-hero-stats-login.svg)

**Пример макета:**
```
┌──────────────────────┬──────────────────┐
│ H1: Welcome back     │  ┌────────────┐  │
│ P: Log in to access  │  │ Sign In     │  │
│    your dashboard    │  │ [email    ] │  │
│                      │  │ [password ] │  │
│ 📊 99.9% uptime      │  │ [Sign In  ] │  │
│ 👥 10K+ users        │  │ ── or ──   │  │
│ [Learn more →]       │  │ [Google]    │  │
│                      │  └────────────┘  │
└──────────────────────┴──────────────────┘
```

---

### 7. Centered Hero with Video Thumbnail

**Название:** Centered Hero with Video Thumbnail
**Источник:** TypeUI #8 (Pro)

**Параметры:**
- **Структура:** центрированный текст, CTA, превью видео с кнопкой play
- **Когда использовать:** продукт, который лучше показать в действии, demo-driven продукты
- **Тип:** centered with video
- **Ключевые элементы:** H1, P, CTA buttons, video thumbnail with centered play button

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered hero section with a video thumbnail:
- Centered text: H1 headline, subheadline P
- 1-2 CTA buttons below the text
- A video thumbnail image below with:
  - Rounded corners (rounded-xl)
  - Shadow/border
  - A centered play button (circle with triangle) overlaid on the thumbnail
  - Optional: "Watch demo (2 min)" text near the play button
- The thumbnail should have a subtle hover effect (scale on hover)
- Use max-w-4xl centered container
- Use Tailwind CSS, dark mode, responsive
```

![8-centered-hero-video.svg](illustrations/hero/8-centered-hero-video.svg)

**Пример макета:**
```
       H1: See it in action
       P: Watch how our product works
       [Start free trial] [Watch demo →]
       
       ┌─────────────────────────────────┐
       │                                 │
       │            ▶ PLAY               │
       │      (Video thumbnail)          │
       │                                 │
       └─────────────────────────────────┘
```

---

### 8. Centered Hero with Stats Row

**Название:** Centered Hero with Stats Row
**Источник:** TypeUI #9 (Pro)

**Параметры:**
- **Структура:** текст по центру, под ним строка из 3-4 метрик
- **Когда использовать:** социальное доказательство в первом экране, credibility boost
- **Тип:** centered with stats
- **Ключевые элементы:** H1, P, CTA buttons, metrics row (число + лейбл)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered hero section with a stats/metrics row below the CTAs:
- Centered H1 headline and subheadline
- 1-2 CTA buttons
- A horizontal row of 3-4 metrics below:
  - Each metric: large bold number + small label
  - Separated by subtle dividers or cards
- Examples: "10,000+ Customers", "99.9% Uptime", "4.9/5 Rating", "$10M+ Saved"
- Use Tailwind CSS, dark mode, grid grid-cols-2 md:grid-cols-4
- Add subtle background or border to the stat section
```

![9-centered-hero-stats-row.svg](illustrations/hero/9-centered-hero-stats-row.svg)

**Пример макета:**
```
       H1: Trusted by thousands
       P: Join 10,000+ companies already using our platform
       [Get started] [Talk to sales]
       
   10,000+      99.9%       4.9/5        $10M+
   Customers    Uptime     Rating       Saved
```

---

### 9. Full-Width Hero with Overlay and Metric Row

**Название:** Full-Width Hero with Overlay and Metric Row
**Источник:** TypeUI #10 (Pro)

**Параметры:**
- **Структура:** фоновое изображение на всю ширину, оверлей, текст слева + метрики
- **Когда использовать:** большой визуальный импакт, enterprise, brand storytelling
- **Тип:** full-bleed with overlay
- **Ключевые элементы:** Background image, gradient overlay, left-aligned text, metric row

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a full-width hero section with a background image and overlay:
- Full-width background image (object-cover, absolute inset-0)
- Gradient overlay (e.g., from black/70 via black/40 to transparent, left to right)
- Left-aligned content on top of overlay:
  - H1 headline in white
  - Subheadline paragraph in white/light gray
  - 1-2 CTA buttons
- A row of 3-4 metrics at the bottom (white text, semi-transparent)
- Ensure text has sufficient contrast against the image
- Use Tailwind CSS, min-h-[600px] or h-screen, dark mode fallback
```

![10-full-width-hero-overlay.svg](illustrations/hero/10-full-width-hero-overlay.svg)

**Пример макета:**
```
┌──────────────────────────────────────────────┐
│ ░░░░ BACKGROUND IMAGE ░░░░░░░░░░░░░░░░░░░░░ │
│ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░ │
│                                              │
│  H1: Enterprise-grade platform               │
│  P: Scale your business with confidence       │
│  [Start free trial] [Contact sales]          │
│                                              │
│  500+        99.99%       SOC2     24/7      │
│  Enterprise  Uptime     Compliant  Support   │
└──────────────────────────────────────────────┘
```

---

### 10. Centered App Hero with Phone Mockup and Social Proof

**Название:** Centered App Hero with Phone Mockup and Social Proof
**Источник:** TypeUI #11 (Pro)

**Параметры:**
- **Структура:** текст по центру, мокап телефона, логотипы клиентов или рейтинг
- **Когда использовать:** мобильные приложения, app store landing pages
- **Тип:** centered app
- **Ключевые элементы:** H1, P, app store badges (App Store + Google Play), phone mockup, customer logos/rating

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a hero section optimized for a mobile app landing page:
- Centered H1 headline about the app
- Supporting subheadline
- App Store and Google Play download buttons/badges side by side
- A phone mockup below the text showing the app screen:
  - Phone frame with rounded corners
  - Screenshot inside the frame
  - Subtle shadow behind the phone
- Social proof below: "4.9 ★ rating" or customer logos (e.g., "Featured in TechCrunch, Forbes")
- Use Tailwind CSS, max-w-4xl, centered, dark mode
```

![11-centered-app-hero-phone.svg](illustrations/hero/11-centered-app-hero-phone.svg)

**Пример макета:**
```
       H1: Your life, organized
       P: The all-in-one productivity app
       [App Store badge] [Google Play badge]
       
            ┌──────────┐
            │          │
            │  📱 APP  │
            │ SCREEN   │
            │          │
            └──────────┘
       
       ★ 4.9/5  •  1M+ Downloads  •  Featured by Apple
```

---

### 11. Editorial Hero with Featured Post and Article List

**Название:** Editorial Hero with Featured Post and Article List
**Источник:** TypeUI #12 (Pro)

**Параметры:**
- **Структура:** крупная карточка featured-поста + список статей сбоку
- **Когда использовать:** блоги, медиа, контентные сайты, news platforms
- **Тип:** editorial / content-first
- **Ключевые элементы:** Left: large featured post card (image, category, title, excerpt); Right: list of 3-4 recent articles

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create an editorial-style hero section for a blog or media site:
- Left column (60%): large featured article card with:
  - Featured image (aspect-video or aspect-square)
  - Category tag (e.g., "Technology")
  - Article title (large, bold, 2-3 lines)
  - Short excerpt (1-2 lines)
  - Author avatar + name + date
- Right column (40%): list of 3-4 recent articles:
  - Each with small thumbnail, title, date
  - Subtle separator between items
- On mobile: featured article on top, list below
- Use Tailwind CSS, dark mode, grid grid-cols-1 lg:grid-cols-3 lg:gap-8
```

![12-editorial-hero.svg](illustrations/hero/12-editorial-hero.svg)

**Пример макета:**
```
┌────────────────────────────────┬──────────────┐
│ ┌────────────────────────────┐ │ Recent       │
│ │     Featured Image         │ │ ─────────    │
│ │                            │ │ Article 2    │
│ └────────────────────────────┘ │ 14 May 2025  │
│ TECHNOLOGY                     │ ─────────    │
│ The Future of AI in 2025       │ Article 3    │
│ Exploring how AI transforms... │ 13 May 2025  │
│ By John Doe • May 15, 2025     │ ─────────    │
│                                │ Article 4    │
│                                │ 12 May 2025  │
└────────────────────────────────┴──────────────┘
```

---

### 12. Centered Hero with Dashboard Mockup

**Название:** Centered Hero with Dashboard Mockup (Announcement Pill)
**Источник:** TypeUI #6 (Pro)

**Параметры:**
- **Структура:** текст по центру + крупный скриншот дашборда, announcement pill сверху
- **Когда использовать:** B2B SaaS, аналитические продукты, dashboard-first продукты
- **Тип:** centered with dashboard
- **Ключевые элементы:** Announcement pill/badge, H1, P, CTA, large dashboard screenshot

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered hero section with an announcement pill and a dashboard mockup:
- Small announcement pill at top: "🎉 Just launched v2.0 — See what's new →" (clickable, rounded-full)
- H1 headline below the pill
- Subheadline paragraph
- 1-2 CTA buttons
- A large, prominent dashboard/product screenshot below:
  - With rounded corners, shadow (shadow-2xl)
  - Slightly overlapping with a subtle border
  - Optional: subtle glow effect
- Use Tailwind CSS, dark mode, max-w-5xl centered
```

![6-centered-hero-dashboard.svg](illustrations/hero/6-centered-hero-dashboard.svg)

**Пример макета:**
```
       [🎉 Just launched v2.0 — See what's new →]
       
       H1: Powerful analytics made simple
       P: Understand your data in real-time
       [Start free trial] [View demo]
       
       ┌──────────────────────────────────────┐
       │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐   │
       │  │ KPI │ │ KPI │ │ KPI │ │ KPI │   │
       │  └─────┘ └─────┘ └─────┘ └─────┘   │
       │  ┌────────────────────────────────┐  │
       │  │         Chart area             │  │
       │  └────────────────────────────────┘  │
       └──────────────────────────────────────┘
```

---

### 13. Split Hero with Product Screenshot and Floating Cards

**Название:** Split Hero Section with Product Screenshot and Floating Cards
**Источник:** TypeUI #3 (Pro)

**Параметры:**
- **Структура:** split layout, скриншот продукта + плавающие карточки фич
- **Когда использовать:** сложный продукт с визуальным интерфейсом, feature-rich продукт
- **Тип:** split with floating cards
- **Ключевые элементы:** Left: H1, P, CTA; Right: product screenshot + floating cards with feature highlights

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split hero section with a product screenshot and floating feature cards:
- Left column (50%): H1 headline, P subheadline, CTA button(s)
- Right column (50%): large product screenshot as background, with 2-3 floating cards:
  - Cards positioned at different offsets (use absolute positioning or translate)
  - Each card: small icon, feature title, short description
  - Cards have white background, rounded corners, shadow, slight rotation
  - Cards "float" above/around the product screenshot
- On mobile: content stacks vertically, floating cards become a feature row below
- Use Tailwind CSS, dark mode, relative + absolute positioning on the right column
```

![3-split-hero-screenshot-cards.svg](illustrations/hero/3-split-hero-screenshot-cards.svg)

**Пример макета:**
```
┌──────────────────┬──────────────────────────┐
│ H1: All-in-one   │    ┌──────────────┐      │
│     workspace    │    │ ⚡ Auto-sync  │      │
│ P: Everything    │ ┌──│  Real-time... │──┐   │
│    you need      │ │  └──────────────┘  │   │
│                  │ │                    │   │
│ [Get started →]  │ │  Product           │   │
│                  │ │  Screenshot        │   │
│                  │ │                    │   │
│                  │ │  ┌──────────────┐  │   │
│                  │ └──│ 🔒 Secure    │──┘   │
│                  │    │  End-to-end  │      │
│                  │    └──────────────┘      │
└──────────────────┴──────────────────────────┘
```

---

### 14. Centered Hero with Image Gallery

**Название:** Centered Hero with Image Gallery
**Источник:** TypeUI #15 (Pro)

**Параметры:**
- **Структура:** текст по центру, под ним галерея изображений (сетка/карусель)
- **Когда использовать:** визуальные продукты, дизайн, фотография, портфолио
- **Тип:** centered with gallery
- **Ключевые элементы:** H1, P, CTA, image collage/gallery below (3-6 images in grid)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered hero section with an image gallery/collage below:
- Centered text: H1 headline, P subheadline, CTA button
- Below: a collage/gallery of 4-6 images in an asymmetric grid:
  - Different aspect ratios for visual interest
  - Images can overlap slightly
  - Rounded corners on images (rounded-lg)
  - Subtle shadow on images
  - Grid using CSS grid with span variations (e.g., some images span 2 cols, some 2 rows)
- On mobile: simpler 2-column grid
- Use Tailwind CSS, dark mode, max-w-6xl centered
```

![15-centered-hero-gallery.svg](illustrations/hero/15-centered-hero-gallery.svg)

**Пример макета:**
```
       H1: Explore our collection
       P: Beautiful designs crafted by top creators
       [Browse gallery →]
       
       ┌──────┐ ┌────┐ ┌──────────┐
       │ Img  │ │ Img│ │  Image   │
       │  1   │ │ 2  │ │    3     │
       └──────┘ └────┘ └──────────┘
       ┌──────────┐ ┌──────┐ ┌────┐
       │  Image   │ │ Img  │ │ Img│
       │    4     │ │  5   │ │ 6  │
       └──────────┘ └──────┘ └────┘
```

---

### 15. Scene Hero with Top Navigation and Carousel

**Название:** Scene Hero with Top Navigation and Carousel
**Источник:** TypeUI #16 (Pro)

**Параметры:**
- **Структура:** навигация сверху, смена сцен/слайдов в герое
- **Когда использовать:** мульти-продуктовые компании, платформы, slideshow-style storytelling
- **Тип:** scene / carousel
- **Ключевые элементы:** Top navigation bar, full-bleed background per scene, carousel dots/arrows, content per slide

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a scene-style hero with navigation and a carousel/slideshow:
- Fixed/sticky top navigation bar with logo and menu items (transparent bg, text white)
- Full-viewport hero area with 3-4 slides/scenes that transition:
  - Each slide has a different background image/color
  - Slide content: H1, P, CTA — positioned differently per slide for variety
  - Carousel navigation: dots at bottom, prev/next arrows on sides
- Content should be centered or offset depending on the background
- Optional: auto-play with pause on hover
- Use Tailwind CSS, h-screen or min-h-screen, JavaScript for carousel
- Each scene should communicate a different product/use case
```

![16-scene-hero-carousel.svg](illustrations/hero/16-scene-hero-carousel.svg)

**Пример макета:**
```
┌──────────────────────────────────────────────┐
│  Logo    Products  About  Pricing  Contact  │ ← transparent nav
│                                              │
│           SCENE 1: Product A                 │
│       H1: Build faster with AI              │
│       [Learn more →]                        │
│                                              │
│                    ● ○ ○ ○                   │ ← carousel dots
│                    <     >                   │ ← arrows
└──────────────────────────────────────────────┘
```

---

### 16. Hero with Stadium Showcase and Feature Row

**Название:** Hero with Stadium Showcase and Feature Row
**Источник:** TypeUI #17 (Pro)

**Параметры:**
- **Структура:** крупное "стадионное" изображение (широкое, панорамное), строка фич снизу
- **Когда использовать:** hardware, масштабные продукты, event-style, product showcase
- **Тип:** stadium showcase
- **Ключевые элементы:** Asymmetric intro text, large panoramic product image, feature row at bottom

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a "stadium showcase" hero section:
- Asymmetric top section: 
  - Left side: large bold H1 headline
  - Right side: subheadline + CTA button (offset layout)
- Below: a large panoramic/stadium-style product showcase image:
  - Curved/wrapped appearance (like a stadium curve)
  - The image spans almost full width
  - High impact visual
- Bottom: a horizontal feature row with 3-4 features:
  - Each with icon, title, description
  - In a grid or flex row
- Use Tailwind CSS, overflow handling for the curved image effect, dark mode
```

![17-stadium-showcase.svg](illustrations/hero/17-stadium-showcase.svg)

**Пример макета:**
```
┌──────────────────────────────────────────────┐
│                                              │
│  H1: Experience          P: The future       │
│       the future         [Get started →]     │
│                                              │
│     ┌──────────────────────────────────┐     │
│    /  ╭────────────────────────────────╮\    │
│   /  │    Stadium-style panoramic      │ \   │
│  /   │    product showcase image       │  \  │
│  \   ╰────────────────────────────────╯  /  │
│   \____________________________________/     │
│                                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐     │
│  │ Feature  │ │ Feature  │ │ Feature  │     │
│  │    1     │ │    2     │ │    3     │     │
│  └──────────┘ └──────────┘ └──────────┘     │
└──────────────────────────────────────────────┘
```

---

### 17. Three-Tile Image Hero

**Название:** Three-Tile Image Hero
**Источник:** TypeUI #13 (Pro)

**Параметры:**
- **Структура:** три крупных тайла-изображения с оверлеем текста
- **Когда использовать:** портфолио, креативные агентства, visual-first бренды
- **Тип:** three-tile
- **Ключевые элементы:** 3 large image tiles in a row, text overlay on each, lead-in text above

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a "three-tile" hero section:
- Top: lead-in text or H1 centered above the tiles (or overlaid on the first tile)
- Below: three large image tiles in a horizontal row:
  - Each tile is a clickable card with:
    - Background image (object-cover)
    - Semi-transparent overlay (dark gradient at bottom)
    - Title text and category label at the bottom of each tile
  - Tiles have equal width (1/3 each)
  - Subtle gap between tiles
  - Hover: overlay darkens slightly, subtle scale effect
- On mobile: tiles stack vertically
- Use Tailwind CSS, grid grid-cols-1 md:grid-cols-3, dark mode
```

![13-three-tile-hero.svg](illustrations/hero/13-three-tile-hero.svg)

**Пример макета:**
```
       H1: Our latest work
       
 ┌──────────┐ ┌──────────┐ ┌──────────┐
 │          │ │          │ │          │
 │  Image   │ │  Image   │ │  Image   │
 │    1     │ │    2     │ │    3     │
 │          │ │          │ │          │
 │ BRANDING │ │ WEB DEV  │ │ MOBILE   │
 │ Project  │ │ Project  │ │ Project  │
 └──────────┘ └──────────┘ └──────────┘
```

---

## Быстрый выбор паттерна

| № | Паттерн | Тип | Best for | Лицензия |
|---|---------|-----|----------|----------|
| 1 | Centered Hero + Badge + Image | centered | SaaS, стартапы | Free |
| 2 | Split Hero + Image | split | Сильный визуал | Free |
| 3 | Fullscreen Video Hero | video bg | Иммерсивные продукты | Pro |
| 4 | Hero + Stats + Converter | centered stats | SaaS, финтех | Pro |
| 5 | Split + Feature Blocks + Portrait | split | Персональный бренд | Pro |
| 6 | Split + Stats + Login Card | split form | Self-serve SaaS | Pro |
| 7 | Centered + Video Thumbnail | centered video | Demo-driven | Pro |
| 8 | Centered + Stats Row | centered stats | Соц. доказательство | Pro |
| 9 | Full-Width + Overlay + Metrics | full-bleed | Enterprise | Pro |
| 10 | Centered App + Phone Mockup | centered app | Мобильные приложения | Pro |
| 11 | Editorial + Featured Post | editorial | Блоги, медиа | Pro |
| 12 | Centered + Dashboard Mockup | centered dashboard | B2B SaaS | Pro |
| 13 | Split + Screenshot + Floating Cards | split cards | Feature-rich | Pro |
| 14 | Centered + Image Gallery | centered gallery | Визуальные продукты | Pro |
| 15 | Scene Hero + Carousel | carousel | Мульти-продукты | Pro |
| 16 | Stadium Showcase + Features | stadium | Hardware, event | Pro |
| 17 | Three-Tile Image | tiles | Портфолио, агентства | Pro |

---

## Принципы герой-секции (чек-лист)

- [x] **Один главный заголовок** — ценностное предложение в 5-10 слов
- [x] **Одна главная CTA** — что должен сделать пользователь
- [x] **Визуальная иерархия** — заголовок > подзаголовок > кнопка > изображение
- [x] **Above the fold** — всё важное видно без скролла
- [x] **Социальное доказательство** — аватарки, логотипы, цифры (опционально)
- [x] **Адаптивность** — mobile-first, корректно на всех breakpoints
- [x] **Dark mode** — поддержка светлой и тёмной темы
- [x] **Доступность** — контраст, alt-тексты, aria-лейблы

## Flowbite-референсы (HTML/CSS примеры)

Для реализации на Tailwind CSS смотреть готовые блоки:
- https://flowbite.com/blocks/marketing/hero/ — все Hero-блоки с кодом
- Каждый блок можно скопировать как HTML и адаптировать под проект

## Структура иллюстраций

Нумерация SVG-файлов соответствует нумерации TypeUI для удобства кросс-референсинга.

| # | Превью | Паттерн |
|---|--------|---------|
| 1 | ![1](illustrations/hero/1-centered-hero-badge-ctas.svg) | Centered Hero + Badge + CTAs |
| 2 | ![2](illustrations/hero/2-split-hero-image-cta.svg) | Split Hero + Image |
| 4 | ![4](illustrations/hero/4-fullscreen-video-hero.svg) | Fullscreen Video Hero |
| 7 | ![7](illustrations/hero/7-hero-stats-converter.svg) | Stats + Converter |
| 5 | ![5](illustrations/hero/5-split-hero-feature-blocks.svg) | Split + Feature Blocks + Portrait |
| 14 | ![14](illustrations/hero/14-split-hero-stats-login.svg) | Split + Stats + Login Card |
| 8 | ![8](illustrations/hero/8-centered-hero-video.svg) | Centered + Video Thumbnail |
| 9 | ![9](illustrations/hero/9-centered-hero-stats-row.svg) | Centered + Stats Row |
| 10 | ![10](illustrations/hero/10-full-width-hero-overlay.svg) | Full-Width + Overlay + Metrics |
| 11 | ![11](illustrations/hero/11-centered-app-hero-phone.svg) | App Hero + Phone Mockup |
| 12 | ![12](illustrations/hero/12-editorial-hero.svg) | Editorial + Featured Post |
| 6 | ![6](illustrations/hero/6-centered-hero-dashboard.svg) | Centered + Dashboard Mockup |
| 3 | ![3](illustrations/hero/3-split-hero-screenshot-cards.svg) | Split + Screenshot + Floating Cards |
| 15 | ![15](illustrations/hero/15-centered-hero-gallery.svg) | Centered + Image Gallery |
| 16 | ![16](illustrations/hero/16-scene-hero-carousel.svg) | Scene Hero + Carousel |
| 17 | ![17](illustrations/hero/17-stadium-showcase.svg) | Stadium Showcase + Features |
| 13 | ![13](illustrations/hero/13-three-tile-hero.svg) | Three-Tile Image Hero |
