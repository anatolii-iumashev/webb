# Contact Sections

**Референсы:**
- TypeUI: https://www.typeui.sh/prompts/contact
- Flowbite: https://flowbite.com/blocks/marketing/contact/

**Источник:** TypeUI + Flowbite
**Кол-во паттернов:** 9

Секции с контактной информацией и формами обратной связи. Задача: сделать взаимодействие простым, организовать контактные данные и поля формы, снизить трение перед отправкой сообщения.

## Принципы контактной секции

- **Минимум полей** — только необходимое (обычно Name, Email, Message)
- **Чёткие лейблы** — пользователь должен понимать что заполнять
- **Валидация на лету** — понятные сообщения об ошибках
- **Confirmation state** — сообщение об успешной отправке + next step
- **Privacy notice** — ссылка на политику конфиденциальности
- **Множественные каналы** — email, phone, chat, physical address (где уместно)
- **Социальное доказательство** — «We reply within 2 hours», аватарки поддержки

---

## Паттерны

### 1. Centered Contact Form Section

**Название:** Centered Contact Form with Heading, Supporting Copy, and Dual Actions
**Источник:** TypeUI #1 (Free)

**Параметры:**
- **Структура:** центрированный заголовок + подзаголовок, форма по центру (Name, Email, Subject, Message), две кнопки (Submit + Alternative action)
- **Когда использовать:** универсальная контактная страница, простой сбор обращений
- **Тип:** centered form
- **Ключевые элементы:** H2, P supporting copy, stacked form fields, Submit button + secondary link/button

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a centered contact form section:
- Centered heading: "Get in touch" (H2, bold, tracking-tight)
- Supporting subheadline paragraph (1-2 sentences, muted text)
- A stacked form below the text with these fields:
  - Full Name (text input, required)
  - Email address (email input, required)
  - Subject (text input, optional)
  - Message (textarea, 4-5 rows, required)
- Each field: label above, input with border, rounded-lg, focus ring
- Two actions at the bottom of the form:
  - Primary: "Send Message" button (filled, full-width on mobile)
  - Secondary: "Or email us directly →" link below
- Privacy notice below the buttons: small text, link to privacy policy
- Center the form: max-w-lg or max-w-xl mx-auto
- Use Tailwind CSS, dark mode support, responsive
- Add subtle card background (bg-white dark:bg-zinc-900), rounded-2xl, shadow-sm
```

![1-centered-contact-form.svg](illustrations/contact/1-centered-contact-form.svg)

**Пример макета:**
```
            H2: Get in touch
            P: We'd love to hear from you. 
               Fill out the form and we'll reply within 24 hours.

       ┌─────────────────────────────────┐
       │  Full Name                      │
       │  ┌─────────────────────────┐    │
       │  │                         │    │
       │  └─────────────────────────┘    │
       │  Email Address                  │
       │  ┌─────────────────────────┐    │
       │  │                         │    │
       │  └─────────────────────────┘    │
       │  Subject                        │
       │  ┌─────────────────────────┐    │
       │  │                         │    │
       │  └─────────────────────────┘    │
       │  Message                        │
       │  ┌─────────────────────────┐    │
       │  │                         │    │
       │  │                         │    │
       │  └─────────────────────────┘    │
       │  [     Send Message      ]      │
       │  Or email us directly →         │
       │  🔒 Your data is safe. Privacy  │
       └─────────────────────────────────┘
```

---

### 2. Full-Width Contact Directory Section

**Название:** Full-Width Contact Directory with Split Headline, Media, and Multi-Band Contact Info
**Источник:** TypeUI #2 (Free)

**Параметры:**
- **Структура:** разделённый заголовок (слева H2, справа P), полноширокое изображение/карта, multi-band контактная информация (Email, Phone, Address, Social — каждая в своей полосе/карточке)
- **Когда использовать:** физический бизнес, офис, несколько каналов связи, карта
- **Тип:** full-width directory
- **Ключевые элементы:** Split headline, full-width image/map, contact bands (email, phone, address, social), icons

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a full-width contact directory section:
- Top split headline: left side H2 "Contact us", right side short description paragraph
- Below: a full-width image or static map placeholder (aspect-[21/9] or aspect-[3/1], rounded-xl)
- Below the image: a multi-band contact directory with 4 horizontal cards/bands:
  - Each band has: icon (left), contact label (e.g., "Email"), contact value (e.g., "hello@company.com")
  - Bands arranged in a 2x2 grid on desktop, stacked on mobile
  - Examples: Email, Phone, Office Address, Social Media / Twitter
- Each band has subtle border, rounded-lg, hover effect
- Use Tailwind CSS, dark mode, responsive
- Icons: use simple SVG (envelope, phone, map-pin, message-circle)
```

![2-full-width-contact-directory.svg](illustrations/contact/2-full-width-contact-directory.svg)

**Пример макета:**
```
┌──────────────────────────────────────────────┐
│ H2: Contact us          P: We're here to     │
│                          help. Reach out via  │
│                          any channel below.   │
├──────────────────────────────────────────────┤
│                                              │
│         [ Full-Width Map / Image ]           │
│                                              │
├──────────────────────────────────────────────┤
│ ┌───────────────┐  ┌───────────────────────┐ │
│ │ ✉  Email      │  │ 📞  Phone             │ │
│ │ hello@co.com  │  │ +1 (555) 000-0000     │ │
│ └───────────────┘  └───────────────────────┘ │
│ ┌───────────────┐  ┌───────────────────────┐ │
│ │ 📍  Office     │  │ 💬  Social            │ │
│ │ 123 Main St   │  │ @companyname          │ │
│ └───────────────┘  └───────────────────────┘ │
└──────────────────────────────────────────────┘
```

---

### 3. Two-Column Contact Form Section

**Название:** Two-Column Split Contact — Form Left, Contact Info Right
**Источник:** TypeUI #3 (Pro)

**Параметры:**
- **Структура:** слева форма обратной связи, справа контактная информация (адрес, email, телефон, social links)
- **Когда использовать:** стандартная контактная страница с формой и данными, B2B
- **Тип:** split form + info
- **Ключевые элементы:** Left: form (Name, Email, Company, Message, Submit); Right: contact details (Email, Phone, Address, Map thumbnail, Social links)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a two-column contact section with form on left and contact info on right:
- Left column (50-60%):
  - H2: "Send us a message"
  - Form fields stacked: Name, Email, Company (optional), Message textarea
  - Submit button (filled, brand color)
  - Privacy notice small text below button
- Right column (40-50%):
  - H3: "Contact information"
  - List of contact items, each with icon + label + value:
    - Email address
    - Phone number
    - Office address
  - Small map thumbnail or illustration
  - Social media links row (GitHub, Twitter, LinkedIn icons)
- Use grid grid-cols-1 lg:grid-cols-2 gap-12
- On mobile: form stacks above contact info
- Form card: bg-white dark:bg-zinc-900, rounded-xl, shadow-sm, p-8
- Use Tailwind CSS, dark mode
```

![3-two-column-split-contact.svg](illustrations/contact/3-two-column-split-contact.svg)

**Пример макета:**
```
┌──────────────────────────────┬─────────────────────┐
│ Send us a message            │ Contact information  │
│                              │                     │
│ ┌────────────────────────┐   │ ✉ hello@company.com │
│ │ Name                   │   │ 📞 +1 (555) 000-0000 │
│ └────────────────────────┘   │ 📍 123 Main Street   │
│ ┌────────────────────────┐   │    San Francisco, CA │
│ │ Email                  │   │                     │
│ └────────────────────────┘   │ ┌─────────────────┐  │
│ ┌────────────────────────┐   │ │  [Map preview]  │  │
│ │ Company (optional)      │   │ └─────────────────┘  │
│ └────────────────────────┘   │                     │
│ ┌────────────────────────┐   │ 🐦  💼  📷  🐙      │
│ │ Message                │   │                     │
│ │                        │   │                     │
│ └────────────────────────┘   │                     │
│ [  Send Message  ]           │                     │
│ 🔒 Privacy policy            │                     │
└──────────────────────────────┴─────────────────────┘
```

---

### 4. Centered Help Contact Section

**Название:** Centered Help Contact with Category Routing, Popular Guides, and Fallback Form
**Источник:** TypeUI #4 (Pro)

**Параметры:**
- **Структура:** центрированный поиск/категории помощи, популярные статьи/гайды, fallback-форма «Still need help?»
- **Когда использовать:** support/help центр, SaaS, снижение нагрузки на поддержку
- **Тип:** help center / self-service
- **Ключевые элементы:** Search bar (optional), category cards (3-4), popular guides list, fallback contact form at bottom

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a help center contact section that routes users before showing the form:
- Top centered heading: "How can we help you?" (H2)
- Optional: a search bar (large input with magnifying glass icon, rounded-full)
- Below: 3-4 category cards in a grid:
  - Each card: icon, category title, short description, "Browse articles →" link
  - Examples: "Account & Billing", "Technical Support", "API & Integrations", "General FAQ"
  - Cards: bg-white, rounded-xl, border, hover shadow transition
- Below cards: "Popular guides" section with 3-4 article links (title + arrow)
- At bottom: a divider + "Still need help?" heading + compact contact form:
  - Email and Message fields only
  - Submit button
  - "We typically reply within 2 hours" assurance text
- Use Tailwind CSS, dark mode, max-w-4xl centered
```

![4-centered-help-contact.svg](illustrations/contact/4-centered-help-contact.svg)

**Пример макета:**
```
       H2: How can we help you?

       ┌─────────────────────────────────────┐
       │ 🔍  Search for help articles...     │
       └─────────────────────────────────────┘

 ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
 │ 💳 Account   │ │ 🔧 Technical │ │ 🔌 API &     │ │ ❓ General   │
 │ & Billing    │ │ Support      │ │ Integrations │ │ FAQ          │
 │ Browse →     │ │ Browse →     │ │ Browse →     │ │ Browse →     │
 └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘

       Popular guides:
       → How to reset your password
       → Understanding your bill
       → API authentication guide
       → Troubleshooting common errors

       ───────────────────────────────

       Still need help?
       [   Email   ]  [   Message   ]  [  Send  ]
       ⚡ We typically reply within 2 hours
```

---

### 5. Help Hub Contact Page

**Название:** Help Hub — Knowledge Surface + «Still Need Help» Contact Split
**Источник:** TypeUI #5 (Pro)

**Параметры:**
- **Структура:** полноценный help hub: слева база знаний (статьи, категории), справа контактная форма
- **Когда использовать:** масштабный support-портал, сложный продукт с документацией
- **Тип:** split help hub
- **Ключевые элементы:** Left: knowledge base categories + popular articles; Right: "Still need help?" contact form

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a split help hub contact page:
- Left column (55-60%):
  - H2: "Help & Support"
  - P: introductory text about the knowledge base
  - 3 knowledge base category sections, each with:
    - Category title (e.g., "Getting Started", "Account Management", "Troubleshooting")
    - 3-4 article links below each (title only, link style)
  - "View all articles →" link at bottom
- Right column (40-45%):
  - A card with "Can't find what you need?" heading
  - Contact form inside the card:
    - Name, Email, Topic dropdown, Message
    - Submit button
  - Response time assurance
- Use grid grid-cols-1 lg:grid-cols-3 gap-8 (left spans 2, right spans 1)
- Use Tailwind CSS, dark mode, responsive
```

![5-help-hub-contact.svg](illustrations/contact/5-help-hub-contact.svg)

**Пример макета:**
```
┌─────────────────────────────────────┬──────────────────┐
│ Help & Support                      │ ┌──────────────┐ │
│ Find answers, step-by-step          │ │ Can't find   │ │
│ guides, and troubleshooting tips.   │ │ what you     │ │
│                                     │ │ need?        │ │
│ 🚀 Getting Started                  │ │              │ │
│   → Quick start guide               │ │ [Name      ] │ │
│   → Installation overview           │ │ [Email     ] │ │
│   → First-time setup                │ │ [Topic  ▾  ] │ │
│   → Dashboard walkthrough           │ │ [Message   ] │ │
│                                     │ │              │ │
│ 👤 Account Management               │ │ [   Send    ] │ │
│   → Profile settings                │ │              │ │
│   → Team & permissions              │ │ ⚡ Reply in  │ │
│   → Billing & plans                 │ │    2 hours   │ │
│                                     │ └──────────────┘ │
│ 🔧 Troubleshooting                  │                  │
│   → Common errors                   │                  │
│   → Connectivity issues             │                  │
│   → Performance optimization        │                  │
│                                     │                  │
│ View all articles →                 │                  │
└─────────────────────────────────────┴──────────────────┘
```

---

### 6. Contact Info Band With Centered Form

**Название:** Three-Up Info Band Over Extended Lead Form
**Источник:** TypeUI #6 (Pro)

**Параметры:**
- **Структура:** три информационные карточки-бэнд сверху (Email, Phone, Office), под ними расширенная форма для лида
- **Когда использовать:** B2B, квалификация лидов, когда нужна расширенная форма
- **Тип:** info band + extended form
- **Ключевые элементы:** 3 contact info cards in a row, centered extended form below (more fields: Company, Role, Budget, etc.)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a contact section with an info band and extended lead form:
- Top: a row of 3 contact info cards (centered, max-w-4xl):
  - Card 1: 📧 icon, "Email", "hello@company.com", "We reply within 24h"
  - Card 2: 📞 icon, "Phone", "+1 (555) 000-0000", "Mon-Fri 9am-6pm EST"
  - Card 3: 📍 icon, "Office", "123 Main St, San Francisco", "Come say hello"
  - Cards: bg-white rounded-xl shadow-sm border, equal width
- Below: an extended lead qualification form:
  - H3: "Tell us about your project"
  - Fields (2-column grid on desktop): Full Name, Work Email, Company, Role, 
    Project Type (dropdown), Budget Range (dropdown), Message (full-width textarea)
  - Submit button: "Submit Inquiry"
  - Privacy notice
- Use grid-cols-1 md:grid-cols-3 for cards, grid-cols-2 for form fields
- Use Tailwind CSS, dark mode, max-w-3xl centered container
```

![6-contact-info-band-form.svg](illustrations/contact/6-contact-info-band-form.svg)

**Пример макета:**
```
 ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
 │ 📧 Email      │ │ 📞 Phone      │ │ 📍 Office     │
 │ hello@co.com │ │ +1 555-0000  │ │ 123 Main St  │
 │ Reply 24h    │ │ M-F 9am-6pm  │ │ San Francisco│
 └──────────────┘ └──────────────┘ └──────────────┘

       H3: Tell us about your project

 ┌─────────────────┐ ┌─────────────────┐
 │ Full Name       │ │ Work Email      │
 └─────────────────┘ └─────────────────┘
 ┌─────────────────┐ ┌─────────────────┐
 │ Company         │ │ Role            │
 └─────────────────┘ └─────────────────┘
 ┌─────────────────┐ ┌─────────────────┐
 │ Project Type ▾  │ │ Budget Range ▾  │
 └─────────────────┘ └─────────────────┘
 ┌─────────────────────────────────────┐
 │ Message                             │
 └─────────────────────────────────────┘
       [       Submit Inquiry       ]
       🔒 We respect your privacy
```

---

### 7. Team Showcase With Contact Strip

**Название:** Team Roster Above Social Grid and Compact Inquiry Form
**Источник:** TypeUI #7 (Pro)

**Параметры:**
- **Структура:** фото/карточки команды поддержки, сетка социальных ссылок, компактная форма
- **Когда использовать:** персонализированный подход, human touch, about + contact
- **Тип:** team showcase + contact
- **Ключевые элементы:** Team member cards (photo, name, role), social media grid, compact inquiry form below

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a team showcase contact page:
- Top centered heading: "Meet our team" with supporting text
- A grid of 4-8 team member cards:
  - Each card: circular/rounded portrait photo, name, role, short bio (1 line)
  - Optional: email icon link for each person
  - Cards in a responsive grid: grid-cols-2 md:grid-cols-3 lg:grid-cols-4
- Below team: a social media icon grid row (Twitter, LinkedIn, GitHub, Instagram, etc.)
- Below social: a compact contact form strip:
  - "Want to work with us?" heading
  - Name, Email, Message inline or 2-column
  - Submit button
- Use Tailwind CSS, dark mode, rounded-xl cards, shadow-sm
```

![7-team-showcase-contact.svg](illustrations/contact/7-team-showcase-contact.svg)

**Пример макета:**
```
       H2: Meet our team
       P: Real humans, ready to help

 ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
 │   🧑     │ │   👩     │ │   🧑     │ │   👩     │
 │ Alex Kim │ │ Sarah L. │ │ Mike T.  │ │ Priya S. │
 │ Support  │ │ Sales    │ │ Engineer │ │ Designer │
 │ a@co.com │ │ s@co.com │ │ m@co.com │ │ p@co.com │
 └──────────┘ └──────────┘ └──────────┘ └──────────┘

       🐦     💼     📷     🐙     💬

       Want to work with us?
 ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
 │  Name    │ │  Email   │ │ Message  │ │ [ Send ] │
 └──────────┘ └──────────┘ └──────────┘ └──────────┘
```

---

### 8. Map Contact Form With FAQ and Newsletter

**Название:** Map and Form, Then FAQ, Then Newsletter — Stacked Modules
**Источник:** TypeUI #8 (Pro)

**Параметры:**
- **Структура:** первый ряд: карта + форма (split), затем FAQ, затем CTA-блок с подпиской
- **Когда использовать:** физический бизнес с картой, full-service контактная страница
- **Тип:** stacked modules (map + form + faq + newsletter)
- **Ключевые элементы:** Map + form split row, FAQ accordion/grid, newsletter CTA

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a full-service contact page with stacked modules:
- Module 1 (split): 
  - Left: static map image or placeholder (rounded-xl, border)
  - Right: "Send us a message" form (Name, Email, Subject, Message, Submit)
- Module 2: FAQ section
  - Centered H2: "Frequently asked questions"
  - 4-6 FAQ items in a 2-column grid or accordion
  - Each: bold question + short answer paragraph
- Module 3: Newsletter CTA
  - Centered card: "Stay in the loop"
  - P: "Get product updates and news delivered to your inbox."
  - Email input + Subscribe button (inline flex)
  - Privacy note
- Each module separated by generous vertical padding (py-16 to py-20)
- Use Tailwind CSS, dark mode, max-w-6xl container
```

![8-map-contact-faq-newsletter.svg](illustrations/contact/8-map-contact-faq-newsletter.svg)

**Пример макета:**
```
┌──────────────────────────┬──────────────────────────┐
│                          │ Send us a message        │
│    [ Map / Location ]    │ ┌──────────────────────┐ │
│                          │ │ Name                 │ │
│                          │ │ Email                │ │
│                          │ │ Subject              │ │
│                          │ │ Message              │ │
│                          │ │ [  Send Message  ]   │ │
│                          │ └──────────────────────┘ │
└──────────────────────────┴──────────────────────────┘

     H2: Frequently asked questions

 ┌─────────────────────┐ ┌─────────────────────┐
 │ Q: What are your    │ │ Q: How do I reset   │
 │    business hours?  │ │    my password?     │
 │ A: Mon-Fri 9-6 EST  │ │ A: Go to Settings → │
 └─────────────────────┘ └─────────────────────┘
 ┌─────────────────────┐ ┌─────────────────────┐
 │ Q: Do you offer     │ │ Q: What is your     │
 │    refunds?         │ │    SLA?             │
 │ A: 30-day policy    │ │ A: 99.9% uptime     │
 └─────────────────────┘ └─────────────────────┘

 ┌─────────────────────────────────────────────────┐
 │  ✉  Stay in the loop                            │
 │  Get product updates and news to your inbox.     │
 │  ┌──────────────────────────┐  [ Subscribe ]    │
 │  │ your@email.com           │                   │
 │  └──────────────────────────┘                   │
 └─────────────────────────────────────────────────┘
```

---

### 9. Centered Contact Form With Footer Band

**Название:** Centered Intro Card, Form, and Three-Column Contact Footer
**Источник:** TypeUI #9 (Pro)

**Параметры:**
- **Структура:** карточка-введение (H2 + P), форма под ней, трёхколоночный футер с контактами
- **Когда использовать:** минималистичная контактная страница, стартапы, личные сайты
- **Тип:** centered card + footer band
- **Ключевые элементы:** Intro card, centered form, 3-column footer (Email, Social, Location)

**Промпт (для AI-генерации HTML/Tailwind):**
```
Create a minimalist contact page with an intro card, form, and footer band:
- Top: centered intro card
  - Icon or small illustration at top of card (optional)
  - H2: "Let's talk"
  - P: short description (1-2 sentences)
  - Card: bg-white rounded-2xl shadow-sm border, max-w-lg mx-auto, p-8
- Below the intro: centered contact form in a separate card:
  - Fields: Name, Email, Message
  - Submit button
  - "We'll get back to you within 24 hours" assurance
- Bottom: a three-column contact footer band:
  - Column 1: Email (icon + value)
  - Column 2: Social (icon + list of links)
  - Column 3: Location (icon + city/country)
  - Band has subtle background (bg-zinc-50 dark:bg-zinc-900), full-width
- Use Tailwind CSS, dark mode, centered container
```

![9-centered-contact-footer-band.svg](illustrations/contact/9-centered-contact-footer-band.svg)

**Пример макета:**
```
       ┌─────────────────────────────┐
       │     💬                      │
       │  Let's talk                 │
       │  Have a question, project   │
       │  idea, or just want to      │
       │  say hello?                 │
       └─────────────────────────────┘

       ┌─────────────────────────────┐
       │  Name                       │
       │  ┌───────────────────────┐  │
       │  │                       │  │
       │  └───────────────────────┘  │
       │  Email                      │
       │  ┌───────────────────────┐  │
       │  │                       │  │
       │  └───────────────────────┘  │
       │  Message                    │
       │  ┌───────────────────────┐  │
       │  │                       │  │
       │  └───────────────────────┘  │
       │  [   Send Message    ]      │
       │  ⚡ Reply within 24 hours    │
       └─────────────────────────────┘

┌──────────────────────────────────────────────────────┐
│   ✉                     🐦                       📍  │
│   hello@company.com     @companyname             SF  │
│                         linkedin.com/co          CA  │
└──────────────────────────────────────────────────────┘
```

---

## Быстрый выбор паттерна

| № | Паттерн | Тип | Best for | Лицензия |
|---|---------|-----|----------|----------|
| 1 | Centered Contact Form | centered form | Универсальный, простой сбор | Free |
| 2 | Full-Width Contact Directory | directory | Физический бизнес, карта | Free |
| 3 | Two-Column Split Contact | split form | B2B, форма + контакты | Pro |
| 4 | Centered Help Contact | help center | SaaS, самообслуживание | Pro |
| 5 | Help Hub Contact Page | split help hub | Сложный продукт, база знаний | Pro |
| 6 | Contact Info Band + Form | info band | B2B, квалификация лидов | Pro |
| 7 | Team Showcase + Contact | team | Human touch, персонализация | Pro |
| 8 | Map + Form + FAQ + Newsletter | stacked modules | Full-service, физический бизнес | Pro |
| 9 | Centered Card + Footer Band | centered card | Стартапы, минимализм | Pro |

---

## Принципы контактной секции (чек-лист)

- [x] **Минимум полей** — только необходимое (обычно Name, Email, Message)
- [x] **Чёткие лейблы** — пользователь должен понимать что заполнять
- [x] **Валидация** — понятные сообщения об ошибках на лету
- [x] **Confirmation** — сообщение об успешной отправке + next step
- [x] **Privacy notice** — ссылка на политику конфиденциальности
- [x] **Response time assurance** — «We reply within X hours» повышает доверие
- [x] **Multiple channels** — email, phone, address где уместно
- [x] **Адаптивность** — mobile-first, корректно на всех breakpoints
- [x] **Dark mode** — поддержка светлой и тёмной темы
- [x] **Доступность** — label for inputs, focus rings, aria-атрибуты

## Flowbite-референсы (HTML/CSS примеры)

Для реализации на Tailwind CSS смотреть готовые блоки:
- https://flowbite.com/blocks/marketing/contact/ — все Contact-блоки с кодом
- Каждый блок можно скопировать как HTML и адаптировать под проект

## Структура иллюстраций

Нумерация SVG-файлов соответствует нумерации TypeUI для удобства кросс-референсинга.

| # | Превью | Паттерн |
|---|--------|---------|
| 1 | ![1](illustrations/contact/1-centered-contact-form.svg) | Centered Contact Form |
| 2 | ![2](illustrations/contact/2-full-width-contact-directory.svg) | Full-Width Contact Directory |
| 3 | ![3](illustrations/contact/3-two-column-split-contact.svg) | Two-Column Split Contact |
| 4 | ![4](illustrations/contact/4-centered-help-contact.svg) | Centered Help Contact |
| 5 | ![5](illustrations/contact/5-help-hub-contact.svg) | Help Hub Contact Page |
| 6 | ![6](illustrations/contact/6-contact-info-band-form.svg) | Contact Info Band + Form |
| 7 | ![7](illustrations/contact/7-team-showcase-contact.svg) | Team Showcase + Contact |
| 8 | ![8](illustrations/contact/8-map-contact-faq-newsletter.svg) | Map + Form + FAQ + Newsletter |
| 9 | ![9](illustrations/contact/9-centered-contact-footer-band.svg) | Centered Card + Footer Band |
