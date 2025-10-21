### Tech stack – MVP (z `pgvector`)
- **Frontend**: Astro 5 + React 19 + TypeScript 5 + Tailwind 4 + shadcn/ui.
- **Backend**: Supabase (Postgres, Auth, RLS, Storage) + `pgvector` na wektory (HNSW/IVFFlat).
- **AI**: OpenRouter.ai (limity budżetu, wybór modeli).
- **Worker + harmonogram**: 1 kontener (Node/Python) uruchamiany co 15 min (Supabase cron lub GitHub Actions), realizuje: walidację CSV, deduplikację, embeddingi, klastrowanie, klasyfikację, digesty, audyt.
- **CI/CD i hosting**: GitHub Actions + Docker na DigitalOcean.

### Bezpieczeństwo (MVP)
- TLS, RLS w Postgres, audyt triggerami i logami, snapshoty/backup, sekrety w GHA/DO, rate limiting i nagłówki CSP.

### Ryzyka/kompromisy
- Bardzo duże wolumeny i złożone zapytania semantyczne mogą wymagać docelowo dedykowanej bazy wektorowej.
- Astro + shadcn/ui może wymagać drobnych obejść; w razie potrzeby rozważalny Next.js, lecz nie blokuje MVP.