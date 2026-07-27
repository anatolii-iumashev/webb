# Team Sections

**Референсы:**
- TypeUI: https://www.typeui.sh/prompts/team
- Flowbite: https://flowbite.com/blocks/marketing/team/

**Источник:** TypeUI + Flowbite
**Кол-во паттернов:** 8

Секции, представляющие команду. Задача: показать людей за продуктом, создать доверие через аутентичные профили.

## Принципы командной секции

- **Аутентичные фото** — не стоковые, реальные люди
- **Краткое био** — 1-2 предложения
- **Соцсети** — LinkedIn, Twitter (опционально)
- **Человеческое лицо** — показать личность, не только должность

---

## Паттерны

### 1. Three-Column Team Grid

**Название:** Three-Column Team Grid
**Источник:** TypeUI #1 (Free)

**Параметры:**
- **Структура:** сетка 3×N, фото + имя + роль + краткое био + соцсети
- **Когда использовать:** стандартная страница команды
- **Тип:** three-column grid
- **Ключевые элементы:** Heading H2, paragraph intro, 3-column grid of member cards with photo, name, role, bio, social links

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a three-column team grid section:
- Centered H2: "Meet our team" and supporting paragraph
- Grid of 6 team member cards (3 columns × 2 rows):
  - Circular or rounded avatar photo placeholder (w-24 h-24, bg-gray-200, rounded-full)
  - Member name (text-lg, font-semibold)
  - Role/title (text-sm, text-gray-500)
  - Short bio (text-sm, text-gray-600, 2-3 lines)
  - Social media icons: LinkedIn, Twitter (small, muted, horizontal row)
- Cards centered text, padding, subtle hover effect
- grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8
- Use Tailwind CSS, dark mode, py-20
```

![1-three-column-team-grid.svg](illustrations/team/1-three-column-team-grid.svg)

**Пример макета:**
```
  [H2: Meet our team]
  [P: We're a group of...]
  
 ┌──────────┐ ┌──────────┐ ┌──────────┐
 │  (Photo) │ │  (Photo) │ │  (Photo) │
 │  Name    │ │  Name    │ │  Name    │
 │  Role    │ │  Role    │ │  Role    │
 │  Bio...  │ │  Bio...  │ │  Bio...  │
 │  in|tw   │ │  in|tw   │ │  in|tw   │
 └──────────┘ └──────────┘ └──────────┘
```

---

### 2. Leadership Spotlight (Large Cards)

**Название:** Leadership Spotlight with Large Cards
**Источник:** TypeUI #2 (Pro)

**Параметры:**
- **Структура:** крупные карточки для руководства + меньшие для команды
- **Когда использовать:** иерархическая структура, leadership focus
- **Тип:** leadership + team grid
- **Ключевые элементы:** 2 large leadership cards at top (CEO, CTO), 4 smaller team cards below

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a leadership-focused team section:
- Top row: 2 large leadership cards spanning more width (CEO, CTO):
  - Larger photo (w-32 h-32, rounded-full)
  - Name, title, detailed bio (3-4 lines)
  - Social links
  - Cards: lg:col-span-3 in a 6-col grid
- Bottom: 4 smaller team member cards in a row:
  - Smaller photo (w-20 h-20)
  - Name and role only, minimal bio
- Section heading: "Leadership" with subheading
- Use grid grid-cols-1 lg:grid-cols-6 gap-6
- Tailwind CSS, dark mode, py-20
```

![2-leadership-spotlight.svg](illustrations/team/2-leadership-spotlight.svg)

**Пример макета:**
```
  H2: Leadership
 ┌─────────────────────┐ ┌─────────────────────┐
 │   (Large Photo)     │ │   (Large Photo)     │
 │   CEO Name          │ │   CTO Name          │
 │   Full bio...       │ │   Full bio...       │
 └─────────────────────┘ └─────────────────────┘
 
  H3: The Team
 ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
 │(Photo) │ │(Photo) │ │(Photo) │ │(Photo) │
 │Name    │ │Name    │ │Name    │ │Name    │
 └────────┘ └────────┘ └────────┘ └────────┘
```

---

### 3. Circular Photo Grid

**Название:** Circular Photo Grid
**Источник:** TypeUI #3 (Free)

**Параметры:**
- **Структура:** круглые фото в сетке, минимальный текст
- **Когда использовать:** визуальный фокус на людях, минималистичный
- **Тип:** circular grid
- **Ключевые элементы:** Round avatar photos, name + role only below each, no bio

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a circular photo grid team section:
- Centered H2: "Our team"
- Grid of 8 team members with circular photos:
  - Large circle avatar (w-28 h-28, rounded-full, bg-gray-200)
  - Name only below (text-sm, font-medium, centered)
  - Role below name (text-xs, text-gray-500)
  - No bio, minimal design
- 4 columns on desktop, 2 on mobile
- Each circle could have a subtle border or hover effect (scale, shadow)
- grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-8
- Use Tailwind CSS, dark mode, py-16
```

![3-circular-photo-grid.svg](illustrations/team/3-circular-photo-grid.svg)

**Пример макета:**
```
  H2: Our team
  
  (○)  (○)  (○)  (○)
  Name Name Name Name
  Role Role Role Role
  
  (○)  (○)  (○)  (○)
  Name Name Name Name
  Role Role Role Role
```

---

### 4. Split Team Intro with Group Photo

**Название:** Split Team Intro with Group Photo
**Источник:** TypeUI #4 (Pro)

**Параметры:**
- **Структура:** текст о команде + групповое фото
- **Когда использовать:** компактная подача, about page
- **Тип:** split with group photo
- **Ключевые элементы:** Left: heading + description + CTA; Right: large group photo

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split team section with a group photo:
- Left column (50%):
  - H2: "We're on a mission to..."
  - Paragraph about team culture/values (2-3 lines)
  - Team stats: "30+ team members", "10+ countries", "Remote-first"
  - Optional CTA: "Join our team →"
- Right column (50%):
  - Large group photo/office photo (rounded-xl, object-cover)
  - Photo fills the column height
- Vertically centered content
- On mobile: text on top, photo below
- Use grid grid-cols-1 lg:grid-cols-2 gap-12
- Tailwind CSS, dark mode, py-20
```

![4-split-team-group-photo.svg](illustrations/team/4-split-team-group-photo.svg)

**Пример макета:**
```
 ┌──────────────────┬──────────────────┐
 │ H2: We're on a   │                  │
 │     mission to.. │   Group Photo    │
 │ P: Our team...   │                  │
 │                  │                  │
 │ 👥 30+ members   │                  │
 │ 🌍 10+ countries │                  │
 │ [Join us →]      │                  │
 └──────────────────┴──────────────────┘
```

---

### 5. Team Cards with Hover Details

**Название:** Team Cards with Hover Details
**Источник:** TypeUI #5 (Pro)

**Параметры:**
- **Структура:** фото, при наведении — био и соцсети
- **Когда использовать:** интерактивная подача, больше информации без clutter
- **Тип:** hover-reveal cards
- **Ключевые элементы:** Photo card with bio/social revealed on hover via overlay

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create interactive team cards that reveal details on hover:
- Grid of 6 team member cards:
  - Default state: large photo (aspect-square, object-cover, rounded-xl), name + role below
  - On hover: dark overlay slides up from bottom revealing:
    - Short bio (2 lines, white text)
    - Social media icons (LinkedIn, Twitter, GitHub)
  - Smooth transition (transition-all duration-300)
- Cards have subtle shadow, hover:shadow-lg
- grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6
- Use group hover pattern: group relative overflow-hidden
- Tailwind CSS, dark mode, py-20
```

![5-team-cards-hover-details.svg](illustrations/team/5-team-cards-hover-details.svg)

**Пример макета:**
```
 ┌──────────┐ ┌──────────┐ ┌──────────┐
 │          │ │          │ │          │
 │  Photo   │ │  Photo   │ │  Photo   │ ← hover → bio overlay
 │          │ │          │ │          │
 │ Name     │ │ Name     │ │ Name     │
 │ Role     │ │ Role     │ │ Role     │
 └──────────┘ └──────────┘ └──────────┘
```

---

### 6. Horizontal Scroll Team Row

**Название:** Horizontal Scroll Team Row
**Источник:** TypeUI #6 (Pro)

**Параметры:**
- **Структура:** горизонтальный скролл карточек команды
- **Когда использовать:** большая команда, мобильные
- **Тип:** horizontal scroll
- **Ключевые элементы:** Scrollable row of cards with left/right arrow navigation

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a horizontally scrollable team row:
- Section heading H2: "Our growing team"
- A horizontal row of team cards that scrolls:
  - Container: overflow-x-auto, flex, gap-4, snap-x snap-mandatory
  - Each card: min-w-[200px], snap-start
  - Photo (rounded-2xl, w-full, aspect-square)
  - Name + role below photo
- Left/right scroll arrow buttons (optional, positioned on sides)
- Scrollbar styled or hidden (scrollbar-hide)
- On mobile: same behavior, cards at full or near-full width
- Use Tailwind CSS, dark mode, py-16
```

![6-horizontal-scroll-team-row.svg](illustrations/team/6-horizontal-scroll-team-row.svg)

**Пример макета:**
```
  H2: Our growing team
  ← ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐ →
    |Pic | |Pic | |Pic | |Pic | |Pic |
    |Name| |Name| |Name| |Name| |Name|
    └────┘ └────┘ └────┘ └────┘ └────┘
```

---

### 7. Team Grid with Role Categories

**Название:** Team Grid with Role Categories
**Источник:** TypeUI #7 (Pro)

**Параметры:**
- **Структура:** команда сгруппирована по отделам/функциям
- **Когда использовать:** крупные компании, разные департаменты
- **Тип:** categorized grid
- **Ключевые элементы:** Department headers with colored badges, members grouped under each

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a team section organized by department/role categories:
- Section heading: "Our team by department"
- Department groups, each with:
  - Colored badge header: "Engineering", "Design", "Marketing", "Operations", "Sales"
  - 3-5 team member cards below each header
  - Each card: small photo (w-12 h-12, rounded-full), name, role
- Multi-column layout: each department in its own column/section
- Badges: text-xs, px-3 py-1, rounded-full, different colors per department
- Grid: grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8
- Use Tailwind CSS, dark mode, py-20
```

![7-team-grid-role-categories.svg](illustrations/team/7-team-grid-role-categories.svg)

**Пример макета:**
```
  Engineering         Design              Marketing
  (○) Alex — Lead     (○) Sam — Head      (○) Jo — Director
  (○) Kim — Sr Dev    (○) Pat — UI/UX     (○) Lee — Content
  (○) Max — DevOps    (○) Ari — Brand     (○) Rae — SEO
  
  Operations          Sales
  (○) Tom — Dir       (○) Ben — Head
  (○) Mia — HR        (○) Zoe — AE
```

---

### 8. Minimal Team List

**Название:** Minimal Team List
**Источник:** TypeUI #8 (Free)

**Параметры:**
- **Структура:** список имён и ролей без фото
- **Когда использовать:** минималистичный дизайн, текст-ориентированный
- **Тип:** minimal list
- **Ключевые элементы:** Clean typographic list: name — role, with subtle separators

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a minimal, text-only team list section:
- Centered H2: "Our team"
- A clean list of team members without photos:
  - Each row: Name (font-medium) — Role (text-gray-500)
  - Horizontal separator between rows (border-b, border-gray-100)
  - Generous vertical padding within rows (py-3 or py-4)
- Optional: small department tag on the right side
- Max-w-2xl or max-w-3xl centered container
- Clean typography, font-serif or font-sans depending on brand
- On mobile: name and role can stack
- Use Tailwind CSS, dark mode, py-16
```

![8-minimal-team-list.svg](illustrations/team/8-minimal-team-list.svg)

**Пример макета:**
```
  H2: Our team
  
  Alice Johnson — CEO & Co-founder
  ─────────────────────────────────
  Bob Chen — CTO & Co-founder
  ─────────────────────────────────
  Carol Davis — VP of Engineering
  ─────────────────────────────────
  Dave Wilson — Head of Design
  ─────────────────────────────────
  Eve Martinez — Head of Marketing
```

---

## Быстрый выбор паттерна

| № | Паттерн | Тип | Best for | Лицензия |
|---|---------|-----|----------|----------|
| 1 | Three-Column Team Grid | grid | Стандартная страница команды | Free |
| 2 | Leadership Spotlight | leadership+grid | Иерархия, leadership focus | Pro |
| 3 | Circular Photo Grid | circular | Визуальный фокус на людях | Free |
| 4 | Split Team + Group Photo | split | Компактная подача | Pro |
| 5 | Team Cards + Hover Details | hover-reveal | Интерактивная подача | Pro |
| 6 | Horizontal Scroll Team Row | scroll | Большая команда, mobile | Pro |
| 7 | Team Grid + Role Categories | categorized | Крупные компании | Pro |
| 8 | Minimal Team List | minimal list | Минимализм, текст-ориентированный | Free |

---

## Принципы командной секции (чек-лист)

- [x] **Аутентичные фото** — не стоковые, реальные люди
- [x] **Краткое био** — 1-2 предложения
- [x] **Соцсети** — LinkedIn, Twitter (опционально)
- [x] **Человеческое лицо** — показать личность, не только должность
- [x] **Адаптивность** — mobile-first, корректная сетка на всех breakpoints
- [x] **Dark mode** — поддержка светлой и тёмной темы
- [x] **Доступность** — alt-тексты для фото, контраст

## Flowbite-референсы (HTML/CSS примеры)

Для реализации на Tailwind CSS смотреть готовые блоки:
- https://flowbite.com/blocks/marketing/team/ — все Team блоки с кодом

## Структура иллюстраций

| # | Превью | Паттерн |
|---|--------|---------|
| 1 | ![1](illustrations/team/1-three-column-team-grid.svg) | Three-Column Team Grid |
| 2 | ![2](illustrations/team/2-leadership-spotlight.svg) | Leadership Spotlight |
| 3 | ![3](illustrations/team/3-circular-photo-grid.svg) | Circular Photo Grid |
| 4 | ![4](illustrations/team/4-split-team-group-photo.svg) | Split Team + Group Photo |
| 5 | ![5](illustrations/team/5-team-cards-hover-details.svg) | Team Cards + Hover Details |
| 6 | ![6](illustrations/team/6-horizontal-scroll-team-row.svg) | Horizontal Scroll Team Row |
| 7 | ![7](illustrations/team/7-team-grid-role-categories.svg) | Team Grid + Role Categories |
| 8 | ![8](illustrations/team/8-minimal-team-list.svg) | Minimal Team List |
