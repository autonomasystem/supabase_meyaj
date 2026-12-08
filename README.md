# Supabase para EasyPanel (con Google)

Copia de la plantilla `supabase/code` de https://github.com/easypanel-io/compose con el inicio de sesión con
Google agregado al servicio `auth`. En EasyPanel se usa como fuente **Git** (rama `main`, ruta `/`): así llegan
también los archivos de `volumes/` que necesitan vector, kong y la base.

Variables en Environment: `GOTRUE_EXTERNAL_GOOGLE_ENABLED=true`, `GOTRUE_EXTERNAL_GOOGLE_CLIENT_ID`,
`GOTRUE_EXTERNAL_GOOGLE_SECRET`. La dirección de regreso que se registra en Google Cloud es
`<API_EXTERNAL_URL>/auth/v1/callback`.

La base (`db`) también está en la red `easypanel` con el alias `meyaj-demo-db`: la app de meyaj (servicio App)
se conecta con `DATABASE_URL=postgres://postgres:<POSTGRES_PASSWORD>@meyaj-demo-db:5432/postgres`.

---

# Supabase Docker

This is a minimal Docker Compose setup for self-hosting Supabase. Follow the steps [here](https://supabase.com/docs/guides/hosting/docker) to get started.
