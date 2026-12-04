# Crowded forests by state

Companion dashboard to a Conversation US article by Aaron Weiskittel, Adam Daigneault, and Christopher Woodall (University of Maine, CTrees), November 2026. The article: https://theconversation.com/cutting-down-a-christmas-tree-wont-hurt-the-forest-but-too-many-trees-left-crowding-the-woods-might-295233

A single static page (`index.html`) with the data inlined and d3 7.9.0 vendored, so it serves from GitHub Pages with no build step.

## Data (updated November 12, 2026)

- `dash_state_crowding_damage_subplot.csv`: 48 lower 48 states. Each remeasured Forest Inventory and Analysis plot visit is one sample, with crowding (relative density, stand density index over its site maximum) averaged over the plot's four fixed-area subplots at the earlier visit. Columns: `n_plots`, `n_conditions` (here the number of remeasured plot visits; the column name is kept for the page code), `plots_crowded_pct` (share of plot visits with relative density of 0.6 or more), `damage_open_pct` and `damage_crowded_pct` (share of open, under 0.35, and crowded, 0.6 or more, plot visits with any recorded natural disturbance by the next visit), `diff_points` with a 95% plot-level cluster bootstrap range (`diff_lo_points`, `diff_hi_points`; 4,000 resamples of whole plots within each state, percentile limits, since most plots were visited more than once), `signal` (higher in crowded, no clear difference, lower in crowded, or too few plots when either class has under 100 plot visits), `top_cause` and `top_cause_share` (the agent recorded most often among the state's disturbed plot visits), `n_open`, `n_crowded`, `small_sample`.
- `dash_national_by_class_subplot.csv`: the same by crowding class for the lower 48, 228,797 plot visits, 1999 to 2026.
- `dash_carbon_context.csv`: published findings the article cites, with sources.

- `dash_annual_risk_curve.csv` (added November 12, 2026): the national annual probability of any recorded natural disturbance by relative density, with its 95% interval, from the annual hazard model (complementary log-log with a log remeasurement-interval offset; forest type, stand age, and ecological section as covariates). Source file `curves.csv` in the Zenodo record.
- `dash_agent_hazard_ratios.csv` (added November 12, 2026): hazard ratio per 0.5 relative density for each disturbance agent with its 95% interval (`table_agents_OR.csv` in the record). The page shows these as percent changes.
- `dash_state_risk_carbon.csv` (added November 12, 2026): by state, forest area, median relative density, the mean predicted annual probability of disturbance, and the expected annual transfer of live aboveground carbon to dead pools (Tg C per year), from `national_carbon_by_state.csv` in the record. The 48 state transfers sum to the national 39.5 Tg C per year (95% interval 23.7 to 58.8, clustered by ecological section). State intervals have not been computed, and the page says so.
- Page figures also quoted from the record: the contrast between relative density 0.3 and 0.6 (ratio 1.09, 1.04 to 1.15 nationally; 1.02, 0.96 to 1.08 East; 1.26, 1.17 to 1.38 West; `contrast_03_06.csv`) and the transfer linked to plots above the median relative density (3.47 Tg C per year, 2.00 to 6.57; `carbon_revision_specs.csv`).

The state gap columns are raw shares, not design-based estimates, and not adjusted for forest type, age, or location. The adjusted results are in the study's code and summary record, doi 10.5281/zenodo.23886182. Not yet peer reviewed. No plot coordinates or identifiers are included. The earlier condition-area files (`*_cp.csv`) are superseded and kept only for the record.

## Source

Weiskittel, A.R., Chivhenge, E., Woodall, C.W., D'Amato, A.W., Daigneault, A. (2026). Data and code: relative density and forest disturbance on the FIA subplot design (conterminous United States, 1999 to 2026). Zenodo, doi 10.5281/zenodo.23886182.

## License

Code MIT, data and text CC BY 4.0.


## Page revision, November 12, 2026

Added the annual risk curve, the agent chart, a third map view (yearly chance of damage), state risk and carbon columns, and a methods panel; replaced the between-visit adjusted figures in the national panel with the annual model; set type and color from the Weiskittel Lab design system (Libre Franklin, Source Sans 3, CRSF green). Latest record version 4.3.0, doi 10.5281/zenodo.24147574.

## Growth and crowding (added November 12, 2026)

The page also shows where growth after tree deaths levels off as forests fill up, from a manuscript in preparation (Chivhenge, Weiskittel, Ray, Woodall, D'Amato, and Daigneault; code and aggregated estimates at doi 10.5281/zenodo.23397937). Not yet peer reviewed.

- `dash_growth_curve_national.csv`: yearly gross (`g`) and net (`n`) aboveground carbon growth, in metric tons of carbon per hectare per year, by relative density (`rd`), each with a 95% whole-plot bootstrap interval (`_lo`, `_hi`). Lower 48 states, unharvested plots.
- `dash_growth_optimum_region.csv`: the relative density at which growth after tree deaths (net growth) levels off in each region (`rd_opt`, with `lo` and `hi` for the 95% interval), the share of unharvested plots above it at their latest visit (`share_above`), the number of plots, and the share of gross growth lost to mortality at that point (`mort_share`).
- `dash_growth_hex_optimum.csv`: for each 60 km hexagon with at least 20 unharvested plots (`n_plots`), the hexagon centroid in EPSG:5070 metres (`x_m`, `y_m`), the median of latest plot relative density minus the leveling point of the plot's region (`med_diff`), and the share of plots above it (`share_above`). Plots were assigned to hexagons from public FIA coordinates.

All three files are aggregates. No plot locations are shown or included.


## 12 km hexagon maps (added December 3, 2026)

The map card now opens on 12 km hexagons, with the state maps kept under the States button. Views: extra damage when crowded, how crowded, yearly chance of damage, carbon moved to dead trees, and growth leveling point, each with a How uncertain companion that colors the 95% range width.

- `dash_hex12.csv` and `dash_hex12.json` (the page reads the JSON; same numbers, scaled to integers): 20,175 hexagons of the 2024 10 m relative density product's hexagon layer. Pointy-top hexagons 12 km from center to corner (21 km across, 374 square kilometers) on an equal-area grid. The `hex12` column holds lattice indices (q r), not coordinates; the page rebuilds each hexagon from them. No plot locations or identifiers are included.
- `rd`, `rd_lo`, `rd_hi`: calibrated mean relative density with a 95% range from the level's standard error. `p`, `p_lo`, `p_hi`: yearly chance of any natural disturbance, stored as a fraction (0.0725 is 7.25%), from the study's annual occurrence model with 200 section-clustered coefficient draws. `tr`, `tr_lo`, `tr_hi`: expected transfer of live aboveground carbon to dead pools, metric tons of carbon per forest hectare per year (the hexagons add to about 40 million metric tons; the state table's national total is 39.5 million).
- `p03`, `p06`, `dp`, `dp_lo`, `dp_hi`, `signal`: modeled yearly chance of damage at relative density 0.3 and 0.6 for the plots in and near each hexagon, their difference (stored as a fraction; multiply by 100 for percentage points), and its 95% range from 200 draws of the region-specific (East or West) occurrence model. This is a model contrast, not the raw counts used for the state maps. The area-weighted ratio across hexagons is 1.10, matching the national 1.09 in the study.
- `lev_region`, `lev_opt`, `lev_diff`, `lev_diff_lo`, `lev_diff_hi`: region (from the level II ecoregion; hexagons without one take the nearest hexagon's region), the regional leveling point, and mean relative density minus it. All forest by the density map, so it is not the same quantity as the 60 km view of unharvested plots.
- `donors` and `ring`: number of plots behind the estimate and how many hexagon rings were searched (0 means the hexagon's own plots; 2 to 4 are drawn faded). `forest_ha_pixels` under 1,870 hectares (5% forest) are drawn very faint.
- Ranges include model-coefficient and density-level uncertainty. They do not include sampling of the donor plots.
- `crsf-logo.png`: CRSF full color logo (2018). `index_PREV_20261203.html` is the page before this change.

Source job: firebreather `crowded_hex12_20261203` (builds on `rd_maps12_lu_20261115`). Draft study, not peer reviewed.

Notes from review (December 3, 2026): `forest_ha` is area-weighted from the density map and can exceed the hexagon's pixel-based area in some hexagons (use `forest_ha_pixels` for a strict cap); hexagon sums differ from state-table totals (hexagons 245 vs 254.6 million hectares; carbon transfer differs by more than 15% in nine states) because the two come from different models; 2,458 hexagons have fewer than five plots; `tr` can be slightly negative in 18 hexagons (net transfer).

## 12 km relative density layer updated to the adopted 10 m map (December 3, 2026)

`dash_hex12.csv` and `dash_hex12.json`: for the 19,872 hexagons shared with the adopted 2024 10 m relative density map, `rd`, `rd_lo`, `rd_hi` and the leveling-point difference (`lev_diff`, `lev_diff_lo`, `lev_diff_hi`; `lev` columns in the JSON) now come from that map. The interval is the Fay-Herriot estimate plus or minus 1.96 standard errors. On average the new values are 0.024 relative density higher than the earlier layer (correlation 0.98 between the two). The yearly damage chance (`p`) and carbon transfer (`tr`) columns come from the damage model and were not recomputed, so the damage and carbon map views still reflect the earlier relative density input. 303 hexagons not in the adopted map keep their earlier values. No plot coordinates or plot counts are included.
