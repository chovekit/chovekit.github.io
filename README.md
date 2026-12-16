# site/: public pages (privacy policies) for GitHub Pages

Plain HTML + one CSS file, no JavaScript, no trackers, no external assets.
- index.html: ChovekIT app list + contact. One `<app>/privacy.html` per app (copy red-light/, edit text).
- Published 2026-12-15 to github.com/chovekit/chovekit.github.io (main, repo root = this folder) → https://chovekit.github.io. Token: /root/secrets/github-chovekit.token (Contents RW on that repo only). To update: copy site/ into a clone and push (see git history of this file).
  then put https://<user>.github.io/<repo>/<app>/privacy.html into Play Console → App content → Privacy policy.
