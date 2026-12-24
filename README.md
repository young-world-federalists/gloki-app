# gloki-app

Publishes the main Gloki site, https://app.globaldemocracyinitiative.org.

This repository holds one workflow and no code. It takes the app's source from
[gloki-engage](https://github.com/young-world-federalists/gloki-engage) at a commit that is already in
its `main`, builds it with `npm run build:main`, and publishes it to this repository's GitHub Pages.

- **Publish:** Actions, "Publish the main Gloki site", Run workflow, with `main`. About one minute.
  Never while a vote people are taking part in is open.
- **Settings:** this repository's Actions variables (none are secrets; each ships to every browser).
- **What the main site shows, and how a part gets there:** `src/features.ts` and
  `docs/STAGING_AND_MAIN.md` in gloki-engage. New work is tried on the staging site first
  (https://young-world-federalists.github.io/gloki-engage/).
- **What is online:** `/version.txt` on the site names the source commit and the SHA-256 of every file;
  the run's summary on GitHub has the same text.

The workflow file is a copy of `tools/main-site/publish.yml` in gloki-engage. Change it there first.
