# Data Model: Upgrade Astro

No data involved. The only state changed is dependency metadata:

- **Framework version**: `package.json` `dependencies.astro` (`^7.4.7` -> `^7.5.2`) and the resolved entry in `yarn.lock`.
- **Runtime version pin**: `>=22.23.4` in `package.json` engines, `.tool-versions` (22.23.4), `netlify.toml` `NODE_VERSION`. Unchanged; must stay consistent.
