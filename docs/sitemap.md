# Карта сайту (sitemap) «СтудТрекер»

Сайт: <https://gidxn.github.io/se-course/>

```mermaid
flowchart TD
    H["Головна (index.html)"]
    F["Можливості (pages/features.html)"]
    W["Як це працює (pages/how-it-works.html)"]
    A["Про команду (pages/about.html)"]
    C["Контакти (pages/contacts.html)"]
    H <--> F
    H <--> W
    H <--> A
    H <--> C
    F <--> W
    F <--> A
    F <--> C
    W <--> A
    W <--> C
    A <--> C
```

Меню в шапці є на кожній сторінці й веде на всі п'ять. У футері є посилання на «Про команду» і «Контакти».

| Сторінка | Файл | Призначення | Вимоги |
|---|---|---|---|
| Головна | `index.html` | Ідея продукту, 5 карток можливостей, кнопка «Дізнатися більше» | SR-1…SR-4, FR-1…FR-5 |
| Можливості | `pages/features.html` | 5 можливостей | FR-1…FR-5 |
| Як це працює | `pages/how-it-works.html` | 3 кроки роботи | FR-1…FR-5 |
| Про команду | `pages/about.html` | Учасники й ролі | SR-5 |
| Контакти | `pages/contacts.html` | Посилання на репозиторій | SR-6 |
