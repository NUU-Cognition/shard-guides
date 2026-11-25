# Guides Releases

## Release 0.2.6

- No archive folder (NUU Flint Task 1362). The type file has no `Archive` row. An archived guide stays in its folder with the status `archived`.
- The shard installs no dashboard (NUU Flint Task 1375). `install:` has no entry for `Mesh/(Dashboard) Guides.md`, and the payload `install/inst-gide-dashboard.md` is deleted. An install of this version deletes an installed `(Dashboard) Guides.md` that has no change. A changed copy stays, and the lock record stops listing it. No init, skill, workflow, template, or knowledge file names the dashboard now.

## Release 0.2.4

- The dependency on the Flint shard accepts any version (`"@nuucognition/flint": ""`), so the shard works with Flint 0.3.x and with Flint 0.4.0 (NUU Flint Task 1129).
