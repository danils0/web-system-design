# Технічні стандарти

Дата перевірки: 09.12.2026.

## Стек
HTML5, CSS Custom Properties, Grid, Flexbox, Media Queries, logical properties, @layer, container queries, native input/select/details, prefers-color-scheme, prefers-reduced-motion, forced-colors. Немає JavaScript, framework, CSS framework, Sass, bundler, npm або runtime dependency.

## Оцінка сучасного CSS
| Feature | Статус/користь | Рішення |
|---|---|---|
| Custom Properties | широко підтримуються | токени |
| @layer | Baseline Widely available з березня 2022 | використовується |
| Container Queries | Baseline Widely available з лютого 2023 | progressive enhancement |
| CSS Nesting | не додає потрібної користі | не використовувати |
| @scope / :has() | не потрібні компонентам | не використовувати |
| color-mix()/contrast-color() | не потрібні для токенів | не використовувати |
| clamp/minmax | fluid type/grid | використовуються |
| Anchor Positioning | немає popover сценарію | не використовувати |
| scroll-driven animations | немає задачі | не використовувати |
| View Transitions | багатосторінкова демо не потребує | не використовувати |
| field-sizing | нативних розмірів досить | не використовувати |
| prefers-reduced-motion | адаптація користувача | враховано |
| logical properties | адаптивність/мови | застосовуються |

Baseline — орієнтир сумісності, не заміна тестування браузерів. Container query має вертикальний fallback.

## HTML
Семантичні landmarks, labels, anchor для навігації, button для дії, details/summary для disclosure. Не застосовувати appearance:none. Disabled controls у prototype чесно позначені.

## API/security (майбутнє)
Не класти API key у browser-delivered code. Перевірити умови, attribution, квоти, комерційні права й caching. Зберігати source, timestamp, completeness та країну кожного запису. Не скрейпити й не класифікувати вручну, якщо це заборонено вимогами/умовами.

## Сумісність
Планована матриця: поточні Chrome, Firefox, Safari, iOS Safari, Chrome Android. Фактично жоден тут не запускався: Not tested. @layer і container queries перевірені за MDN як Baseline Widely available; див. RESEARCH.md.

## Межі прототипу
Не реалізовані API-запити, пошук, фільтрація, URL state, browser history, scroll restoration, збереження країни, pagination і error handling. Це обмеження pure HTML/CSS.