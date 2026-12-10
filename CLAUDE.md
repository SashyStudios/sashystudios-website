# Sashy Studios website rules

- Static site on GitHub Pages. Edit HTML/CSS/JS directly. No build step.
- Line endings: changelog.html uses CRLF. index.html and phonecheck-privacy.html use LF. Preserve each file's existing endings.
- Never use em dashes in any text added to the site.
- Changelog: whenever an app gets a new release or a user-visible app change, add an entry to that app's section in changelog.html in the same commit. Give the entry a data-date="YYYY-MM-DD" attribute. Site-only tweaks (layout, nav, images, copy fixes) do NOT get a changelog entry.
- When an app release changes, also update that app's Download link and feature bullets in index.html.
- Never commit APKs, keystores, key.properties or passwords.
- After any push, report the commit hash and the diff stat.
- Latest update strip: when you add an app changelog entry, update the .latest-update strip in index.html (text, date, and link anchor) in the same commit.
