
# TraktorTorget — MVP

Mobilanpassad köp- och säljplattform för EPA/A-traktor-kulturen.
Stack: React + TypeScript + Vite + Supabase + Tailwind CSS.

## Funktioner
- Gästläge: bläddra, söka och filtrera annonser.
- Supabase Auth: registrering och inloggning.
- Profiler: visningsnamn, ort och profilbild.
- Annonser: skapa, redigera, radera och visa detaljer.
- Fordonsfält: miltal, registreringsår, regnummer, senaste/nästa besiktning.
- Bildgalleri, säljarprofil och omdömen.
- Kontakt med säljare via e-postbaserad MVP-länk (intern chatt är nästa utvecklingssteg).
- Profilbildsuppladdning och grundläggande omdömen.
- Responsiv layout för mobil, surfplatta och desktop.
- RLS-policyer i databasen och validering i formulär.

## Kom igång
1. Installera Node.js 20+.
2. Kör `npm install`.
3. Skapa ett Supabase-projekt: https://supabase.com
4. Kopiera `.env.example` till `.env.local` och fyll i Supabase URL och anon key.
5. Kör SQL-filen `supabase/schema.sql` i Supabase SQL Editor.
6. Skapa en Storage-bucket `listing-images` och `avatars` (instruktion/policies finns i SQL-kommentarerna).
7. Kör `npm run dev`.

Skapa buckets `listing-images` och `avatars` som Public i Supabase Storage. Begränsa uppladdningar med policies till användarens egen UUID-mapp. Lägg till policies för publik läsning och auth-krävd upload; se kommentarerna i `supabase/schema.sql`.

## Produktionsbygge
`npm run build` och `npm run preview`.

## Viktigt före publik lansering
- Konfigurera Supabase e-postverifiering, CAPTCHA/rate limiting och återställning av lösenord.
- Lägg till moderering, rapportering, blockering och tydliga användarvillkor.
- Intern chatt bör byggas med Supabase Realtime + server-side abuse controls innan lansering.
- Håll Supabase service-role key hemlig. Den får aldrig ligga i klienten.
- Kontrollera fordonsannonser och särskilt personuppgifter/regnummer enligt juridisk rådgivning och dataskydd.
- Denna MVP är en utvecklingsgrund, inte en färdig juridiskt granskad tjänst.

## Projektstruktur
`src/components` UI-komponenter, `src/pages` sidor, `src/lib` Supabase-klient och helpers, `src/types` modeller.
