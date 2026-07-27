---
name: web-design-patterns
description: Генерирует веб-страницы и секции по современным дизайн-паттернам из TypeUI и Flowbite. Используй при создании лендингов, маркетинговых страниц, SaaS-сайтов.
trigger_phrases:
  - "сгенерируй страницу"
  - "сделай лендинг"
  - "создай секцию"
  - "дизайн-паттерн"
  - "UI паттерн"
  - "flowbite"
  - "typeui"
  - "веб-дизайн"
  - "сгенерируй UI"
  - "hero section"
  - "pricing section"
  - "feature section"
  - "CTA section"
  - "landing page"
  - "marketing page"
---

# Web Design Patterns

Генерация веб-страниц и UI-секций по проверенным дизайн-паттернам из источников:

- **TypeUI** — AI-generatable UI patterns (https://www.typeui.sh/prompts)
- **Flowbite Blocks** — Tailwind CSS block library (https://flowbite.com/blocks/)

## Принцип работы

1. **Понять задачу:** какую страницу/секцию нужно создать, для какого продукта, аудитории и цели
2. **Выбрать паттерны:** определить подходящие категории и паттерны из `references/`
3. **Скомпоновать:** следуя принципам композиции, собрать секции в единую страницу
4. **Сгенерировать код:** HTML + Tailwind CSS (или другой фреймворк если указан)
5. **Адаптировать:** под бренд, контент и специфику продукта

## Категории паттернов

Все категории описаны в `references/` с конкретными названиями паттернов и примерами:

| Категория | Файл | Источник | Кол-во паттернов |
|-----------|------|----------|-----------------|
| Hero Sections | `references/hero.md` | TypeUI | 17 |
| Pricing Sections | `references/pricing.md` | TypeUI | 20 |
| Feature Sections | `references/feature.md` | TypeUI | 16 |
| CTA Sections | `references/cta.md` | TypeUI | 11 |
| Content Sections | `references/content.md` | TypeUI | 12 |
| Contact Sections | `references/contact.md` | TypeUI | 9 |
| Customer Logo | `references/customer-logo.md` | TypeUI | 10 |
| Team Sections | `references/team.md` | TypeUI | 8 |
| Social Proof | `references/social-proof.md` | TypeUI | 11 |
| FAQ Sections | `references/faq.md` | TypeUI | 8 |
| Testimonials | `references/testimonials.md` | TypeUI | 8 |
| Navigation | `references/navigation.md` | Flowbite | — |
| Footer | `references/footer.md` | Flowbite | — |
| Stats & Metrics | `references/stats.md` | TypeUI + Flowbite | — |
| Bento Grids | `references/bento-grids.md` | TypeUI + Flowbite | — |
| Blog & Articles | `references/blog.md` | Flowbite | — |
| Forms | `references/forms.md` | Flowbite | — |
| Newsletter | `references/newsletter.md` | Flowbite | — |

## Принципы композиции страницы

При сборке страницы из секций соблюдать порядок:

```
1. Navigation (navbar)
2. Hero Section
3. Social Proof / Customer Logos (доверие)
4. Feature Sections (что делает продукт)
5. Stats & Metrics (цифры)
6. Content / How It Works (как работает)
7. Testimonials / Case Studies (отзывы)
8. Pricing (если есть тарифы)
9. FAQ (ответы на вопросы)
10. CTA (финальный призыв)
11. Footer
```

Не обязательно использовать все секции — выбирать релевантные под задачу.





## Workflow генерации

### Подготовка
- Получить запрос от пользователя (например, "сгенерируй лендинг для AI-стартапа")
- Определить ТЗ (RFC) - где вводные и контекст по дизайну
- Важно чтобы в RFC или DESIGN.md были детали про визуальный стиль, цветовую палитру, типографику и т д. Если нет - то запросить.

### Собираем прототип
- Далее определить какими паттернами из `references/` можно решить задачу
- Протоип собираем на базе AstroJS & DaisyUI (Tailwind CSS). На базе этого стека можно собрать почти любые паттерны.
- Обычно в проекте есть указания на то где лежит AstroJS. Если нет - запросить путь или предложить собрать.
- При первых версиях стараемся использовать иллюстрации на базе emoji там где это применимо

### Визуализация и иллюстрации
- По умолчанию это не делаем. Но после первых версий прототипа - предложить проработать промпты для иллюстраций и визуальных эффектов.
- Промпты - расставить по прототипу - в виде плейсхолдеров с текстом промпта.
- Далее предложить генерацию иллюстраций и эффектов по этим промптам. И вставить их в прототип.



## Сценарии и типы кейсов/задач

### 1. Одна секция
```
Пользователь: "сделай hero section для SaaS продукта"
→ Смотрю references/hero.md
→ Выбираю подходящий паттерн
→ Генерирую HTML + Tailwind
```

### 2. Полная страница
```
Пользователь: "сгенерируй лендинг для AI-стартапа"
→ Определяю нужные секции (hero, features, stats, pricing, faq, cta, footer)
→ Для каждой секции выбираю паттерн из references/
→ Собираю единый HTML-файл
→ Адаптирую цвета/контент под бренд
```

### 3. По паттернам из URL
```
Пользователь: "сделай pricing как на typeui.sh/prompts/pricing"
→ Открываю references/pricing.md
→ Выбираю указанный или подходящий паттерн
→ Генерирую
```


## Правила генерации

### daisyui + Tailwind CSS (по умолчанию)
- Использовать компоненты daisyui https://daisyui.com/components/
- Использовать Tailwind CSS utility classes
- Генерация классов автоматом на основе AstroJS + daisyui компонентов
- Цвета адаптировать под бренд через CSS-переменные

### Структура HTML
- Каждая секция — `<section>` с семантическим id
- Использовать семантические теги: `<header>`, `<nav>`, `<main>`, `<footer>`
- Иконки — через SVG inline или Heroicons (https://heroicons.com/)
- Изображения — placeholder через unsplash или `placehold.co`

### Адаптивность
- Mobile-first подход
- Все секции должны корректно выглядеть на mobile, tablet, desktop
- Использовать Tailwind breakpoints: `sm:`, `md:`, `lg:`, `xl:`

### Доступность
- Правильная контрастность текста
- `alt` для изображений
- `aria-label` для интерактивных элементов
- Семантическая структура заголовков (h1 → h2 → h3)

## Примеры реальных сайтов

В папке `references/examples/` хранятся разборы реальных лендингов и продуктовых страниц. Каждый файл содержит:

- **Ссылка на источник**
- **Полный путь страницы** (hero → features → pricing → FAQ → CTA)
- **Оригинальный текст** каждой секции
- **MECE-декомпозиция** смысла и роли секции
- **UI-паттерн** (например, "Four-Block Feature Grid")
- **Meta-анализ:** архитектура, тактика, копирайтинг, отсутствующие элементы

Примеры используются как:
- Референс для композиции своих страниц
- Источник проверенных копирайтинг-подходов и sequencing'а
- База паттернов, привязанных к реальным задачам

Текущие примеры:
- `learndash.md` — LMS платформа (курсы, членства, reporting, pricing)
- `kadence.md` — WordPress site builder (ecosystem, trust, pricing, agency-focus)

Новые примеры добавляются следуя структуре: один сайт = один файл, каждая секция = текст + MECE + паттерн.

## Источники
- daisyui https://daisyui.com/components/
- **TypeUI Prompts:** https://www.typeui.sh/prompts — AI-промпты для генерации UI-паттернов
- **Flowbite Blocks:** https://flowbite.com/blocks/ — Tailwind CSS блоки и секции
- **Tailwind CSS:** https://tailwindcss.com/ — Utility-first CSS фреймворк
- **Heroicons:** https://heroicons.com/ — SVG иконки от создателей Tailwind

## Ограничения

- **Только генерация кода.** Скилл создаёт HTML/CSS код, не деплоит.
- **Tailwind по умолчанию.** Если нужен другой фреймворк (Bootstrap, чистый CSS) — пользователь должен указать это явно.
- **Не добавлять JS без необходимости.** Интерактивность — только если явно запрошена.
- **Placeholder-контент.** Если контент не предоставлен — использовать реалистичные placeholder'ы.
