# Plan: SELENIX operations + resources

Goal: rank candidate landing sites on safety and operations together with resource value, keeping
SELENIX's rules: traceable evidence for every number, stated uncertainty, no hidden winner.

Status: plan only. Nothing below is built yet.

## 1. The combined design

**Site suitability = operational gates + resource value, with the resource layer chosen by region.**

| Layer | Near-side mare / mid-latitudes | South pole |
|---|---|---|
| Safety gate | Slope from SLDEM2015 (about 60 m) | Slope from LOLA polar DEMs (40 m) |
| Operations gate | Landing in local morning; mission fits inside the lunar day; Earth in view | Existing Sun/Earth visibility engine (unchanged) |
| Resource value | TiO₂ (LROC WAC) → ilmenite estimate with uncertainty | Ice indicators: distance to permanent shadow, neutron hydrogen |
| Resource data scale | 400 m/pixel | 60 m (shadow); about 45–150 km (hydrogen) |

Every new data source enters through the existing adapter interface (`describe()`, `coverage()`,
`query()`), so the classifier, evidence drawer, proof objects and validation panel carry over.

## 2. Data products: verified status

| Product | What it gives | Coverage / resolution | Access from this environment |
|---|---|---|---|
| LROC WAC TiO₂ (Sato et al. 2017, Icarus 296) | TiO₂ wt% from the 321/415 nm ratio, calibrated on Apollo and Luna soils | 70°N–70°S, 400 m/pixel; below about 2 wt% is clipped to 1 wt% (an unclipped ratio product exists) | **Blocked**: the LROC PDS hosts are not allowed in this environment's network settings; they need adding (see §8) |
| SLDEM2015 (LOLA + Kaguya TC) | Elevation, plus published slope/azimuth products | ±60°, 512 ppd (about 60 m), vertical accuracy about 3–4 m | Reachable (imbrium.mit.edu) |
| LOLA polar DEMs (already used) | Polar elevation and slope | 75°S–90°S, 40–120 m | Already downloaded |
| PGDA permanent-shadow maps (LPSR, product 69) | Where the Sun never shines | 85°S, 60 m | Reachable (same source as the current benchmark) |
| Lunar Prospector gamma-ray Ti, neutron hydrogen (PDS Geosciences) | Coarse titanium; polar hydrogen | Global, about 45–150 km | Reachable; product files to confirm |
| LRO LEND hydrogen | Higher-resolution polar hydrogen | Polar | **Not found** at the expected PDS path; locate or drop |
| Apollo / Luna soil chemistry and mineralogy | Ground truth for TiO₂ and ilmenite | Point samples | Published tables (Lunar Sourcebook, sample compendia) |

Caveat from the WAC product page: anomalous high values occur at high latitudes. We sample only
mid-latitude mare with it and flag sites near the edge of its coverage.

## 3. Sites to add (mid-latitude)

| Site | Why | Coordinates |
|---|---|---|
| Gruithuisen Gamma (Blue Ghost 3 / Lunar-VISE) | CLPS target; non-mare contrast | 36.45715°N, 319.20398°E (USGS, verified) |
| Reiner Gamma (IM-3 / Lunar Vertex) | CLPS target on mare | To verify against an LROC or NASA source |
| Mare Crisium, Blue Ghost 1 landing site | Flown CLPS site on mare | To verify |
| Apollo 11 (Mare Tranquillitatis) | High-Ti mare; sample ground truth | From the NASA landing-site catalogue |
| Apollo 17 (Taurus–Littrow) | High-Ti mare; sample ground truth | From the NASA landing-site catalogue |
| Apollo 12 or 15 | Low-Ti mare contrast with samples | From the NASA landing-site catalogue |

Rule as before: no site is shown without a cited coordinate source.

## 4. The ilmenite estimate and its uncertainty

```
ilmenite_wt% = f_ilm × TiO₂_wt% / 0.527        (0.527 = TiO₂ mass fraction of FeTiO₃)
```

- `f_ilm` is the share of the titanium that sits in ilmenite rather than in glass, pyroxene and other
  phases. It is set as a range, not a single value, calibrated against Apollo and Luna soils with
  both bulk TiO₂ and modal ilmenite measured.
- The uncertainty combines (a) the TiO₂ map's calibration error against returned samples, from Sato
  et al. 2017, (b) the `f_ilm` range, and (c) the spread of TiO₂ within the landing ellipse. It is
  reported as a central value and a range, e.g. "ilmenite 9–14 wt% (TiO₂ 6.1 ± 1.2 wt%)".
- Below the map's detection limit (about 2 wt% TiO₂) the result is **"below detection"**, not a number.
- Quality classes: TiO₂ = measured (remote sensing); ilmenite = engineering-estimate.
- **Validation:** at the Apollo sites, mapped TiO₂ and estimated ilmenite must fall inside the
  measured soil ranges. This is a new validation check shown in the app.
- **Out of scope:** a measured ilmenite map (M³ or Kaguya spectral unmixing is research-level work)
  and helium-3 (it would only be a weak proxy; listed as future work).

## 5. Polar resource layer

- **Distance to the nearest permanently shadowed region** from the PGDA LPSR map, with that region's
  area. Labelled as an indicator of access to cold traps, not of ice.
- **Neutron hydrogen** (Lunar Prospector, plus LEND if found) as a regional value with its footprint
  stated (tens of km), so it is never read as a site-scale measurement.
- Titanium is still shown at the pole from Lunar Prospector, labelled low-resolution and
  near-uniform, so the absence of titanium value there is visible.

## 6. Ranking: gates, then transparent score

1. **Gates (pass / fail / review)** reuse the proof-object checker:
   - slope at the site and its 95th percentile within the landing ellipse, against a threshold
     (default 15° at the site and 10° for most of the ellipse, editable);
   - operations: the existing Sun and Earth requirements at the pole; landing within the local
     morning window and Earth in view at mid-latitudes.

   A site failing a gate is shown, but not ranked.
2. **Score** for sites that pass: normalised components (resource value, operational margin,
   safety margin) with **weights the user sets**, shown as sliders. Default weights are documented
   as user-assumption.
3. **Uncertainty carried into the rank:** resample each component within its range (Monte Carlo,
   for example 2,000 draws) and report rank stability, e.g. "ranked 1st in 82% of draws".
   Two sites whose ranges overlap are reported as tied, not ordered.
4. **Every rank opens its breakdown:** components, weights, ranges, data sources, gate proofs.

This deliberately departs from the V1 spec's "no weighted score" rule. The mitigations are: hard
gates are never traded off against the score; the weights are visible and editable; uncertainty is
shown as rank stability; and the comparison and trade-off views stay as they are.

## 7. Build phases

| Phase | Work | Done when |
|---|---|---|
| 0. Data access | Allow the LROC hosts (§8); download WAC TiO₂ tiles, SLDEM2015 windows around the new sites, LPSR maps, LP neutron hydrogen; record versions | Every product read programmatically, with its label checked |
| 1. Mid-latitude sites and terrain | Verify and add the 4–6 sites; horizon masks from SLDEM2015; slope adapter (site and ellipse statistics) | Masks plotted beside shaded relief; slope matches the published SLDEM slope product |
| 2. Titanium and ilmenite | TiO₂ adapter; ilmenite model with the `f_ilm` range; Apollo soil table; uncertainty propagation | New check: Apollo sites inside measured ranges |
| 3. Polar resource layer | Shadow-distance and hydrogen adapters for the existing polar sites | Values plotted on the polar map, footprints labelled |
| 4. Ranking engine | Gates through the proof checker; weighted score; Monte Carlo rank stability; ranking records added to the schemas | Regression tests: gates never overridden; ties reported; rank evidence complete |
| 5. Interface | "Rank sites" mode: global site map with TiO₂ layer, ranking table with stability bars, weight sliders, resource evidence templates; new demo story | Ranking story runs end to end; every number opens evidence |
| 6. Validation and docs | Update the validation panel, README, interface docs, deck and technical document | All checks pass and are shown |

Rough effort: about the size of the V0.2 iteration (several focused days). Phases 1–2 and 3 can run
in parallel after Phase 0.

**If time is short, cut in this order:** the hydrogen layer, then Monte Carlo (fall back to
conservative and optimistic bounds), then the Phase 5 extras. Never cut the gates, the uncertainty
ranges or the Apollo check.

## 8. Needs from the team

1. **Network access:** allow the LROC PDS hosts (e.g. `pds.lroc.im-ldi.com`, `data.lroc.im-ldi.com`)
   and the ODE host (`ode.rsl.wustl.edu`) in the environment, so the WAC TiO₂ map can be downloaded.
2. **Site list:** confirm or change the mid-latitude sites in §3.
3. **Defaults:** slope thresholds and the default weights (resource vs operations vs safety).
4. **Story:** confirm "Rank sites" becomes a second demo alongside the slip story.

## Sources

- WAC TiO₂: [ODE product description](https://ode.rsl.wustl.edu/moon/pagehelp/Content/Missions_Instruments/LRO/LROC/SDR/SDWTIO.htm), [LROC viewer](https://data.lroc.im-ldi.com/lroc/view_rdr/WAC_TIO2), [README](https://pds.lroc.im-ldi.com/data/LRO-L-LROC-5-RDR-V1.0/LROLRC_2001/DATA/SDP/WAC_TIO2/WAC_TIO2_README.TXT); Sato et al. (2017), Icarus 296, 216–238.
- SLDEM2015: [PGDA product 54](https://pgda.gsfc.nasa.gov/products/54), [slope product 67](https://pgda.gsfc.nasa.gov/products/67), [MIT data](https://imbrium.mit.edu/BROWSE/SLDEM2015/TILES), [USGS](https://astrogeology.usgs.gov/search/map/moon_lro_lola_selene_kaguya_tc_dem_merge_60n60s_59m).
- Lunar Prospector: [PDS Geosciences special products](https://pds-geosciences.wustl.edu/missions/lunarp/reduced_special.html), [Fe and Ti from LP gamma-ray spectra](https://www.osti.gov/biblio/975127).
- Polar shadow: [PGDA product 69](https://pgda.gsfc.nasa.gov/products/69), [Barker et al., south-pole LOLA](https://iopscience.iop.org/article/10.3847/PSJ/abf3c5).
- Gruithuisen site: [USGS Lunar-VISE landing site](https://www.usgs.gov/publications/lunar-vise-landing-site-selection-and-characterization-mons-gruithuisen-gamma); CLPS overview: [NASA CLPS deliveries](https://science.nasa.gov/lunar-science/deliveries).
