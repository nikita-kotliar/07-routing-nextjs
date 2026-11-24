# 07-routing-nextjs

NoteHub на Next.js (App Router) з поглибленою маршрутизацією:

- сторінка 404 для неіснуючих маршрутів;
- фільтрація нотаток за тегом через паралельні маршрути (`@sidebar`) і catch-all маршрут `/notes/filter/[...slug]` (`/notes/filter/all`, `/notes/filter/Work`, …);
- перегляд нотатки в модальному вікні через перехоплення маршрутів (`@modal/(.)notes/[id]`), закриття повертає на попередній маршрут.

Стек: Next.js, TypeScript, TanStack Query, axios, Formik + Yup, React Paginate, use-debounce, CSS Modules.

## Запуск

1. `npm install`
2. Створіть файл `.env` з рядком `NEXT_PUBLIC_NOTEHUB_TOKEN=ваш_токен`
3. `npm run dev`
