# Marketplenum — test site

Test site: https://test.marketplenum.com. Every change to Marketplenum (the Advertising platform, Marketplace
automation and the site around them) is built and pushed here first. The live site https://marketplenum.com
(repo `Giorgilomidze/marketplenum`) only receives releases: the tested files, copied unchanged by
`tools/release.py` after the owner's "push".

- Static site on GitHub Pages: plain HTML, CSS and JavaScript, no build step. Pushing to `main` publishes it.
- Same backend (Supabase project) and the same logins as marketplenum.com: the test site works on real data,
  so test with your own test company or workspace, never with a client's.
- `test-site.js` marks this site (orange frame, "TEST SITE" tag, "TEST ·" in the tab title, no indexing). On
  marketplenum.com it does nothing, so the files can stay the same on both sites.
- Each site keeps its own `CNAME`, `robots.txt` and `README.md`; the release never copies them.
- Before every push the pre-push hook runs `tests/site-check.mjs` (install once: copy `tests/pre-push` to
  `.git/hooks/pre-push`).
