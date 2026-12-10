# IceBrick 8760 V3.24 Delta version: change log (10 Dec 2026)

Builds on V3.23. Results unchanged.

## Weather pack split in two files (GitHub web upload limit is 25 MB)
- `icebrick-weather-real.js` (5.8 MB): the V3.22 pack, byte for byte (sha256 ef142c88…). Base year 2025, design days, 20 design weeks per hub, Delta's own years.
- `icebrick-weather-years.js` (19.5 MB, new): full years 2006 to 2024 for every other hub. Loaded right after the first file; it adds `hubs[key].years` and the meta notes. Appomattox reuses Northern Virginia's years (same ERA5 point) instead of carrying a copy.
- The page loads both: a second `<script src="icebrick-weather-years.js">` after the first. Without the second file the page still runs, as in V3.22 (last measured year, red banner).
- Check: Northern Virginia and Appomattox, 70/30 hybrid, RS 25, `-DY`: 4.14 MW IT, 39,501 ton-h, design year 2012 peak 141.50 MW, identical to the single 26 MB file of V3.23.
