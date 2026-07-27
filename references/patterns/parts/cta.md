# CTA Sections

**Примеры (первый экран):**
- TypeUI: https://www.typeui.sh/prompts/cta
- Flowbite: https://flowbite.com/blocks/marketing/cta/

**Источник:** TypeUI + Flowbite
**Кол-во паттернов:** 11

Call-to-Action секции — финальный призыв к действию. Задача: создать чёткую визуальную иерархию, донести желаемое действие и поддержать принятие решения.

---

## Паттерны

### 1. Centered CTA with Heading and Button

**Название:** Centered CTA with Heading and Button
**Источник:** TypeUI #1 (Free)
**Параметры:**
- layout: centered
- elements: heading + subheading + primary_button [+ secondary_link]
- spacing: generous vertical padding (py-16–py-24)
- max-width: 2xl (672px) centered

**AI-промпт (English, Tailwind HTML):**
> Generate a centered CTA section using Tailwind CSS. Place a bold heading "Ready to get started?" followed by a muted subheading "Join 10,000+ teams already using Product". Below, add a primary blue rounded button "Get Started Free" and a secondary gray text link "Talk to sales". Center everything with `text-center`, wrap content in `max-w-2xl mx-auto`, use `py-24` vertical padding. The section should have a light gray background `bg-gray-50`. Add subtle `animate-fade-in` on the heading.

![](illustrations/cta/1-centered-heading-button.svg)

**ASCII макет:**
```
┌──────────────────────────────────────────┐
│                                          │
│       [H2: Ready to get started?]        │
│    [P: Join 10,000+ teams using...]      │
│                                          │
│         [CTA Button]  [Secondary]        │
│                                          │
└──────────────────────────────────────────┘
```

- **Когда использовать:** универсальный финальный CTA

---

### 2. Split CTA with Image

**Название:** Split CTA with Image
**Источник:** TypeUI #2 (Free)
**Параметры:**
- layout: two-column (text left, image right)
- ratio: 1:1 or 5:7 on desktop, stacked on mobile
- elements: heading + subheading + button(s) + illustration/screenshot
- gap: gap-12 or gap-16

**AI-промпт (English, Tailwind HTML):**
> Generate a split CTA section with Tailwind CSS. Use a two-column grid `grid grid-cols-1 lg:grid-cols-2 gap-12 items-center`. Left column: heading "Start building today", subheading "Get access to all features with our free plan", a blue "Get Started" button and a "Learn more" link. Right column: a placeholder illustration area with `bg-gray-100 rounded-xl` containing a simple SVG or screenshot placeholder. Use `py-20` padding. On mobile, stack columns with image on top.

![](illustrations/cta/2-split-with-image.svg)

**ASCII макет:**
```
┌──────────────────────┬──────────────────┐
│ [H2: Start...]       │                  │
│ [P: Get access...]   │  [Illustration]  │
│ [CTA Button] [Link]  │                  │
└──────────────────────┴──────────────────┘
```

- **Когда использовать:** CTA с визуальной поддержкой

---

### 3. Full-Width Banner CTA

**Название:** Full-Width Banner CTA
**Источник:** TypeUI #3 (Free)
**Параметры:**
- layout: flex row (text left, button right), full-width
- background: brand color or dark (`bg-indigo-600`, `bg-gray-900`)
- border-radius: rounded-xl or rounded-2xl (or none for edge-to-edge)
- elements: short heading + CTA button
- padding: px-8 py-6 or px-12 py-8

**AI-промпт (English, Tailwind HTML):**
> Generate a full-width banner CTA using Tailwind CSS. Create a `rounded-2xl bg-indigo-600` container with `px-12 py-8`. Inside, use `flex flex-col sm:flex-row items-center justify-between`. Left side: white heading "Ready to scale your workflow?" with a lighter subtext in `text-indigo-200`. Right side: a white `bg-white text-indigo-600` rounded button "Start Free Trial". Ensure full responsiveness — stack vertically on mobile. Use `shadow-xl` for depth.

![](illustrations/cta/3-full-width-banner.svg)

**ASCII макет:**
```
┌──────────────────────────────────────────┐
│ [H3: Ready to scale...?]    [CTA Button] │
└──────────────────────────────────────────┘
```

- **Когда использовать:** CTA между секциями, не финальный

---

### 4. CTA with Social Proof

**Название:** CTA with Social Proof
**Источник:** TypeUI #4 (Free)
**Параметры:**
- layout: centered
- elements: heading + subheading + primary_button + avatar_row + rating_stars + testimonial_text
- spacing: avatars overlap with -space-x-3
- optional: company logos row, star rating, "N+ users" text

**AI-промпт (English, Tailwind HTML):**
> Generate a CTA section with social proof using Tailwind CSS. Center a heading "Join 10,000+ happy teams", a short subheading, and a primary "Start Free Trial" button. Below the button, add a row of 4 overlapping circular avatar placeholders using `-space-x-3` and `ring-2 ring-white`. Add a 5-star rating using gold/yellow SVG stars. Below, add text "Rated 4.8/5 from 200+ reviews". Use `py-20`, `text-center`, light background. Avatars should be `w-10 h-10 rounded-full bg-gray-300`.

![](illustrations/cta/4-social-proof.svg)

**ASCII макет:**
```
┌──────────────────────────────────────────┐
│       [H2: Join 10,000+ teams]           │
│       [P: Start building today]          │
│       [CTA Button: Start Free]           │
│       (•)(•)(•)(•)  ★★★★★ 4.8/5         │
│       "Loved by 200+ companies"          │
└──────────────────────────────────────────┘
```

- **Когда использовать:** снять последние сомнения соцдоказательством

---

### 5. CTA with Input Field

**Название:** CTA with Input Field
**Источник:** TypeUI #5 (Free)
**Параметры:**
- layout: centered
- elements: heading + subheading + inline_form (email_input + submit_button)
- form: flex-row on desktop, flex-col on mobile
- input: rounded-l-lg + border, button: rounded-r-lg (or merged pill)
- optional: privacy note below ("No spam. Unsubscribe anytime.")

**AI-промпт (English, Tailwind HTML):**
> Generate a CTA section with an email input field using Tailwind CSS. Center a heading "Get notified when we launch", subheading "Join the waitlist and get early access". Create an inline form: a rounded email input `type="email" placeholder="you@example.com"` merged with a submit button "Notify Me" using `rounded-r-lg`. Use `flex flex-col sm:flex-row justify-center gap-0` — input takes `sm:w-80`, button is `bg-indigo-600 text-white px-6 py-3`. Below the form add small gray text "No spam, unsubscribe anytime." Wrap in `py-20 max-w-xl mx-auto text-center`.

![](illustrations/cta/5-input-field.svg)

**ASCII макет:**
```
┌──────────────────────────────────────────┐
│       [H2: Get notified when...]         │
│       [P: Join the waitlist]             │
│       [________you@email.com__] [Notify] │
│       (privacy note)                     │
└──────────────────────────────────────────┘
```

- **Когда использовать:** сбор Email, waitlist, newsletter

---

### 6. Gradient/Dark Background CTA

**Название:** Gradient/Dark Background CTA
**Источник:** TypeUI #6 (Free)
**Параметры:**
- layout: centered
- background: dark or gradient (`bg-gray-900`, `bg-gradient-to-br from-indigo-600 to-purple-700`)
- text: all light/white (`text-white`, `text-indigo-100`)
- button style: white button on dark (`bg-white text-indigo-600`) for max contrast
- elements: heading + subheading + button [+ secondary link in light color]

**AI-промпт (English, Tailwind HTML):**
> Generate a dark gradient CTA section using Tailwind CSS. Background: `bg-gradient-to-br from-gray-900 to-indigo-950`. Center a white heading "Ready to transform your workflow?", a lighter subheading in `text-gray-300`, and a white button `bg-white text-indigo-700 hover:bg-gray-100` "Get Started Free". Add a secondary transparent link "Talk to sales →" in `text-indigo-300`. Use `py-24`, `text-center`, `rounded-3xl` or full-width. Add subtle `shadow-2xl`.

![](illustrations/cta/6-gradient-dark-background.svg)

**ASCII макет:**
```
┌──────────────────────────────────────────┐
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
│       [H2 white: Ready to...]            │
│       [P light: Join teams...]           │
│       [══ White Button ══]  [Link]       │
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
└──────────────────────────────────────────┘
```

- **Когда использовать:** выделить CTA из остальной страницы

---

### 7. CTA with Checklist

**Название:** CTA with Checklist
**Источник:** TypeUI #7 (Free)
**Параметры:**
- layout: two-column (text+checklist left, image/illustration right)
- elements: heading + checklist (3–5 items with check icons) + primary_button
- checklist icons: green circles with checkmarks (`text-green-500`)
- spacing: checklist items with gap-3, each item flex with icon+text

**AI-промпт (English, Tailwind HTML):**
> Generate a CTA section with a checklist using Tailwind CSS. Two columns: left — heading "Everything you need to scale", a checklist of 4 items each with a green checkmark circle icon and a benefit text ("Unlimited projects", "Priority support", "Advanced analytics", "Team collaboration"), and a "Start Free Trial" button. Right — a placeholder illustration area `bg-gray-100 rounded-2xl`. Checklist items use `flex items-center gap-3`. Use `py-20`, `grid grid-cols-1 lg:grid-cols-2 gap-12 items-center`. Green checkmarks: `w-6 h-6 rounded-full bg-green-100 text-green-600 flex items-center justify-center`.

![](illustrations/cta/7-checklist.svg)

**ASCII макет:**
```
┌──────────────────────┬──────────────────┐
│ [H2: Everything...]  │                  │
│ ✓ Unlimited projects │  [Illustration]  │
│ ✓ Priority support   │                  │
│ ✓ Advanced analytics │                  │
│ ✓ Team collaboration │                  │
│ [CTA Button]         │                  │
└──────────────────────┴──────────────────┘
```

- **Когда использовать:** подкрепить CTA конкретными выгодами

---

### 8. Two-Button CTA (Primary + Secondary)

**Название:** Two-Button CTA (Primary + Secondary)
**Источник:** TypeUI #8 (Free)
**Параметры:**
- layout: centered
- elements: heading + subheading + primary_button (filled) + secondary_button/link (outline or ghost)
- spacing: buttons side-by-side with gap-4
- button contrast: primary filled (bg-brand), secondary outlined (border-brand) or ghost
- hierarchy: primary action first, secondary second

**AI-промпт (English, Tailwind HTML):**
> Generate a two-button CTA section using Tailwind CSS. Center a heading "Start your free trial today", subheading "No credit card required. Cancel anytime." Below, two buttons side by side: primary "Get Started" — `bg-indigo-600 text-white px-8 py-3 rounded-lg hover:bg-indigo-700`, secondary "Talk to Sales" — `border border-gray-300 text-gray-700 px-8 py-3 rounded-lg hover:bg-gray-50`. Buttons wrapped in `flex flex-col sm:flex-row justify-center gap-4`. Use `py-24 text-center`, light background `bg-gray-50`.

![](illustrations/cta/8-two-button.svg)

**ASCII макет:**
```
┌──────────────────────────────────────────┐
│       [H2: Start your free trial]        │
│       [P: No credit card required]       │
│       [══ Primary ══]  [Outline Btn]     │
└──────────────────────────────────────────┘
```

- **Когда использовать:** дать выбор между self-serve и sales

---

### 9. CTA Card in Content

**Название:** CTA Card in Content
**Источник:** TypeUI #9 (Free)
**Параметры:**
- layout: card nested inside content area, centered
- container: `max-w-3xl mx-auto`, card with `rounded-2xl`, border or shadow
- card background: light brand tint (`bg-indigo-50`, `bg-blue-50`) with brand border
- elements: heading + subheading + button inside card
- padding: p-8 or p-10 inside card

**AI-промпт (English, Tailwind HTML):**
> Generate an inline CTA card using Tailwind CSS. Wrap it in a content section with `max-w-3xl mx-auto px-6 py-16`. Inside, create a card: `bg-indigo-50 border border-indigo-100 rounded-2xl p-10 text-center`. Content: heading "Want to learn more?", subtext "Check our documentation or talk to our team", and a blue button "Read the Docs →". Add a subtle decorative element — a small dot pattern or gradient accent at the top. Card should have `shadow-sm hover:shadow-md transition-shadow`.

![](illustrations/cta/9-card-in-content.svg)

**ASCII макет:**
```
┌──────────────────────────────────────────┐
│  [Content above...]                      │
│  ┌──────────────────────────────────┐    │
│  │ ╔══════════════════════════════╗ │    │
│  │ ║  [H3: Want to learn more?]  ║ │    │
│  │ ║  [P: Check docs...]          ║ │    │
│  │ ║  [══ Read the Docs ══]       ║ │    │
│  │ ╚══════════════════════════════╝ │    │
│  └──────────────────────────────────┘    │
│  [Content below...]                      │
└──────────────────────────────────────────┘
```

- **Когда использовать:** контекстный CTA в середине страницы

---

### 10. Minimal CTA Strip

**Название:** Minimal CTA Strip
**Источник:** TypeUI #10 (Free)
**Параметры:**
- layout: flex row, minimal height (py-6–py-8)
- elements: short text phrase + small button (sm/md size)
- border: subtle top border (`border-t border-gray-200`)
- background: white or very light gray
- button size: compact (`px-4 py-2 text-sm`)

**AI-промпт (English, Tailwind HTML):**
> Generate a minimal CTA strip using Tailwind CSS. A thin horizontal bar with `border-t border-gray-200 bg-white py-6`. Inside, `flex flex-col sm:flex-row items-center justify-between max-w-4xl mx-auto px-6`. Left: text "Like what you see? Start building today." in `text-gray-600 text-sm`. Right: a compact button "Get Started →" `bg-gray-900 text-white px-5 py-2 rounded-lg text-sm hover:bg-gray-800`. Keep it understated — no large heading, no extra padding. This is a non-intrusive CTA.

![](illustrations/cta/10-minimal-strip.svg)

**ASCII макет:**
```
──────────────────────────────────────────── (border)
│ Like what you see?          [Get Started] │
────────────────────────────────────────────
```

- **Когда использовать:** ненавязчивый призыв, не "кричащий"

---

### 11. CTA with Countdown/Urgency

**Название:** CTA with Countdown/Urgency
**Источник:** TypeUI #11 (Free)
**Параметры:**
- layout: centered
- elements: urgency_badge + heading + subheading + countdown_timer + button
- badge: pill-shaped (`rounded-full`), red/orange background (`bg-red-50 text-red-600`)
- countdown: 4 boxes (days, hours, minutes, seconds) with dark background
- offer text: e.g. "50% off — Offer ends in:"
- timer boxes: `bg-gray-900 text-white rounded-lg px-4 py-3`

**AI-промпт (English, Tailwind HTML):**
> Generate a CTA section with a countdown timer using Tailwind CSS. Start with a red pill badge "⚡ Limited Time Offer" — `bg-red-50 text-red-600 rounded-full px-4 py-1 text-sm font-medium`. Heading: "Get 50% off — Offer ends soon". Below, a countdown timer with 4 dark boxes for Days, Hours, Minutes, Seconds — each box `bg-gray-900 text-white rounded-lg w-16 h-16 flex flex-col items-center justify-center text-xl font-bold`. Separate boxes with colons. Below the timer, a large "Claim Your Discount" button `bg-red-500 hover:bg-red-600 text-white px-10 py-4 rounded-xl text-lg`. Use `py-24 text-center`, light background. Add subtle `animate-pulse` on the badge.

![](illustrations/cta/11-countdown-urgency.svg)

**ASCII макет:**
```
┌──────────────────────────────────────────┐
│          [⚡ Limited Time Offer]          │
│       [H2: Get 50% off — Offer...]       │
│       [P: Don't miss out...]             │
│    ┌────┐ ┌────┐ ┌────┐ ┌────┐           │
│    │ 02 │:│ 14 │:│ 35 │:│ 48 │           │
│    │Days│ │Hrs │ │Min │ │Sec │           │
│    └────┘ └────┘ └────┘ └────┘           │
│       [══ Claim Your Discount ══]        │
└──────────────────────────────────────────┘
```

- **Когда использовать:** акции, ограниченные по времени предложения

---

## Принципы

- **Одно действие** — одна главная кнопка (максимум две)
- **Action-oriented копирайтинг** — глаголы: Start, Get, Try, Join
- **Визуальный контраст** — кнопка должна выделяться на фоне
- **Снять риски** — "No credit card required", "Free forever", "Cancel anytime"
- **Расположение** — обычно в конце страницы, но может быть и в середине

---

## Сводная таблица

| # | Название | Источник | SVG Preview |
|---|----------|----------|-------------|
| 1 | Centered CTA with Heading and Button | TypeUI #1 (Free) | ![](illustrations/cta/1-centered-heading-button.svg) |
| 2 | Split CTA with Image | TypeUI #2 (Free) | ![](illustrations/cta/2-split-with-image.svg) |
| 3 | Full-Width Banner CTA | TypeUI #3 (Free) | ![](illustrations/cta/3-full-width-banner.svg) |
| 4 | CTA with Social Proof | TypeUI #4 (Free) | ![](illustrations/cta/4-social-proof.svg) |
| 5 | CTA with Input Field | TypeUI #5 (Free) | ![](illustrations/cta/5-input-field.svg) |
| 6 | Gradient/Dark Background CTA | TypeUI #6 (Free) | ![](illustrations/cta/6-gradient-dark-background.svg) |
| 7 | CTA with Checklist | TypeUI #7 (Free) | ![](illustrations/cta/7-checklist.svg) |
| 8 | Two-Button CTA (Primary + Secondary) | TypeUI #8 (Free) | ![](illustrations/cta/8-two-button.svg) |
| 9 | CTA Card in Content | TypeUI #9 (Free) | ![](illustrations/cta/9-card-in-content.svg) |
| 10 | Minimal CTA Strip | TypeUI #10 (Free) | ![](illustrations/cta/10-minimal-strip.svg) |
| 11 | CTA with Countdown/Urgency | TypeUI #11 (Free) | ![](illustrations/cta/11-countdown-urgency.svg) |
