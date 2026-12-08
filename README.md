# Supabase para EasyPanel (con Google)

Copia de la plantilla `supabase/code` de https://github.com/easypanel-io/compose con el inicio de sesión con
Google agregado al servicio `auth`. En EasyPanel se usa como fuente **Git** (rama `main`, ruta `/`): así llegan
también los archivos de `volumes/` que necesitan vector, kong y la base.

Variables en Environment: `GOTRUE_EXTERNAL_GOOGLE_ENABLED=true`, `GOTRUE_EXTERNAL_GOOGLE_CLIENT_ID`,
`GOTRUE_EXTERNAL_GOOGLE_SECRET`. La dirección de regreso que se registra en Google Cloud es
`<API_EXTERNAL_URL>/auth/v1/callback`.

---

# Supabase Docker

This is a minimal Docker Compose setup for self-hosting Supabase. Follow the steps [here](https://supabase.com/docs/guides/hosting/docker) to get started.
