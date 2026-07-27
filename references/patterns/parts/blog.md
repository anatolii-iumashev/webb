# Blog & Articles

**Примеры (первый экран):**
- TypeUI: https://www.typeui.sh/prompts
- Flowbite: https://flowbite.com/blocks/marketing/blog/

**Источник:** TypeUI + Flowbite

Секции для блогов, статей, новостей и контентных страниц.

## Паттерны

### 1. Three-Column Blog Cards
- **Структура:** 3 карточки статей в ряд: изображение + тег + заголовок + дата
- **Когда использовать:** главная блога, секция "Latest articles"
- **Макет:**
  ```
  [H2: From our blog]
  [Card]              [Card]              [Card]
  [Image]             [Image]             [Image]
  [Tag: Design]       [Tag: Engineering]  [Tag: Product]
  [Title]             [Title]             [Title]
  [Date · 5 min read] [Date · 8 min read] [Date · 3 min read]
  ```

### 2. Featured Article + Sidebar
- **Структура:** крупная featured-статья + список меньших статей
- **Когда использовать:** главная блога, хаб контента

### 3. List-Style Blog Section
- **Структура:** статьи в виде списка: дата + заголовок + превью
- **Когда использовать:** минималистичный блог, changelog

### 4. Magazine-Style Grid
- **Структура:** статьи в bento-сетке: featured + grid + sidebar
- **Когда использовать:** медиа-сайты, журналы

### 5. Blog Cards with Author Info
- **Структура:** карточки с автором: фото, имя, дата
- **Когда использовать:** multi-author блоги

### 6. Article Page Layout
- **Структура:** статья: hero image → контент (узкая колонка) → author box → related
- **Когда использовать:** страница отдельной статьи

### 7. Category Filtered Blog Grid
- **Структура:** фильтры по категориям над сеткой статей
- **Когда использовать:** блоги с разными темами

### 8. Newsletter + Blog Combo
- **Структура:** секция блога + встроенная форма подписки
- **Когда использовать:** рост email-базы через контент

## Принципы

- **Обложки** — привлекательные, релевантные изображения
- **Читабельные заголовки** — 5-10 слов, интрига
- **Мета-информация** — дата, время чтения, автор, категория
- **Pagination / Load More** — если статей много
- **Structured data** — Article schema для SEO
