# Prijsvergelijker — Dashboard

Statisch dashboard voor de Hipdekbedovertrek Prijsvergelijker. Leest de
resultaten uit Supabase en toont ze achter een login (Supabase Auth).

Deze repo is **publiek** zodat GitHub Pages het gratis kan serveren. Dat is
veilig: de pagina bevat alleen de **anon key** (die hoort publiek te zijn) en de
data is afgeschermd via Supabase Auth + een RLS-policy die alleen ingelogde
gebruikers laat lezen.

> De scraper/het backend-script staat in de aparte (private) repo
> `prijsvergelijker`.

## Configureren

Open `index.html` en vul bovenin het `<script>`-blok in:

```js
const SUPABASE_URL = "https://JOUW-PROJECT.supabase.co";
const SUPABASE_KEY = "JOUW-ANON-KEY";   // de ANON key, niet de service-role key!
```

## Live zetten op GitHub Pages

1. **Settings → Pages** → bij *Source* de branch `main` en map `/ (root)` kiezen.
2. Na een paar minuten staat het dashboard op
   `https://<gebruiker>.github.io/prijsvergelijker-dashboard/`.
3. Inloggen met een account dat je in Supabase hebt aangemaakt
   (Authentication → Users → Add user).
