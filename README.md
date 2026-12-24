# khola-data-1: map layers for Khola

Prepared map layers of Nepal, read by the [Khola website](https://bisheshkhanal036-afk.github.io/khola/). The layers are shared between [khola-data-1](https://github.com/bisheshkhanal036-afk/khola-data-1) and [khola-data-2](https://github.com/bisheshkhanal036-afk/khola-data-2) to keep each repository small enough for GitHub Pages.

| To find | Go to |
|---|---|
| **The website** | [Open Khola](https://bisheshkhanal036-afk.github.io/khola/) |
| **Source code, methods and limitations** | [FloodHUBnepal](https://github.com/bisheshkhanal036-afk/FloodHUBnepal) |
| **Full credits and licences** | [DATA-LICENCES.txt](DATA-LICENCES.txt) |

## Layers in this repository

| Folder in `layers/` | Contents | Unit | Type | Value from stored code *c* | No data | Licence |
|---|---|---|---|---|---|---|
| `dem_elevation` | Elevation | m | uint16 | `c * 0.5` | 65535 | CC BY 4.0, with Copernicus terms for filled gaps |
| `hand` | Height above nearest drainage | m | uint8 | `(c / 8) ** 2` | 255 | CC BY 4.0, with Copernicus terms for filled gaps |
| `dist_to_river` | Distance to river | m | uint8 | `(c / 2) ** 2` | 255 | ODbL 1.0 |
| `dist_to_road` | Distance to road | m | uint8 | `(c / 1.5) ** 2` | 255 | ODbL 1.0 |
| `soil_infiltration` | Sand content of the soil | % | uint8 | `c` | 255 | CC BY-SA 4.0 |
| `precipitation_chirps` | Annual rainfall | mm/yr | uint8 | `c * 25` | 255 | Public domain |
| `flood_hazard_meteor` | Modelled flood depth | m | uint8 | `(c / 60) ** 2` | 255 | ODbL 1.0 |
| `observed_nepal_2024_terai` | Recorded flood, eastern Terai, September 2024 | 1 = flooded | uint8 | `c` | 255 | CC BY-SA |
| `observed_rasuwa_2026` | Recorded flood, Rasuwa, 2026 | 1 = flooded | uint8 | `c` | 255 | CC BY-NC 4.0, non-commercial |
| `observed_nepal_2026_emsr927` | Recorded flood, Copernicus EMSR927, 2026 | 1 = flooded | uint8 | `c` | 255 | Copernicus terms |
| `building_count` | Number of buildings | per cell | uint8 | `c` | 255 | ODbL 1.0 |

## Format

- **Files:** each layer is split into 7 GeoTIFF files, `r0.tif` to `r6.tif`, which together cover Nepal.
- **Grid:** 30 m cells in UTM Zone 45N (EPSG:32645).
- **Values:** stored as whole-number codes to keep the files small. Use the formula in the table to get real values. They are rounded, so do not treat them as exact copies of the sources.

```python
import numpy as np
import rasterio

with rasterio.open("layers/hand/r0.tif") as src:
    c = src.read(1).astype(float)
c[c == 255] = np.nan
values = (c / 8) ** 2
```

## Before you use them

The layers were cut, resampled and rounded for flood susceptibility mapping. For other work, go to the original sources. The providers do not endorse Khola. Each layer keeps its source's licence, and the MIT licence of the Khola code does not cover them.
