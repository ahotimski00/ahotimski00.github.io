---
layout: home
author_profile: true
title: "Al Hotimski"
excerpt: "Geospatial Data Scientist"
redirect_from:
  - /about/
---
Geospatial Data Scientist at The Conservation Fund. I build maps, data pipelines and web apps from parcel records, lidar, satellite imagery and public filings. MS in Remote Sensing and Geospatial Sciences from Boston University.

Outside of work I enjoy painting with watercolors, reading, and teaching friends to play pickleball.

{% include hero-slides.html %}


---

## What I Do

<div class="feature__wrapper">

<div class="feature__item">
    <div class="archive__item">
      <div class="archive__item-body">
        <h2 class="archive__item-title">Geospatial Data Engineering</h2>
        <div class="archive__item-excerpt">
          <p>Python ETL pipelines that run unattended across hundreds of counties, with parallel processing, checkpoint and resume, retry queues, and QA checks before release. Entity resolution and fuzzy matching, SQL and relational databases, cloud-native formats (COG, STAC, GeoParquet), and tested code with pytest and GitHub Actions CI.</p>
        </div>
      </div>
    </div>
  </div>

<div class="feature__item">
    <div class="archive__item">
      <div class="archive__item-body">
        <h2 class="archive__item-title">Remote Sensing &amp; ML</h2>
        <div class="archive__item-excerpt">
          <p>Land cover classification and change detection with Landsat, Google Earth Engine, Random Forest, and CCDC time-series analysis, checked with design-based accuracy assessment. Zonal statistics and fractional raster coverage with rasterio and exactextract; scikit-learn for supervised classification.</p>
        </div>
      </div>
    </div>
  </div>

<div class="feature__item">
    <div class="archive__item">
      <div class="archive__item-body">
        <h2 class="archive__item-title">ArcGIS Solutions</h2>
        <div class="archive__item-excerpt">
          <p>ArcGIS Online hosted feature layers and web maps with Arcade pop-ups and charts, built for non-technical teams. ArcPy automation and Python toolboxes in ArcGIS Pro, ArcGIS REST services, geodatabase design, and Salesforce integration.</p>
        </div>
      </div>
    </div>
  </div>

</div>

---

## Projects

<div class="project-grid" markdown="1">

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/projects/#farm-parcel" tabindex="-1" aria-hidden="true"><img src="/assets/img/thumbs/farm_parcel.svg" alt="" loading="lazy"></a></div>
<div class="project-row__body" markdown="1">

### [Screening 1.4 million parcels for USDA farmland easements](/projects/#farm-parcel)

Across 482 counties in 5 states, my ArcGIS Pro Python pipeline screened 1,462,204 parcels of 20-300 acres against live USDA SSURGO soils and NLCD land-cover services. I published the 425,956 suitable parcels as a ready-to-use ArcGIS Online layer, with Arcade pop-ups and charts in a web map. Staff no longer run the analysis themselves. Each county runs unattended in its own process, with retries, a checkpoint to resume from and QA checks before release.

**Site selection went from up to 25 hours by hand to about 10 minutes. That saves an estimated 300 staff hours a year.**

`Python` `ArcPy` `ArcGIS Online` `Arcade` `SSURGO` `NLCD`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/tools/#cogsieve" tabindex="-1" aria-hidden="true"><img src="/assets/img/thumbs/cogsieve.svg" alt="" loading="lazy"></a></div>
<div class="project-row__body" markdown="1">

### [cogsieve](/tools/#cogsieve)

This library finds which parcels are mostly forested, buildable or high-risk without downloading whole raster scenes. It reads only the pixels it needs from rasters stored in the cloud and measures each parcel's exact coverage. A county's parcels can go through several screens in seconds. The demos run on public data for solar siting, tree equity and wildfire risk.

**Open source (MIT) and 30x faster than rasterstats, the usual pure-Python tool, in my benchmark.** [Live demo](https://ahotimski00.github.io/cogsieve/) · [GitHub](https://github.com/ahotimski00/cogsieve)

`Python` `rasterio` `geopandas` `exactextract` `COG` `MapLibre GL`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/projects/#ai-assisted-gis" tabindex="-1" aria-hidden="true"><img src="/assets/img/thumbs/agentic_gis.jpg" alt="" loading="lazy"></a></div>
<div class="project-row__body" markdown="1">

### [Agentic GIS pipeline](/projects/#ai-assisted-gis)

Map and analysis tickets at The Conservation Fund come in as natural-language requests to an agentic GIS pipeline I built. The orchestrator, a Claude-based agent, breaks each one into steps and pulls data from ArcGIS Online and the web. It produces branded maps, analyses and web maps from templates. For Salesforce data it writes a script that moves the records where they're needed, so the model never reads them. A deterministic Python tool layer I wrote does the spatial work, so the outputs are consistent and checkable. Non-coding GIS staff can use it too.

**Large analyses now take about 10 hours of my time instead of 60, and quick map requests about 5 minutes instead of an hour (my estimates).**

`Python` `ArcPy` `ArcGIS Online` `Claude Code` `Salesforce`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/projects/#restoration-sites" tabindex="-1" aria-hidden="true"><img src="/assets/img/restoration_site_explorer.webp" alt="" loading="lazy"></a><a class="live-badge" href="https://ahotimski00.github.io/restoration-site-explorer/" aria-label="Open the live Restoration Site Explorer">Live app <span aria-hidden="true">↗</span></a></div>
<div class="project-row__body" markdown="1">

### [Restoration Site Explorer](/projects/#restoration-sites)

On this interactive ArcGIS map, 7,247 candidate ecological restoration sites in New Jersey are scored from 2024 NLCD land cover and tagged with PAD-US protection status. A Python pipeline grids the state into H3 hexagons and uses cogsieve to measure each one's exact land cover. The React and TypeScript app has filters, charts that update with them and a plain-English explanation for every site.

**Open source (MIT). A test checks that the map and the charts always select the same sites.** [Live demo](https://ahotimski00.github.io/restoration-site-explorer/) · [GitHub](https://github.com/ahotimski00/restoration-site-explorer)

`React` `TypeScript` `ArcGIS Maps SDK for JavaScript` `Chart.js` `Python` `H3` `cogsieve`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/projects/#trail-extractor" tabindex="-1" aria-hidden="true"><img src="/assets/img/trail_extractor.png" alt="" loading="lazy"></a><a class="live-badge" href="https://ahotimski00.github.io/trail-extractor/" aria-label="Open the live Trail Extractor">Live app <span aria-hidden="true">↗</span></a></div>
<div class="project-row__body" markdown="1">

### [Trail Extractor](/projects/#trail-extractor)

Land trust and conservation staff planning trail access can use this web map to find every OpenStreetMap trail inside a property boundary. It takes a drawn area, a zipped shapefile or GeoJSON and queries the Overpass API. It then clips the trails to the exact boundary and maps them with filters and length charts. Downloads come as GeoJSON, a shapefile or KML, and uploaded files never leave the browser.

**Open source (MIT), with 105 tests. On the Acadia National Park boundary it finds 766 trail segments, 187 miles and 159 named trails.** [Live demo](https://ahotimski00.github.io/trail-extractor/) · [GitHub](https://github.com/ahotimski00/trail-extractor)

`React` `TypeScript` `ArcGIS Maps SDK for JavaScript` `OpenStreetMap` `Overpass API` `Turf`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/projects/#conservation-network" tabindex="-1" aria-hidden="true"><img src="/assets/img/conservation_network_overview.webp" alt="" loading="lazy"></a><a class="live-badge" href="https://ahotimski00.github.io/conservation-network-map/" aria-label="Open the live Conservation Network Map">Live app <span aria-hidden="true">↗</span></a></div>
<div class="project-row__body" markdown="1">

### [Conservation Network Map: Maine](/projects/#conservation-network)

How do Maine's conservation organizations connect to each other, to funders and to governments? My interactive map answers that using only public records. A Python pipeline reads single filings out of multi-gigabyte IRS archives with HTTP range requests. It matches organization names that carry no tax ID against the IRS master file. The TypeScript web app links a sigma.js network to a MapLibre parcel map, with a d3 Sankey of federal money and keyboard-accessible tables. Claude can query it through eight read-only tools on DuckDB or BigQuery. In its first full evaluation, run on DuckDB, it scored 40.5 out of 42. Organizations only, no person names.

**Open source (MIT). 473 organizations and public bodies, 1,099 sourced links and 12,851 conserved parcels, with 97.4% name-matching precision, checked against tax IDs that grant filers reported.** [Live demo](https://ahotimski00.github.io/conservation-network-map/) · [GitHub](https://github.com/ahotimski00/conservation-network-map)

`TypeScript` `MapLibre` `sigma.js` `D3` `Python` `Entity Resolution` `DuckDB` `BigQuery` `MCP`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/projects/#canopy-height" tabindex="-1" aria-hidden="true"><img src="/assets/img/thumbs/chm_3dep.jpg" alt="" loading="lazy"></a><a class="live-badge" href="https://ahotimski00.github.io/chm-3dep/" aria-label="Open the live chm-3dep canopy height map">Live map <span aria-hidden="true">↗</span></a></div>
<div class="project-row__body" markdown="1">

### [chm-3dep: canopy height from USGS 3DEP lidar](/projects/#canopy-height)

Give this Python command-line tool a boundary file and it returns a 1 m canopy height map and forest structure summary from free USGS 3DEP lidar and PDAL. It reads only the lidar under the boundary, measures every point's height above the ground beneath it and masks buildings. It writes Cloud-Optimized GeoTIFFs, per-hectare statistics, tree tops and crowns, and a change map between surveys. I ran it on 1,239 ha at the Smithsonian Conservation Biology Institute in Virginia and compared it with two global canopy height maps.

**Open source (MIT), with 47 tests. Meta's newest global map reads 9 m short in the tallest forest there, and ETH's reads 13 to 15 m too tall over fields and young stands.** [Live map](https://ahotimski00.github.io/chm-3dep/) · [GitHub](https://github.com/ahotimski00/chm-3dep)

`Python` `PDAL` `rasterio` `geopandas` `scikit-image` `STAC` `OpenLayers`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/projects/#bigger-apple" tabindex="-1" aria-hidden="true"><img src="/assets/img/bigger_apple_transit_vs_felt.webp" alt="" loading="lazy"></a></div>
<div class="project-row__body" markdown="1">

### [Bigger Apple](/projects/#bigger-apple)

How much farther does Manhattan feel from New Jersey than the train ride says? I fit a gravity model (PPML) to Census commuting flows between 2,510 tracts in New York City and Hudson County, with r5py transit times for every departure minute of the morning peak. It puts the commuting gap at each river, borough line and highway in "felt minutes". An interactive MapLibre map shows jobs within reach by walking, transit, ferry, car or felt minutes, and can stretch the city by travel time.

**Work in progress. The gap at the Hudson is worth about 42 felt minutes: a commute across it draws 26% of the commuters of an equally long trip on one side.** {% comment %}TODO(Al): add "Open source (MIT)", the GitHub link and a Live map link once the repo is public and the map is deployed.{% endcomment %}

`Python` `r5py` `pyfixest` `geopandas` `MapLibre` `Spatial Statistics`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/tools/#parcel-lineage" tabindex="-1" aria-hidden="true"><img src="/assets/img/thumbs/parcel_lineage.svg" alt="" loading="lazy"></a></div>
<div class="project-row__body" markdown="1">

### [parcel-lineage](/tools/#parcel-lineage)

This open-source library reconciles messy county parcel owner names into their true holdings and tracks ownership change between snapshots. It runs live against public ArcGIS parcel services.

**Open source (MIT), typed and tested. On real Adirondack data, it collapses 711 raw owner strings to surface the largest true timberland holders.** [GitHub](https://github.com/ahotimski00/parcel-lineage)

`Python` `rapidfuzz` `pandas` `ArcGIS REST` `Entity Resolution`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/projects/#land-ownership" tabindex="-1" aria-hidden="true"><img src="/assets/img/thumbs/land_ownership.svg" alt="" loading="lazy"></a></div>
<div class="project-row__body" markdown="1">

### [Land ownership and boundary change detection](/projects/#land-ownership)

This pipeline resolves LLC ownership structures in county parcel records and detects ownership and boundary changes between time-stamped snapshots using spatial overlay analysis and symmetric difference.

**93% reduction in manual QA review per state run, from about 2 analyst-weeks to under a day. A versioned record of ownership changes across the Southeast U.S.**

`Python` `SQL` `Data Harmonization` `Relational DB` `Spatial Overlay` `ReGrid`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/projects/#salesforce-sync" tabindex="-1" aria-hidden="true"><img src="/assets/img/thumbs/salesforce_sync.svg" alt="" loading="lazy"></a></div>
<div class="project-row__body" markdown="1">

### [Salesforce → ArcGIS Online sync](/projects/#salesforce-sync)

A scheduled one-way sync I built in-house updates our project layers in ArcGIS Online from project records in Salesforce. It only reads from Salesforce, can't delete map features and sends proposed matches to a person for review.

**Moving to production.**

`Salesforce` `ArcGIS Online` `Data sync` `Testing`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/projects/#habitat-credits" tabindex="-1" aria-hidden="true"><img src="/assets/img/thumbs/habitat_credits.svg" alt="" loading="lazy"></a></div>
<div class="project-row__body" markdown="1">

### [Habitat mitigation credit estimator](/projects/#habitat-credits)

Conservation Fund staff use this ArcGIS Pro Python toolbox to estimate the mitigation credits a potential project could generate. It classifies every acre of the property into a crediting type: habitat interior takes priority, followed by edge zones and then distance from habitat. It also fixes gaps and overlaps between the parcel and PAD-US boundaries.

**It saves an estimated 108 staff hours a year.**

`ArcGIS Pro` `Geoprocessing`
</div>
</div>

<div class="project-row" markdown="1">
<div class="project-row__thumb" markdown="0"><a href="/projects/#fire-hazard" tabindex="-1" aria-hidden="true"><img src="/assets/img/thumbs/fire_hazard.jpg" alt="" loading="lazy"></a></div>
<div class="project-row__body" markdown="1">

### [Urban growth in LA County's Very High Fire Hazard Severity Zones](/projects/#fire-hazard)

In California, a Very High Fire Hazard Severity Zone designation triggers stricter wildfire building codes. The map decides which new homes are built to that standard. Development expanded into LA County's Very High zones during the years the maps went unrevised, much of it before the designation applied. Across 17 years of Landsat (2007-2024), the classification maps ~16,600 ha of it; a full Olofsson accuracy assessment corrects that to ~5,700 ha.

`GEE` `Random Forest` `Landsat` `Accuracy Assessment`
</div>
</div>

---

</div>

---

## How I use AI in production work

- The LLM plans and orchestrates. A deterministic, tested tool layer does the spatial work, so the same inputs always give the same outputs.
- Scheduled production pipelines run without an LLM in the loop.
- Systems of record such as Salesforce are read-only to my tools, and their records and credentials never enter the model's context.
- Tools ship with tests and a release script, and usage logs hide secrets.
- A person reviews proposed matches and drafts before they're used.
- I use Claude Code to write and test code.

More in the [agentic GIS pipeline case study](/projects/#ai-assisted-gis).

---

## Skills

| Domain | Tools |
| --- | --- |
| ArcGIS | ArcGIS Pro, ArcPy, Python toolboxes (.pyt), ModelBuilder, ArcGIS Online, ArcGIS Enterprise, hosted feature layers, web maps, Arcade, ArcGIS REST services, Survey123, file geodatabases, geodatabase design |
| Languages | Python, SQL, R, JavaScript, Bash |
| Python geospatial | geopandas, shapely, rasterio, GDAL, exactextract, pyarrow, pystac-client, contextily, pydeck |
| Python data | pandas, NumPy, scikit-learn, rapidfuzz, requests, Typer, matplotlib, Streamlit |
| Remote sensing | Google Earth Engine, Landsat 5 and 8, land cover classification, change detection, CCDC time series, Random Forest, accuracy assessment (Olofsson et al.), zonal statistics |
| Data engineering | ETL pipelines, parallel processing, checkpoint and resume, retry queues, QA/QC, relational databases, data harmonization, entity resolution, fuzzy matching, record linkage |
| Cloud-native geospatial | Cloud-Optimized GeoTIFF (COG), STAC, Microsoft Planetary Computer, GeoParquet, GeoJSON |
| Integration and AI | Salesforce integration, Claude Code, MCP (Model Context Protocol) servers, AI guardrails for non-technical users |
| Testing and DevOps | pytest, GitHub Actions CI, mypy, ruff, Git, GitHub, release scripts |
| Data sources | Regrid, USDA SSURGO, Web Soil Survey, NLCD, USGS LCMAP, USGS 3DEP, MTBS, CAL FIRE FHSZ |
| Other GIS | QGIS |
| Visualization | ArcGIS Online, Power BI, matplotlib, Streamlit, map production |
| Professional | Requirements gathering, technical writing, staff training and onboarding |
| Training | Esri: Managing Geospatial Data in ArcGIS (instructor-led), Introduction to Data Engineering. AWS Certified Cloud Practitioner (in progress) |

---

## Get in touch

[Connect on LinkedIn](https://www.linkedin.com/in/al-hotimski/){: .btn .btn--primary}
