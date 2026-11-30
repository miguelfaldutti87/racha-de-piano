# Racha de Piano

App web (PWA) para registrar la práctica de piano y mantener una racha diaria.

- Frontend: un solo `index.html`, sin build.
- Backend: Supabase (Auth + Postgres con RLS por usuario).
- Hosting: Netlify, publicando la raíz del repositorio (sin comando de build).

El registro de cuentas está restringido por una lista de emails autorizados (`public.allowed_emails`) en la base.
