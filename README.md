# Borehole validation dataset: groundwater potential model, Minna Basement Complex, north-central Nigeria

This dataset supports the independent validation of a GIS-based fuzzy-AHP groundwater
potential model for the Minna area, Niger State, Nigeria. It contains 103 boreholes with
documented yield outcomes, together with the value of the composite groundwater potential
index and of each of the seven model criteria sampled at every borehole location.

The boreholes were withheld entirely from model construction. Neither the membership
functions nor the criterion weights were informed by them, so the dataset constitutes a
genuinely independent test of the model.

## Files

| File | Description |
|---|---|
| `minna_gwpz_borehole_validation.csv` | The dataset: 103 rows, 16 columns, UTF-8, comma-separated |
| `reproduce_validation.py` | Python script reproducing every validation statistic in the paper from the CSV |
| `README.md` | This file |

## Study area

Minna Sheet 164 SW, between 9°35′00″ and 9°40′00″ N and 6°30′00″ and 6°35′00″ E, covering
84.12 km² of the Nigerian Basement Complex. Coordinates are supplied both as geographic
decimal degrees on WGS84 (EPSG:4326) and as projected eastings and northings on
WGS84 / UTM Zone 32N (EPSG:32632). All raster criteria were resampled to a common 100 m
grid before sampling.

## Column definitions

| Column | Type | Units | Description |
|---|---|---|---|
| `PointID` | text | — | Borehole identifier, unique within the dataset |
| `Latitude_DD` | float | decimal degrees | Latitude, WGS84 (EPSG:4326) |
| `Longitude_DD` | float | decimal degrees | Longitude, WGS84 (EPSG:4326) |
| `X` | float | metres | Easting, WGS84 / UTM Zone 32N (EPSG:32632) |
| `Y` | float | metres | Northing, WGS84 / UTM Zone 32N (EPSG:32632) |
| `Depth_m` | float | metres | Completion depth where recorded; empty for 19 boreholes |
| `Yield_Class` | text | — | Field yield descriptor as recorded (see below) |
| `productive` | integer | 0 or 1 | Binary outcome used in validation: 1 = productive, 0 = non-productive |
| `GWPI` | float | index units | Composite groundwater potential index at the borehole |
| `LinDens_raw` | float | km km⁻² | Composite lineament density |
| `SPI_raw` | float | metres | Source Parameter Imaging depth to magnetic basement |
| `Geomorph_raw` | float | class code | Geomorphon landform class (see below) |
| `Slope_raw` | float | degrees | Terrain slope |
| `DrainDens_raw` | float | km km⁻² | Drainage density |
| `Lithology_raw` | float | class code | Mapped lithological unit (see below) |
| `LULC_raw` | float | class code | Land use / land cover class (see below) |

### Yield classes

Field descriptors were consolidated into the binary `productive` variable as follows:

- **Productive (n = 69):** `good` (51), `productive` (18)
- **Non-productive (n = 34):** `unproductive` (14), `very low yield` (13), `low yield` (5), `average` (2)

The original descriptor is retained in `Yield_Class` so that alternative groupings can be
tested. Yield is a qualitative classification rather than a measured discharge rate; this
bounds the accuracy achievable against it and is discussed as a limitation in the paper.

### Geomorphon landform classes (`Geomorph_raw`)

Derived with the geomorphons method (Jasiewicz and Stepinski, 2013) from the filled SRTM-1
DEM, using a 306 m search distance and a 1° flatness threshold. Codes run 1 to 10 in order
of increasing flow convergence: 1 flat, 2 peak, 3 ridge, 4 shoulder, 5 spur, 6 slope,
7 hollow, 8 footslope, 9 valley, 10 pit. Classes 2 and absent codes do not occur at
borehole sites.

### Lithological units (`Lithology_raw`)

| Code | Unit |
|---|---|
| 1 | Migmatite |
| 2 | Porphyritic granite (OGp) |
| 3 | Fine-grained granite (OGf) |
| 4 | Schist |
| 5 | Medium-grained granite (OGe) |
| 6 | Coarse-grained granite (OGc) |

Digitised from the Nigerian Geological Survey Agency 1:100,000 geological map of Sheet 164
(Minna SW), supplemented by field observation.

### Land use / land cover classes (`LULC_raw`)

| Code | Class |
|---|---|
| 0 | Built-up |
| 1 | Bare soil |
| 2 | Water |
| 3 | Vegetation |

Random Forest classification of Sentinel-2 Level-2A imagery (bands B2–B4, B8 at 10 m;
B11–B12 resampled to 10 m), with NDVI, NDWI and NDBI as additional inputs.

### Composite index (`GWPI`)

The groundwater potential index is a weighted linear combination of the seven criteria.
Each criterion was standardised to a continuous 1–10 suitability score by a fuzzy membership
function, then combined using Analytic Hierarchy Process weights expressed as percentages
(lineament density 28.09, SPI 19.70, geomorphology 16.16, slope 13.26, drainage density
8.77, lithology 8.77, land use/land cover 5.26). Weights were derived by the row geometric
mean method from a pairwise comparison matrix with a consistency ratio of 0.021. The index
therefore has a theoretical range of 100 to 1,000; across the study area it spans 234 to 823,
and at the 103 boreholes it spans 253 to 673.

## Provenance

Borehole records were gathered during field campaigns conducted over two years across the
Minna area. The raw aeromagnetic data from which the SPI criterion was derived were supplied
by the Nigerian Geological Survey Agency and are not redistributed here; requests for those
data should be directed to the Agency.

## Headline results reproducible from this file

| Quantity | Value |
|---|---|
| Integrated model ROC-AUC | 0.629 (95% CI 0.505–0.750) |
| Success-rate curve AUC | 0.533 |
| Mean index, productive vs non-productive | 467.9 vs 430.6 (Mann-Whitney p = 0.033) |
| SPI single-criterion AUC | 0.672 (95% CI 0.563–0.781) |
| SPI rank correlation with yield | Spearman rho = 0.281, p = 0.004 |
| Lineament density single-criterion AUC | 0.560 (rho = 0.098, p = 0.326) |
| Zone success rates, Very Low to Very High | 43.3, 79.2, 76.2, 87.5, 58.3 per cent |

Running `reproduce_validation.py` regenerates each of these from the CSV alone. The
map-removal sensitivity analysis reported in the paper additionally requires the criterion
raster grids and is not reproducible from this file.

## Reuse

Licensed CC BY 4.0. Please cite both the dataset and the associated article.

**Associated article:** Ejepu, J.S., Jimoh, M.O., Abdullahi, S., Akpan, M.L., Ozegin, K.O.,
Alaka, B.N., Anie, N.O., Ali, E.S. Development and borehole-yield validation of a fuzzy
logic-AHP model incorporating aeromagnetic depth-to-basement data for groundwater potential
mapping, Minna Basement Complex, north-central Nigeria. *Journal of African Earth Sciences*
(submitted).

**Contact:** Jude Steven Ejepu, Department of Geology, Federal University of Technology,
Minna, Niger State, Nigeria. ejepu.jude@futminna.edu.ng

## References cited in this README

Jasiewicz, J., Stepinski, T.F., 2013. Geomorphons: a pattern recognition approach to
classification and mapping of landforms. *Geomorphology* 182, 147–156.
https://doi.org/10.1016/j.geomorph.2012.11.005
