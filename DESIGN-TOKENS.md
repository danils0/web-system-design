# Дизайн-токени

Реалізація: prototype/css/tokens.css. Усі сторінки використовують спільні семантичні властивості.

## Колір

| CSS token | Light | Dark | Призначення |
|---|---|---|---|
| --color-canvas | Canvas | Canvas | тло |
| --color-text-primary | CanvasText | CanvasText | основний текст |
| --color-text-secondary | #555 | #c4c4c4 | другорядний текст |
| --color-border | #8d8d8d | #626262 | межі |
| --color-surface-muted | #f1f3f5 | #24282c | технічна/другорядна поверхня |
| --color-accent | #1d5a91 | #a7cff3 | посилання, активні дії |
| --color-accent-contrast | #fff | #172636 | текст на акценті |
| --color-success | #17633a | #91d6aa | успіх |
| --color-warning | #795000 | #f2ca78 | увага |
| --color-error | #9e2626 | #ff9b94 | помилка |
| --color-info | accent | accent | інформаційний стан |

Системні Canvas/CanvasText/Field/FieldText/Highlight забезпечують нативну тему. Статус не позначається лише кольором.

## Типографіка
- --font-body: system-ui, -apple-system, "Segoe UI", sans-serif.
- --font-mono: ui-monospace, Cascadia Code, Segoe UI Mono, monospace.
- H1: clamp(2rem,4vw,3rem), line-height 1.12.
- H2: clamp(1.5rem,2.4vw,2rem), line-height 1.2.
- H3: 1.2rem / 1.3.
- Body: 1rem / 1.55.
- Small: .9rem / 1.45.
- Label: .95rem, weight 600.

## Відступи
| Token | Значення |
|---|---:|
| --space-0 | 0 |
| --space-1 | .25rem |
| --space-2 | .5rem |
| --space-3 | .75rem |
| --space-4 | 1rem |
| --space-6 | 1.5rem |
| --space-8 | 2rem |
| --space-12 | 3rem |
| --space-16 | 4rem |

## Геометрія та layout
- --container-page: 76rem.
- --container-copy: 68ch.
- --radius-control: .25rem.
- --border-width: 1px.
- --shadow-none: none.
- --focus-width: 3px; --focus-offset: 3px.
- --z-base: 0; --z-header: 10.
- Breakpoints: 48rem, 64rem, 80rem.
- Висота основних контролів: мінімум 2.75rem.
- Декоративні transitions відсутні.

## Використання
- Сторінковий CSS не задає власних довільних кольорів.
- Не створювати палітру для кожного стримінгового сервісу.
- Системні кольори можуть відрізнятися на платформах; контраст контрольних пар не замінює тест кожної системної теми.