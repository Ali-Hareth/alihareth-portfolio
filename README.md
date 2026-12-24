# alihareth.se

My portfolio site, in progress. It will show my projects as short case studies, with an admin panel where I can add new ones without touching the code.

I'm writing the code by hand to learn TypeScript and SQL properly, which is why the site uses plain SQL instead of an ORM.

## Status

The project is set up and the data model for projects is typed. Next up is the static start page. The database, admin panel and tests are designed but not built yet.

## Stack

| Part | Choice | State |
|---|---|---|
| Framework | Next.js 16 (App Router), React 19, strict TypeScript | In place |
| Styling | Tailwind CSS 4 | In place |
| Database | Neon Postgres with hand-written SQL | Planned |
| Validation | Zod | Planned |
| Login | Clerk | Planned |
| Tests | Vitest and Playwright | Planned |
| Hosting | Vercel | Planned |

The full design, with data model, data flows and security, is in the [design document](docs/superpowers/specs/2026-11-24-portfolio-design.md) (in Swedish).

## Run it locally

```sh
pnpm install
pnpm dev
```

Then open [http://localhost:3000](http://localhost:3000).

## My projects today

Until the site is live, you can find them on my [GitHub profile](https://github.com/Ali-Hareth).
