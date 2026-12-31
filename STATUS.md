# Sessionsstatus — Milräknar-projektet
*Senast uppdaterad: 2026-12-31 (🛡️ säkerhetsuppdatering #13, se nedan — ingen funktionell ändring). Föregående: 2026-03-28*

---

## 🛡️ SÄKERHETSUPPDATERINGAR (2026-10-26 – 2026-12-31, Säkerhetsvakten)
Gjord utanför feature-flödet, godkänd och mergad av Carl. **Ingen applogik ändrad.**

| PR | Ändring | Läge |
|----|---------|------|
| #1 | Deploy-workflow **Node 20 → 22** + `check-latest: true` (Node 20 är EOL, Brotli CVE-2026-111497). `npm audit fix` utan major: 2 kritiska + 6 höga → 2 kritiska + 1 hög | Mergad 2026-10-26, Pages-deploy grön |
| #2 | Ny `.github/dependabot.yml`: veckovis bevakning av **npm** (minor/patch i en grupp-PR, major separat) och **GitHub Actions** (en grupp-PR). Ingen kod ändrad | Mergad 2026-10-28 |
| #6 | **vite 5 → 8.3.5, vitest 1 → 5.0.5**, `@types/node` → ^22. `build.target` låst till Vite 5:s standard (`es2020`/`safari14`) för äldre iPhones | Mergad 2026-10-28 på Carls OK, Pages-deploy grön. `npm audit`: 0 sårbarheter |
| #11 | `cross-spawn` 7.0.6 → **7.1.2** (bara `package-lock.json`). GHSA-ghv9-86vm-4v8m / CVE-2026-137199, kritisk men bara Windows; bara dev (eslint). Ingen kod ändrad | Mergad 2026-12-01 (`ced0ca8`) på Carls "merga". Pages-deploy grön. `npm audit`: 0 höga/kritiska (7 medel i dev) |
| #12 | **vite 8.3.5 → 8.3.8** (`package.json` `^8.3.8` + `package-lock.json`). CVE-2026-140097: kodinjektion i Vites **dev-server**, **aktivt utnyttjad** (CISA KEV 2026-12-11), fixad i 8.3.7. Bara `npm run dev` berördes — den byggda sidan på GitHub Pages påverkades inte. Ingen kod ändrad | Mergad 2026-12-14 (`4a488ad`) på Carls "merga". Lokalt före PR: typkontroll, 6/6 tester och bygge gröna (repot har ingen PR-CI). Pages-deploy grön 2026-12-14 |
| #13 | `js-yaml` 4.3.2 → **4.3.3** (bara `package-lock.json`, `npm update js-yaml`). GHSA-2xrw-5p2q-h55j / CVE-2026-162278, HIGH (okontrollerad resursförbrukning); bara dev (eslint), följer inte med till GitHub Pages. Ingen kod ändrad | Mergad 2026-12-31 (`29526fa`) av Säkerhetsvakten på Carls "ja". Lokalt före PR: typkontroll, lint, 6/6 tester och bygge gröna (repot har ingen PR-CI). Pages-deploy grön 2026-12-31 |

- **Kvar (inte gjort):** inget högt eller kritiskt — `npm audit` 8 medel i dev.
- **Produktionskoden har 0 sårbarheter.** Appen har inga runtime-beroenden.
- **Utvecklingsverktygen är rensade (#6): 0 sårbarheter.** Regler för ny kod: Vitest 5 och Vite 8 gäller (**golv vite 8.3.8**, #12 — sänk inte under 8.3.7; kör `npm install` efter pull innan `npm run dev`), och `build.target` ska inte höjas utan ett beslut (iPhone-stöd). `@types/node` följer Node 22 (deployen). Dependabot #8 och #9 stängdes eftersom de ersattes av #6.
- **Dependabot är nu på (#2):** räkna med veckovisa Dependabot-PR:er för npm och GitHub Actions (t.ex. `actions/checkout@v4`, `setup-node@v4`). Majorhöjningar (vite 8 / vitest 5) kommer som egna PR:er och kräver test före merge. Dependabots *security updates* i repo-inställningarna är fortfarande avstängda.

**Säkerhetsvakten** kör vardagar 07:46 och uppdaterar den här sektionen när en säkerhets-PR mergats. Minne och fyndlista: `carlgerhardsson/sakerhetsvakt` (`status.md`).

---

## ▶️ BÖRJA HÄR

**Migreringen till Vite + TypeScript är KLAR och live.**

Nästa feature: **Volvo API-integration** — se `PLAN-volvo-api.md`

**Manuella förberedelser innan vi kan starta:**
- [ ] Registrera app på https://developer.volvocars.com — notera VCC API Key, Client ID, Client Secret
- [ ] Notera ditt VIN (finns i Volvo-appen)
- [ ] Sätt upp GCP-projekt med Secret Manager och Service Account (se Steg C i PLAN-volvo-api.md)

**När förberedelserna är klara — öppna ny chatt och skriv:**
> "Läs PLAN-volvo-api.md i milrakt och starta feature/volvo-api med BMAD"

---

## Vad vi har byggt

En mobilanpassad PWA för att följa upp körsträcka vid privat elbilsleasing.

- **Avtal:** 3 000 mil över 3 år, från 16 feb 2026 till 16 feb 2029
- **Live URL:** https://carlgerhardsson.github.io/milrakt/
- **Repo:** https://github.com/carlgerhardsson/milrakt
- **Stack:** Vite + TypeScript + Vitest + GitHub Actions

---

## Miljö och verktyg

### Claude Desktop + Filesystem MCP ✅
### Claude Code CLI ✅ — v2.1.85
### BMAD ✅ — v6, 43 skills
### Vite + TypeScript-migrering ✅ — live på GitHub Pages

---

## Feature-historik

| Feature | Status | Arkitektur |
|---------|--------|------------|
| Vite + TypeScript-migrering | ✅ KLAR | GitHub Pages |
| Volvo API-integration | ⏳ Planerad | GitHub Pages + Google Cloud Functions |
| Custom domän (valfri) | 💡 Framtida | TBD |

---

## Viktiga filer

| Fil | Beskrivning |
|-----|-------------|
| `PLAN-volvo-api.md` | Plan för Volvo API med GCP ⏳ |
| `PLAN-migrering.md` | Genomförd Vite-migrering ✅ |
| `ARBETSSATT-MALL.md` | Generell mall för nya projekt |
| `CLAUDE.md` | Projektminne för Claude Code CLI |
| `_bmad-output/project-context.md` | 30 regler för AI-agenter |
| `_bmad-output/planning-artifacts/architecture.md` | Vite-arkitektur ✅ |
