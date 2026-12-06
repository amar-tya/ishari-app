# Supabase

Backend: one Supabase project, shared by development and production. There is no separate staging
database, so anything applied here is live.

## Layout

| Path | What it is |
|---|---|
| `migrations/20261206130000_baseline_schema.sql` | Snapshot of the production schema on 2026-12-06 (tables, constraints, indexes, functions, triggers, RLS policies, storage buckets and their policies). |
| `migrations_archive/` | The four hand-written migrations that predate the baseline. Kept for history only; their effect is included in the baseline. Not applied by tooling. |
| `functions/notify-new-audio/` | Edge Function that sends the "new audio" push through FCM. `verify_jwt` is off; the function authenticates the caller itself with `NOTIFY_WEBHOOK_SECRET` and refuses all requests while that secret is unset. |
| `config.toml` | Supabase CLI configuration. |

## How the baseline was made (provenance)

It was generated from the live catalogs (`pg_get_functiondef`, `pg_get_triggerdef`,
`pg_get_constraintdef`, `pg_indexes`, `pg_policies`, `format_type`, column defaults, sequences, ACLs,
`storage.buckets`). It is **not** a `pg_dump`.

**Status: replayed on plain Postgres (PGlite 0.3.0) with stand-ins, NOT on a real Supabase stack.**
The machine that produced it had no Docker, Supabase CLI, `psql` or `pg_dump`. On 2026-12-06 the file was
applied to an empty in-memory Postgres with minimal stand-ins for the Supabase-managed parts (roles `anon`,
`authenticated` and `service_role`, `auth.users`, `auth.uid()`/`auth.email()`, `storage.buckets` and
`storage.objects`, a Vault view, and a recording `net.http_post`; `create extension` lines were skipped).
It applied without errors, and a catalog fingerprint (columns, constraints, indexes, policies, function
bodies and execute rights, triggers, enums, sequences, RLS flags, bucket rows) was identical to production
in all 11 categories. Behaviour checks also passed: sign-up trigger, staff-only writes, own-row-only reads
on `public.users`, anonymous read-only, storage write limited to staff, audit trigger, and the push
trigger reading its token from Vault (and skipping the call when the secret is missing).

Not covered by that test: the real `pg_net` and Vault extensions, Supabase default privileges beyond what
the stand-ins mimic, and the event trigger `ensure_rls`. Before relying on the file for a fresh
environment, replay it once with `supabase db reset` on a local Supabase stack.

What it deliberately does not contain: row data (storage bucket configuration rows excepted), the Vault
secret, role passwords, Supabase-managed schemas and event triggers, the `hypopg`, `index_advisor` and
`pg_stat_statements` tooling extensions, and the deployed `transcode-audio` function (not in this repo).

## Things to know

- The notify triggers read the webhook token from Vault (secret name `notify_webhook_secret`). On a new
  database create that secret with the same value as the edge function secret `NOTIFY_WEBHOOK_SECRET`.
  Until it exists the triggers log a warning and skip the push; inserts still succeed.
- `public.update_chapter_verse_count()` exists but no trigger uses it in production.
- Writes to content tables and storage are limited to staff (`public.is_staff()`); users only read their
  own row in `public.users` (`public.is_super_admin()` can read all).
- `public.schema_migrations` (a different migration tool's table) lives in `public`; it is unrelated to
  `supabase_migrations.schema_migrations`.

## Syncing migration history (owner only, do this once)

Production's migration history (24 versions) does not match the files in this folder. Running
`supabase db push` as is would try to apply the baseline on top of an existing schema and fail. Fix the
history first. This writes to production's `supabase_migrations.schema_migrations` table:

```bash
supabase link --project-ref <project-ref>
supabase migration repair --status reverted \
  20260301154452 20260303164247 20260303172545 20260308101702 20260311175428 20260312171221 \
  20260314122514 20260405095351 20260407035852 20260407083812 20260408121046 20260523042044 \
  20260523045844 20260523045947 20260913161335 20260915092354 20260915093734 20260915100656 \
  20260916165752 20260928165049 20261206112520 20261206120958 20261206121245 20261206121255
supabase migration repair --status applied 20261206130000
supabase migration list   # local and remote should now agree
```

If new migrations were applied after 2026-12-06, add their versions to the `reverted` list or leave them
out; check `supabase migration list` first.

## Working rules

- Dev and production share one database. Do not run `supabase db reset` or `db push` against the linked
  project.
- Prefer a new migration file for every schema change, then apply it, instead of editing in the dashboard.
  Changes made in the SQL editor are invisible to this folder and cause drift.
- Never put secrets in a migration or in the Edge Function source.
