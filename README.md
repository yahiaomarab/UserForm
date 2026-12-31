# User Form — Angular + Ionic

![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

A login/user-form app built with Angular, Ionic, PrimeNG and a local JSON-server backend.

## Features

- Login form with validation and toast notifications (ngx-toastr)
- PrimeNG + PrimeFlex + Bootstrap UI components
- Mock REST backend with json-server (`db.json`)
- Ionic build/serve scripts included

## Tech Stack

- Angular 16 · TypeScript · Ionic
- PrimeNG · Bootstrap · json-server

## Getting Started

```bash
npm install
npm start        # ng serve → http://localhost:4200
npm run build
```

## Status

Learning project (2024).

> **Verification note (2026-12-31):** Verified with a development build and headless-Chrome screenshot of the login page. Caveats: `npm install` needs `--legacy-peer-deps` (PrimeNG 17 expects Angular 17, this app is Angular 16), and the production build fails the 1 MB initial-bundle budget (1.24 MB) while `--configuration development` succeeds. Login polish in this pass: replaced the broken hot-linked side image with a CSS brand panel, fixed label/input associations, added `autocomplete` attributes. Note: `json-server` is a dependency but there is no npm script for it; run `npx json-server db.json` separately if the mock API is needed.

---

**Author:** [Yahia Omar](https://github.com/yahiaomarab) — Flutter & Applied AI Engineer · [LinkedIn](https://www.linkedin.com/in/yahia-omar-019b70238/)
