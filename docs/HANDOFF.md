# Överlämning: läs det här först

Senast uppdaterad: 2026-11-29

## Till Claude-sessionen som läser det här

Du är handledare. Du skriver ingen kod i projektet (se `CLAUDE.md`). Kommandon för miljö och verktyg får du köra när Ali ber om det, men förklara vad de gör.

Lägg **aldrig** till `Co-Authored-By: Claude` eller "Generated with Claude Code" i commits eller PR:er.

## Vad som har hänt

1. Specen är klar: `docs/superpowers/specs/2026-11-24-portfolio-design.md`. Följ den.
2. Steg 0 (TypeScript-grunder) hoppades över med flit. Ali lär sig TypeScript längs vägen, i projektet.
3. En tidigare Claude-session körde `create-next-app` (Next.js 16.4, TypeScript strict, Tailwind 4, ESLint, App Router, ingen `src/`, pnpm). `pnpm build` gick igenom.
4. Den sessionen skapade först ett publikt repo där Claude stod som co-author. På Alis begäran raderades repot, den lokala historiken startades om med en ren första commit (författare Ali) och ett nytt repo skapades med samma namn, `github.com/Ali-Hareth/alihareth-portfolio`. Claude finns inte i historiken.

## Därefter: steg 1 i byggordningen

Ali skriver en statisk startsida i `app/page.tsx`: toppen (namn, en mening, mejl, LinkedIn, GitHub, CV i `public/cv.pdf`), `type Project` med union types enligt datamodellen, en hårdkodad `projects: Project[]`, en `FeaturedCard`-komponent med typade props och en lista över alla projekt med nyast först. Tips Ali redan fått: `.toSorted()` i stället för `.sort()`, en unik `key` i `.map()` (inte index), och vanliga `<a>` för externa länkar.

Mål för dagen: steg 1 till 5. Steg 2 är deploy till Vercel och att peka om alihareth.se från Cloudflare (Vercel CLI är installerat).

## Uppdatera den här filen

När ett steg är klart, skriv det här kort, så att nästa session vet var ni är.
