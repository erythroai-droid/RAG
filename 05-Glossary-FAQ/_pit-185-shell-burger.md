## PIT-185 — Shell site-content fallback poisons burger menu on /blog and /portfolio

**Tags:** `cache`, `navbar`, `blog`, `portfolio`, `unstable_cache`, `supabase`
**Seen:** 2026-11-30 — burger on `/blog` and `/portfolio` showed static defaults (КЕЙСЫ / CASE STUDIES, old phone) while `/`, `/about` kept the CMS Header menu.

**Symptom:** Blog/portfolio list chrome differs from the rest of the site: shorter nav, no Home / Ai-Аудит, no Services/Solutions accordions, default phone in the open burger.

**Cause:** Those routes use `getCachedShellSiteContent`. On a Postgres timeout (`EAUTHTIMEOUT`) the loader returned `defaultSiteContent`, and `unstable_cache` stored that fallback with no TTL. Full `getCachedSiteContent` stayed healthy, so only shell pages looked wrong until the tag/key was cleared.

**Fix:** Cached loaders throw on Payload/DB failure; `getCachedSiteContent` / `getCachedShellSiteContent` / `getCachedSeoSettings` catch and return defaults for the current request only. Cache keys bumped to `site-content-v21-no-fallback-cache`, `site-shell-content-v7-no-fallback-cache`, `seo-settings-v2-no-fallback-cache`.

**Prevent:** Never return a soft fallback from inside a function wrapped by `unstable_cache`. Soft-fallback only in the wrapper after the cache call. After a pooler blip, soft-save Header (or `POST /api/revalidate`) so ISR pages rebuild.

> Merge into `pitfalls-troubleshooting.md` when that file is not locked by Obsidian sync.
