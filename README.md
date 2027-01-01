# tajemniktv.github.io

This repository now only redirects <https://tajemniktv.github.io> to the current website at <https://tajemniktv.com/>.

GitHub Pages cannot issue a server-side 301 redirect, so `index.html` and `404.html` use a meta refresh, a canonical link, a small JavaScript `location.replace` enhancement, and a visible fallback link. The `404.html` copy means old deep links also land on the new site instead of dead-ending.

The old Astro site and its Node dependencies were removed, so there is no build step and no `package.json` / `package-lock.json` to maintain.

The old site content remains recoverable from git history.
