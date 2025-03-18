<!-- senior-loop -->
# VibePerfume
Vibe Perfume is a full-stack fragrance storefront with catalog discovery, scent-finder and sommelier flows, product comparison, cart validation, checkout simulation, order tracking, reviews, and an admin workspace for catalog, inventory, orders, and moderation.

## Stack
React, Vite, Express, MongoDB (Mongoose), TypeScript, Vitest

## Run locally
```bash
npm install && npm install --prefix frontend && npm install --prefix backend
cp -n backend/.env.example backend/.env && cp -n frontend/.env.example frontend/.env
npm run dev
```

## Check your work
```bash
npm test
npm run build
```
Check which database the tests use before running them, and never point them at data you want to keep.

## Layout
- `backend/`: controllers, middleware, models, routes, scripts, tests, utils
- `frontend/src/`: api, components, context, pages, tests, types, utils

## Rules
- Before writing code, explain your plan in plain English and wait for my OK.
- Make small changes: one slice a user can do end to end, readable in about two minutes.
- Never delete or rewrite files I did not mention.
- No new libraries, and no changes to stored data shapes, without asking.
- If the same bug survives two fixes, stop and tell me what you learned so I can restart clean.
- In your summary, point me to every changed line that touches money, deletes or reshapes data, controls access, or sends data outside the app.

## Done means
Tests and typecheck pass where the project has them, and I have opened the page and seen it work.
