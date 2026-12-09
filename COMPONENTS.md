# Інвентар компонентів

Фактична реалізація: prototype/css/components.css, layout.css, pages.css. У прототипі наведені репрезентативні стани; де бізнес-логіка відсутня, контроли disabled.

## Site header і navigation
Структура: header, контейнер, ряд із wordmark, global search та mobile menu, окремо desktop nav. Призначення — місце й перехід між сценаріями. Стани: default, hover, focus-visible, aria-current, mobile disclosure open. Responsive: desktop nav від 64rem; mobile details/summary під шапкою. Accessibility: назви nav landmarks, label пошуку, видимий фокус, нативний summary. Не робити пошук за іконкою, fullscreen overlay або sidebar.

## Global search
Form role=search, label та input[type=search]. Production states: idle, typing, suggestions, no results, loading, error. Prototype: disabled; логіки каталогу немає. Responsive: займає наявний простір у шапці. Accessibility: явний label; placeholder не є назвою поля. Не імітувати autocomplete.

## Context filters
Native label + select/input. Поля залежно від сценарію: country, provider, work type, language, localization type, offer type. Production: результати оновлюються одразу; reset link тільки за активного фільтра. Prototype: disabled. Responsive: 4→2→1 columns. Не створювати чипи активних значень.

## Scenario route
Section/article з h3, paragraph, anchor. Рівноправний вхід на головній. Три колонки → дві → одна. Не стилізувати як картки лише через кількість маршрутів.

## Search result row
Article з одним anchor: назва, metadata, summary. Один унікальний твір у видачі. Варіанти movie/series; стани default/hover/focus. Responsive: текст переноситься. Назва постійно підкреслена; один семантичний link. Без постера, рейтингу, badge чи другої посилальної області.

## Availability record
Article, заголовок сервісу, dl/dt/dd. Поля: country, offer, audio, subtitles, track type, data source, update date. Стани confirmed/unknown/incomplete/stale — лише за достовірними метаданими. Responsive: вертикальний fallback, container query для ширших контекстів. Не переносити поля з іншої країни.

## Definition list
Для фактів твору й доступності. DL з групами div > dt/dd; desktop може бути двоколонковим, mobile вертикальний. Довгі рядки мають overflow-wrap:anywhere.

## Inline notice / empty state
Варіанти info, warning, error, success, empty. Короткий словесний префікс + пояснення. Показувати поруч із проблемним контентом. Не повідомляти «української немає», коли джерело просто не повернуло поле.

## Buttons / action links
Anchor — навігація; button — дія. Кнопка без бізнес-функції у статичному prototype disabled. Основні контроли мають висоту від 44px. Не використовувати іконку без текстової назви.

## Form controls / native disclosure
Нативні search/input/select/textarea; labels явні; помилка поруч. Не використовувати appearance:none. Details/summary для мобільного меню й коротких пояснень; рідна клавіатурна поведінка.