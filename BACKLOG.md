# Backlog

Complexity: S — small, M — medium, L — large.

| ID | Task | Value / output | Priority | Size | Dependencies |
|---|---|---|---|---|---|
| DATA-001 | Протестувати Movie of the Night у UA/CZ на 30 творах | матриця полів і покриття | P0 | M | — |
| DATA-002 | Перевірити MEGOGO/SWEET.TV та локальні каталоги | письмові відповіді/дозволені feeds | P0 | L | DATA-001 |
| DATA-003 | Узгодити умови JustWatch/Watchmode/альтернатив | license, attribution, quota | P0 | M | DATA-001 |
| DATA-004 | Зафіксувати модель provenance/completeness | schema + glossary | P0 | M | DATA-001, DATA-003 |
| DATA-005 | Перевірити джерельні поля типу аудіодоріжки | докази для dubbing/voice-over | P0 | M | DATA-001, DATA-002 |
| UI-001 | Перевірити три сценарії з користувачами | task test report | P1 | M | DATA-004 |
| UI-002 | Побудувати canonical search API/UI | deduplicated list | P1 | L | DATA-004 |
| UI-003 | Реалізувати contextual filters + URL state | filter behavior/deep links | P1 | L | UI-002 |
| UI-004 | Побудувати title page і country switching | availability by country | P1 | M | DATA-004 |
| UI-005 | Empty/error/incomplete/stale states | прозорі повідомлення | P1 | M | DATA-004, UI-004 |
| QA-001 | Responsive browser audit | viewport/zoom results | P1 | M | UI-002–005 |
| QA-002 | WCAG 2.2 AA audit | keyboard/AT/contrast report | P1 | M | UI-002–005 |
| QA-003 | Зіставити дані з офіційними сервісами | false positive/negative report | P1 | L | DATA-001–005 |
| UI-006 | Уточнити season/episode granularity | перевірене відображення | P2 | M | DATA-004 |
| UI-007 | Зберігати основну країну користувача | явна preference та override | P2 | M | UI-004 |
| UI-008 | Pagination/load-more і history state | доступна навігація сторінками | P2 | M | UI-002, UI-003 |
| QA-004 | User testing після beta | findings | P2 | M | UI-001–005 |

## Acceptance criteria
**DATA-001:** перелік провайдерів ua/cz з датою; 30 творів із записаними аудіо-/субтитровими полями; null/missing/empty розрізняються; null не вважається доказом відсутності; умови API перевірені.

**DATA-002:** кожен локальний сервіс має відповідь або позначку «не відповіли»; поля, країни, свіжість і права задокументовані; unauthorized scrape не використовується.

**DATA-004:** модель має work ID, country, provider, offer, audio, subtitles, track type, source, timestamp, completeness; невідоме не перетворюється на false.

**UI-003:** country/provider/language/type filters оновлюють унікальний список; значення й sort persist in URL; reset лише за активного фільтра.

**QA-002:** keyboard-only journey проходить усі контролі; focus visible; screen reader labels зрозумілі; contrast, 200% zoom і 320 CSS px reflow перевірені.