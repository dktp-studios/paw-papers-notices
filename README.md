# paw-papers-notices

Public notices for the Paw Papers app (privacy policy), published with GitHub Pages.

Status: published with GitHub Pages at https://dktp-studios.github.io/paw-papers-notices/privacy/ (2026-12-04).

To publish (GitHub Free needs a public repo for Pages):

1. Fill in the contact email in `privacy.md` and drop "(draft)" from the date line.
2. Make the repo public: `gh repo edit --visibility public --accept-visibility-change-consequences`
3. Turn on Pages from `main`, root: `gh api -X POST repos/{owner}/paw-papers-notices/pages -f "source[branch]=main" -f "source[path]=/"`
4. The policy is then at `https://<owner>.github.io/paw-papers-notices/privacy/`. Paste that into Play Console, App content, Privacy policy.
