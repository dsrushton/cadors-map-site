# CADORS map: public site

Built output only. Nothing here is edited by hand.

- `public/index.html`: the map (from `~/Projects/cadors/bin/cadors_map.py`)
- `public/log.html`: the master-log table (from `bin/cadors_view.py`)

To update, run `~/Projects/cadors/bin/cadors_publish.sh`. It rebuilds both pages from the
local data, commits here and pushes. Cloudflare Pages (project `cadors-map`, output
directory `public`, no build command) deploys every push to `main`.

Source data, databases and scripts stay in `~/Projects/cadors` and are not published.
