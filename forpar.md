# prettiermapsextended — for Pär

## Queue
| # | What | Model | Size | Notes |
|---|------|-------|------|-------|
| 1 | 🙋 Drive the unreleased layer fixes in QGIS 4, then say "release 1.5.3" | — | 15 min | Both fixes are on main (`e1754be` per-layer sublayers, `423dd17` same-named styles), listed under Unreleased in CHANGELOG; tests only cover them headlessly. Run `make zip_plugin`, install the zip in QGIS 4 (Plugins → Install from ZIP), load two MapTiler vector basemaps, open Prettier Maps. Pass: toggling a sublayer in one basemap leaves the other alone, and two same-named styles (e.g. `fill` under water and under landcover) each get their own working checkbox. Use version 1.5.3: 1.5.2 is live and the registry may count withdrawn 1.5.1 as used. |
