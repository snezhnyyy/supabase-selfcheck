# Supabase access self-check

Free, browser-only check of your Supabase access rules (RLS, policies, grants, storage buckets, SECURITY DEFINER functions, views).

**Open:** https://snezhnyyy.github.io/supabase-selfcheck/

1. Copy the read-only export query from the page.
2. Run it in your own Supabase SQL Editor and copy the JSON result.
3. Paste it into the page. Findings and fix SQL appear right there.

Nothing is uploaded: the page is a single static HTML file with no external requests (see the CSP header in the source). The query reads catalog metadata only, never row data or secrets.

Heuristic check, may report false positives. Only run it on projects you own.
