# alihareth.se: design och arkitektur

Datum: 2026-11-24 · Status: godkänd i chatten, väntar på din granskning av dokumentet

## 1. Mål

**Vad:** En egen portföljsajt på alihareth.se med en adminpanel där du lägger in projekt och länkar.

**För vem:** En rekryterare som klickat på länken i ditt CV och stannar i 30 sekunder. Första målet är Opera Summer Internship 2027 i Göteborg (TypeScript, rullande antagning).

**Varför just så här:**
- Sajten ska fungera även när din dator är avstängd. Den gamla körde på hemdatorn via en Cloudflare-tunnel och gav fel 530 så fort datorn stängdes av.
- Du lär dig **TypeScript** och **SQL** genom att bygga något riktigt.
- Du skriver all kod själv. Claude är arkitekt och handledare: förklarar, ställer frågor och granskar, men skriver ingen kod i projektet.

**Klart när:** alihareth.se är uppe på Vercel, visar dina projekt i Norrsken-strukturen, och du kan logga in och lägga till ett projekt utan att röra koden.

## 2. Arkitektur i en bild

```mermaid
flowchart LR
  V[Besökare] --> P[alihareth.se på Vercel]
  P --> PUB["Publika sidor<br/>/ och /projects/slug"]
  P --> PX{proxy.ts}
  PX -- "inte Ali" --> F[404]
  PX -- "Ali" --> ADM["/admin"]
  ADM --> SA["Server Action<br/>kollar ID igen + Zod"]
  SA --> DB[(Neon Postgres)]
  PUB -- "SELECT, cachat 5 min" --> DB
  C[Clerk] -. inloggning .-> PX
```

Allt är **en enda Next.js-app**. Det finns inget separat API. Sidorna läser databasen direkt på servern, och adminformuläret anropar serverfunktioner (Server Actions).

## 3. Stack och varför

| Del | Val | Varför |
|---|---|---|
| Ramverk | Next.js (App Router) + TypeScript i strikt läge | Mappstrukturen är routningen. Server Components läser data utan API. |
| Databas | Neon Postgres via Vercel Marketplace | Riktig SQL, gratisnivå, nycklarna läggs in i Vercel automatiskt. |
| Databaslager | **Ren SQL**, inget ORM | Du ska lära dig SQL, inte ett ORM. Frågor skrivs med Neons `sql`-funktion. |
| Typgräns | Zod | Validerar data från databasen och formuläret och ger riktiga TypeScript-typer. |
| Inloggning | Clerk | Inloggning är det farligaste att bygga själv. Registrering avstängd. |
| Utseende | Tailwind CSS | Snabb styling som ligger i koden. |
| Tester | Vitest + Playwright | Logik respektive hela sidor i en riktig webbläsare. |
| Drift | Vercel, kopplat till GitHub | Varje push publiceras automatiskt. |

## 4. Datamodell: tabellen `projects`

En tabell. Ett "case" och en "länk" är samma sak som visas olika (som hos Norrsken).

| Fält | Typ | Regel |
|---|---|---|
| `id` | uuid | genereras automatiskt |
| `slug` | text | måste finnas, **unik** |
| `title` | text | måste finnas |
| `tagline` | text | måste finnas |
| `category` | enum `web`, `ai`, `tool`, `student-org` | måste finnas |
| `built_with` | enum `solo`, `team`, `claude-code` | måste finnas |
| `status` | enum `live`, `in-progress`, `archived` | måste finnas |
| `year` | heltal | måste finnas |
| `featured` | boolean | standard `false` |
| `featured_order` | heltal | får vara tomt |
| `published` | boolean | standard `false` (utkast) |
| `problem`, `solution` | text (Markdown) | får vara tomma |
| `url`, `repo_url` | text | får vara tomma |
| `stack` | text[] | standard tom lista |
| `created_at`, `updated_at` | timestamptz | sätts automatiskt, `updated_at` via trigger |

**Regler i databasen (du skriver dem själv i SQL):**
- Enum-typer, så att `'Live'` eller `'liv'` inte går att spara.
- `UNIQUE` på `slug`.
- `CHECK`: om `featured` är sant måste `problem`, `solution` och `featured_order` vara ifyllda.
- En trigger som sätter `updated_at` vid varje `UPDATE`.

**Varför samma regel både i Zod och i SQL:** Zod ger ett bra felmeddelande i formuläret. Databasen är sista spärren om appen har en bugg. Det kallas *defense in depth*.

Utanför modellen med flit: bilder, egen tabell för taggar, flera användare.

## 5. Sidor och routning

```
app/
├─ page.tsx                    /                    startsida
├─ projects/[slug]/page.tsx    /projects/<slug>     casesida
├─ admin/page.tsx              /admin               alla projekt inkl. utkast
├─ admin/new/page.tsx          /admin/new
├─ admin/[id]/edit/page.tsx    /admin/<id>/edit
├─ sign-in/[[...sign-in]]/     /sign-in             Clerks inloggning, länkas ingenstans
├─ not-found.tsx               egen 404
└─ error.tsx                   egen felsida
proxy.ts                       spärrar /admin (hette middleware.ts före Next 16)
migrations/001_...sql          schemat, skrivet för hand
```

**Startsidan (Norrsken-strukturen):**
1. Topp: namn, en mening, mejl, LinkedIn, GitHub, CV.
2. Utvalda: stora kort där `featured AND published`, sorterade på `featured_order`.
3. Alla projekt: rader med filter (kategori, byggt med, status), nyast först.

**Filter ligger i URL:en** (`/?category=web&built=solo`), inte i React-state. Då går länken att dela, bakåtknappen fungerar och filtret fungerar utan JavaScript.

**Rad utan case** länkar direkt till `url`. `/projects/<slug>` för ett projekt utan case, eller ett utkast, ger 404.

**Casesidan:** titel, tagline, knappar till sajt och repo, *Problem*, *Solution*, fakta (år, kategori, byggt med, status, stack) och "Fler i samma kategori" (max 3).

**Server eller Client Component:** allt är Server Components tills något behöver `onClick` eller `useState`. Client Components behövs bara för filterknapparna och förhandsvisningen av Markdown i admin.

## 6. Dataflöden

**Läsa (besökare):**
```mermaid
sequenceDiagram
  participant B as Besökare
  participant N as Next.js (server)
  participant D as Neon
  B->>N: GET /?category=web
  N->>N: Finns färsk cache (< 5 min)?
  N->>D: SELECT ... WHERE published AND category = $1
  D-->>N: rader (typ okänd)
  N->>N: Zod: rader -> Project[]
  N-->>B: färdig HTML
```

**Skriva (du i admin):**
```mermaid
sequenceDiagram
  participant A as Ali
  participant X as proxy.ts
  participant S as Server Action
  participant D as Neon
  A->>X: /admin/new
  X->>X: inloggad och ADMIN_USER_ID?
  X-->>A: formuläret
  A->>S: Spara
  S->>S: kolla ID igen, Zod-validera
  S->>D: INSERT INTO projects ... (parametriserat)
  D-->>S: ok eller CHECK-fel
  S->>S: revalidatePath("/")
  S-->>A: tillbaka till /admin
```

## 7. Säkerhet

Fyra lager runt `/admin`:
1. **`proxy.ts`** ger **404** till alla som inte är inloggade med ditt ID. Sidan ser ut att inte finnas.
2. **Varje Server Action kollar ditt ID igen.** En Server Action kan anropas direkt och förbi proxyn, så det här är det viktigaste lagret.
3. **Registrering avstängd** i Clerk. Det finns bara ett konto.
4. **Databasens regler** (enums, `CHECK`, `UNIQUE`) stoppar fel data även om allt annat fallerar.

Dessutom:
- **SQL-injektion:** allt som kommer utifrån (URL-filter, formulär) skickas som parametrar (`${värde}` i `sql`-taggen), aldrig ihopklistrat i SQL-strängen. Du testar attacken mot dig själv i steg 6.
- **Hemligheter** (`DATABASE_URL`, Clerk-nycklar, `ADMIN_USER_ID`) finns bara i Vercel och `.env.local`. `.gitignore` täcker dem från första commit.
- **Markdown** renderas utan rå HTML, så texter kan aldrig köra script.

## 8. Fel och tester

- Okänd slug eller utkast: `notFound()` och en egen 404 i sajtens stil.
- Databasen nere: `error.tsx` i stället för vit skärm.
- Valideringsfel: visas vid rätt fält, det du skrivit ligger kvar.
- **Vitest:** Zod-scheman, t.ex. att ett utvalt projekt utan lösningstext stoppas.
- **Playwright:** startsidan laddar, ett filter fungerar, en casesida öppnas, `/admin` ger 404 utan inloggning.
- **`tsc` i strikt läge och `next build`** körs på varje deploy.

## 9. Design

Riktning: **redaktionell och lugn**. Mycket luft, tydlig typografi, nästan svartvitt med en egen accentfärg. Strukturen lånas från norrsken.vc/portfolio, men färger, typsnitt och logga är dina egna. Inga projektbilder i första versionen.

## 10. Drift och domän

- GitHub-repo (privat eller publikt, ditt val; publikt är bra för Opera) kopplat till Vercel. Varje branch får en egen förhandsvisnings-URL.
- Neon installeras via Vercel Marketplace, och nycklarna hämtas lokalt med `vercel env pull`.
- I Cloudflare pekas `alihareth.se` och `www` om till Vercel med proxy **avstängd** (grått moln). `dev.` och `designappen.` ligger kvar på tunneln.

## 11. Byggordning

| Steg | Du bygger | Du lär dig | Klart när |
|---|---|---|---|
| 0 | TypeScript-grunder (2 kvällar) | typer, interface, union types, generics, async | Du kan förklara `type Status = "live" \| "archived"` |
| 1 | `create-next-app` + Tailwind, statisk startsida | App Router, komponenter | Startsidan syns på localhost |
| 2 | Deploy + domän | Vercel, DNS | **alihareth.se fungerar igen** |
| 3 | Neon + första migrationen för hand | `CREATE TYPE/TABLE`, `UNIQUE`, `CHECK`, trigger | Tabellen finns i Neon |
| 4 | `INSERT` dina projekt, försök bryta reglerna | DML, constraints | 3+ projekt inlagda, ett brott stoppat |
| 5 | Startsidan läser databasen + Zod | `SELECT`, `ORDER BY`, typgränsen | Utvalda och lista kommer från databasen |
| 6 | Filter via URL + injektionstest | `WHERE`, parametrisering | Filtren fungerar, attacken misslyckas |
| 7 | Casesidan, 404, fler i samma kategori | dynamiska routes, `LIMIT` | `/projects/wolf-of-chalmers` fungerar |
| 8 | Clerk + proxy med 404 | autentisering, auktorisering | `/admin` ger 404 utloggad |
| 9 | Adminpanelen | Server Actions, `INSERT/UPDATE/DELETE` | Du lägger till ett projekt från webben |
| 10 | Tester, felsidor, designfinish | kvalitet | Alla tester gröna i deploy |

Efter steg 2 fungerar CV-länken igen, även innan databasen finns.

## 12. Utanför scope

Bilder och video, blogg, flera språk (sajten är på engelska), flera användare, sök. Läggs till bara om du ber om det.

## 13. Ordlista

- **App Router:** Next.js sätt att routa, där mappar blir URL:er.
- **Server Component:** komponent som bara körs på servern och kan läsa databasen direkt.
- **Client Component:** komponent med `"use client"` som körs i webbläsaren, behövs för interaktivitet.
- **Server Action:** en serverfunktion som ett formulär kan anropa. Är i praktiken en öppen URL och måste skyddas själv.
- **Migration:** en SQL-fil som ändrar databasens struktur, körs i ordning och sparas i git.
- **Enum:** en typ med ett fast antal tillåtna värden.
- **Constraint:** en regel i databasen (`UNIQUE`, `CHECK`, `NOT NULL`).
- **Parametriserad fråga:** värdet skickas separat från SQL-texten så att det aldrig kan tolkas som kod.
- **Zod:** bibliotek som validerar data vid körning och ger TypeScript-typer.
- **Revalidering:** att säga åt Next.js att bygga om en cachad sida.
- **Defense in depth:** flera oberoende skydd, så att ett fel inte räcker för att något ska gå sönder.
