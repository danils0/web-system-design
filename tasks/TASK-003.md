# DATA-004 — Затвердити модель походження та повноти даних

- **Priority:** P0
- **Complexity:** M
- **Value:** не показувати відсутні або застарілі відомості як підтверджений факт.
- **Dependencies:** DATA-001, DATA-003.
- **Output:** схема пропозиції/локалізації та словник станів.
- **Docs/components:** PRODUCT-AND-PAGE-INVENTORY.md, COMPONENTS.md, ACCESSIBILITY.md, availability record.

## Мінімальна модель
- Canonical title ID, тип, назва, рік.
- Country code і provider/service ID.
- Offer type, link, price, currency, dates — лише за наявності у джерелі.
- Audio language list та subtitle language list.
- Track type/label лише за явним полем.
- Source ID, timestamp, completeness.
- Series granularity: title/season/episode.

## Acceptance criteria
- Availability окремо від аудіо/субтитрів.
- Null/missing/empty розрізняються.
- Невідоме не перетворюється на false.
- Track type не виводиться з мови.
- Кожний запис має країну й сервіс.
- Є UX-правило для incomplete/stale data.