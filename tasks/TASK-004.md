# QA-001 / QA-002 — Перевірити дизайн-систему у браузерах та assistive technology

- **Priority:** P1
- **Complexity:** M
- **Value:** підтвердити доступність і читабельність поза статичним оглядом коду.
- **Dependencies:** prototype HTML/CSS.
- **Output:** test report із браузерами, розмірами, дефектами й повторними тестами.
- **Docs/pages:** ACCESSIBILITY.md, RESPONSIVE.md, TECHNICAL-STANDARDS.md, усі prototype pages.

## Матриця
- Chrome, Firefox, Safari desktop; Safari iOS; Chrome Android.
- Viewport 320, 375, 768, 1024, 1440, 1920 CSS px.
- Zoom 200% та reflow до 320 CSS px.
- Keyboard-only navigation.
- NVDA/VoiceOver smoke test.
- Forced colors/high contrast та reduced motion.

## Acceptance criteria
- Немає горизонтального overflow сторінки.
- Фокус видимий та не перекритий.
- Labels, landmarks і heading order зрозумілі assistive tech.
- Контраст перевірений у світлій/темній темі.
- Мобільне меню працює клавіатурою.
- Довгі назви не обрізаються.
- Кожен дефект має кроки відтворення й disposition.

**Статус:** не виконано. Цей task specification охоплює QA-001 (browser/responsive audit) та QA-002 (WCAG/accessibility audit) із BACKLOG.md. Браузер та assistive technology у цьому завданні не запускалися.