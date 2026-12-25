---
layout: single
title: "Projects"
permalink: /projects/
author_profile: true
toc: true
toc_sticky: true
toc_label: "Projects"
toc_icon: "map"
classes: toc-left projects-page
---

## Screening 1.4 million parcels for USDA farmland easements
{: #farm-parcel data-toc="Farmland screening"}

**Staff no longer run easement suitability analysis themselves: my ArcGIS Pro Python pipeline screens farm parcels across 482 counties in 5 states and publishes the results as a ready-to-use ArcGIS Online layer.** Site selection went from up to 25 hours by hand to about 10 minutes.

`Python (ArcPy)` `ArcGIS Pro` `ArcGIS Online` `Arcade` `ArcGIS REST services` `Regrid` `USDA SSURGO` `NLCD`
{: .project-tags}

Source code is internal to The Conservation Fund. The design is described below, and I can walk through the code on request.
{: .project-status}

<figure>
  <img src="/assets/img/thumbs/farm_parcel.svg" alt="Diagram: Regrid parcels, USDA SSURGO soils and NLCD land cover go through a soils screen and a land cover screen. Of 1,462,204 parcels screened, 425,956 are suitable, and they become a ready-to-use layer in ArcGIS Online.">
  <figcaption>Parcels, soils and land cover go in, and the parcels that pass both screens become an ArcGIS Online layer.</figcaption>
</figure>

**Outcomes:**
- **1,462,204 parcels** of 20-300 acres screened across **482 counties in 5 states**, with **425,956** found suitable
- **Site selection takes about 10 minutes instead of up to 25 hours by hand**, saving an estimated 300 staff hours a year
- QA caught a land-cover service defaulting to an older NLCD year before release

<details class="deep-dive" markdown="1">
<summary>How it's built</summary>

**Problem:** Screening farm parcels for USDA's Agricultural Conservation Easement Program means checking each parcel's soils and land cover against program thresholds. Staff checked potential project parcels by hand in Web Soil Survey, and this site selection process could take up to 25 hours.

**What I Built:**

A Python pipeline in ArcGIS Pro that reads live USDA SSURGO soils and NLCD land-cover services and runs every county unattended.

<figure class="process-diagram">
{% include diagrams/farmland-screening.svg %}
<figcaption>Process diagram of the screening pipeline.</figcaption>
</figure>

*1. Parcels*: Regrid parcels, kept to 20-300 acres.

*2. Per-county screens*: SSURGO gives each parcel's share of prime farmland and farmland of statewide importance. NLCD gives its share of agricultural land cover such as pasture, crops and grassland.

*3. Unattended runs*: each county runs in its own process with retries, and a checkpoint lets an interrupted run resume.

*4. QA before release*: checks run before anything is published. One caught a land-cover service that was defaulting to an older NLCD year.

*5. Publishing*: a ready-to-use data layer in ArcGIS Online, shown in a web map with Arcade pop-ups and charts.

**Limits:** Passing the screen doesn't make a parcel eligible. Landowner interest and the program's own ranking decide that, and neither is part of the screen. SSURGO soils are mapped at about 1:24,000, so small parcels inherit coarse soil polygons. NLCD's 30 m pixels mix cover types at parcel edges, and Regrid parcel boundaries and their dates vary by county.

{% comment %}TODO(Al): add next steps for the farmland screen.{% endcomment %}

</details>


## Agentic GIS pipeline
{: #ai-assisted-gis data-toc="Agentic GIS pipeline"}

**The agentic GIS pipeline I built at The Conservation Fund pairs an LLM orchestrator with a deterministic geospatial tool layer, connected to our systems of record.** By my estimates, active time per request dropped from about 60 hours to 10 for large analyses, 10 to 2 for mid-size ones and 1 hour to 5 minutes for quick requests. GIS staff who don't code can use it as well.

**Status:** Rolling out to staff. **Time saved:** about 20 to 60 hours of my own time a month over the last 3 months (estimated).
{: .project-status}

`Python` `ArcPy` `ArcGIS Online` `Salesforce` `Claude Code`
{: .project-tags}

<figure class="demo-video" markdown="0">
  <video width="1920" height="1080" poster="/assets/video/agentic_gis_yellowstone_demo_poster.jpg" controls muted playsinline preload="metadata" aria-label="Captioned replay of a Claude Code session, no sound: a staff member asks for the acreage and a map of Yellowstone National Park, Claude asks eight questions with suggested answers, sets up the project, calculates acres by state from NPS and Census boundaries, fixes three map drafts, checks the saved map, and shows the finished map at 2,219,791 acres">
    <source src="/assets/video/agentic_gis_yellowstone_demo.mp4" type="video/mp4">
    <a href="/assets/video/agentic_gis_yellowstone_demo.mp4">Download the replay video</a>
  </video>
  <figcaption>Captioned replay of a test run, 1 minute 50 seconds: mapping Yellowstone National Park took 23 minutes from request to finished map, with 3 minutes of staff time.</figcaption>
</figure>

**How it works:** Map and analysis tickets come in as natural-language requests. The orchestrator, a Claude-based agent, breaks each request into steps and pulls data through tool integrations with ArcGIS Online and the web. It produces branded maps, analyses and web maps from the organization's templates. Requests range from a simple map to a layered, multi-step analysis that ends in a map. The agent handles the planning, and a deterministic Python and ArcPy tool layer I wrote does the spatial work. The same inputs always give the same outputs, so every draft is consistent and can be checked.

**Guardrails:** Systems of record such as Salesforce are read-only to the pipeline. It has read and write access to ArcGIS Online, where it publishes layers and web maps. For Salesforce data, the agent writes a script that reads the records and loads them where they're needed, so record contents never enter the model's context. Credentials never enter it either, and the logs hide secrets. Every project starts from the organization's templates, and an analyst reviews each draft before it's used. The tool layer has tests, a release script and usage logging.

**Rollout:** I'm the only coder on my GIS team, and I'm leading the team's adoption of AI tools. I've demoed the pipeline to 2 teams and written an onboarding guide for staff.

{% comment %}TODO(Al): once the usage logs have data, add requests completed, the hours they would have taken by hand, and adoption (scheduled for 2027) here and on the home card.{% endcomment %}

<figure class="process-diagram">
{% include diagrams/ai-assisted-gis.svg %}
<figcaption>A person makes the request and a person reviews the draft.</figcaption>
</figure>


## Restoration Site Explorer
{: #restoration-sites data-toc="Restoration Site Explorer"}

**This interactive ArcGIS map scores 7,247 candidate ecological restoration sites in New Jersey from 2024 NLCD land cover and tags each with its PAD-US protection status.** Each site is a hexagon of about 74 ha where converted land sits next to forest or wetland. The filters, map and charts update together, and every site comes with a plain-English summary of why it was flagged.

[Live demo](https://ahotimski00.github.io/restoration-site-explorer/){: .project-btn .project-btn--main} [Code (MIT)](https://github.com/ahotimski00/restoration-site-explorer){: .project-btn}
{: .project-links}

`React` `TypeScript` `ArcGIS Maps SDK for JavaScript` `Chart.js` `Python` `H3` `cogsieve`
{: .project-tags}

<figure class="demo-video" markdown="0">
  <video width="1920" height="1080" poster="/assets/video/restoration_site_explorer_demo_poster.jpg" controls muted playsinline preload="metadata" aria-label="Screen recording of Restoration Site Explorer, no sound or captions: filtering by land type and protection status, raising the minimum score, the summary charts, picking a top site and reading why it was flagged, and the Ask the assistant panel">
    <source src="/assets/video/restoration_site_explorer_demo.mp4" type="video/mp4">
    <a href="/assets/video/restoration_site_explorer_demo.mp4">Download the walkthrough video</a>
  </video>
  <figcaption>Captioned walkthrough, 61 seconds: the score legend, filters, charts, a top site and why it was flagged, and the assistant panel.</figcaption>
</figure>

**What's in it:**
- **7,247 candidate sites** out of 27,389 H3 hexagons covering the state, each colored by a 0-100 restoration opportunity score
- Filters for score, minimum converted area, PAD-US GAP protection status and main converted land type
- A details panel with each site's land cover breakdown, protection status and a short "why this site" summary built from its attributes

<details class="deep-dive" markdown="1">
<summary>How it's built</summary>

**Sources:** USGS Annual NLCD 2024 land cover (30 m Cloud-Optimized GeoTIFF), PAD-US 4.1 for New Jersey and the 2024 Census boundary files, all public.

**The pipeline:** Python grids New Jersey into H3 resolution-8 hexagons, with areas computed in an equal-area projection (EPSG:5070). It reads the state's piece of the national NLCD raster from the cloud in one windowed read, about 15 seconds, instead of one request per hexagon. [cogsieve](/tools/#cogsieve) then gives each hexagon its exact share of every land cover class, counting partial pixels by area.

**Scoring:** A hexagon becomes a site if it passes three tests. At least 25% of it is converted land (cropland, pasture, barren ground or developed open space). No more than 40% is developed. Forest or wetland covers at least 15% of it or 25% of its six neighbors. The score weights the converted share (0.45), the forest and wetland share of the neighbors (0.40) and the wetland share of the hexagon and its neighbors (0.15). It is rescaled to 0-100. More land to restore, a better connection to existing habitat and signs of wet soils all raise it.

**The web app:** Vite, React and strict TypeScript, served as static files with no backend.

<figure>
  <a class="live-figure" href="https://ahotimski00.github.io/restoration-site-explorer/"><img src="/assets/img/restoration_site_explorer.webp" loading="lazy" alt="Open the live Restoration Site Explorer. Screenshot: New Jersey covered in green hexagons shaded by restoration opportunity score, with a sidebar of filters and a score legend"><span class="live-badge" aria-hidden="true">Live app ↗</span></a>
  <figcaption>All 7,247 sites with the filters open. Darker green means a higher score. Click the picture to open the live app.</figcaption>
</figure>

*1. Map and charts that agree*: the map filters with an SQL where clause on the client, and the charts filter with a TypeScript function. A test evaluates the generated SQL and checks that both pick the same sites across filter combinations.

*2. React owns the state*: the ArcGIS map view is created once and treated as a view of React state. Filters, highlights and zooms go down into the map, and clicks come back up as events. The 4.3 MB of site data downloads once and is shared by the map and the charts.

*3. Keyboard and screen reader access*: hexagons drawn on a canvas can't take keyboard focus, so a Top sites list is the keyboard path to selecting one. Each chart has a text description of its values, the filtered count is announced to screen readers, and zoom animation is skipped when reduced motion is set.

*4. A slot for an assistant*: a collapsed "Ask the assistant" panel sits on a typed interface. An assistant would see the current filters, the selected site and the visible sites. It could act only through typed actions (set filters, select a site) that the app checks and tests. Nothing is connected yet and no model is called.

**Limits:** The score reads land cover, which says nothing about land condition: "converted" land could have any soils or hydrology, and a farm may or may not be in use. Ownership, cost and feasibility aren't included, hexagons aren't project boundaries, and the weights are my judgment; I didn't fit them to restoration outcomes. GAP 4 protection includes farmland easements that block development but don't protect habitat.

</details>


## Trail Extractor
{: #trail-extractor data-toc="Trail Extractor"}

**This web map finds every OpenStreetMap trail inside an area, clips the trails to the exact boundary and exports them as GeoJSON, a shapefile or KML.** It's for land trust and conservation staff planning trail access and recreation on their properties. Everything runs in the browser with no backend, so an uploaded boundary never leaves the computer.

[Live demo](https://ahotimski00.github.io/trail-extractor/){: .project-btn .project-btn--main} [Code (MIT)](https://github.com/ahotimski00/trail-extractor){: .project-btn}
{: .project-links}

`React` `TypeScript` `ArcGIS Maps SDK for JavaScript` `Calcite` `Turf` `Chart.js` `shpjs` `proj4` `JSZip` `Vitest`
{: .project-tags}

<figure class="demo-video" markdown="0">
  <video width="1920" height="1080" poster="/assets/video/trail_extractor_demo_poster.jpg" controls muted playsinline preload="metadata" aria-label="Screen recording of Trail Extractor with captions: uploading the Acadia National Park boundary, the trail search sped up, the trail statistics, hiding bridleways with a filter, opening Beehive Trail from the named-trail list, and the download buttons">
    <source src="/assets/video/trail_extractor_demo.mp4" type="video/mp4">
    <a href="/assets/video/trail_extractor_demo.mp4">Download the walkthrough video</a>
  </video>
  <figcaption>Captioned walkthrough, 41 seconds: uploading a boundary, the search, the statistics, a filter, one trail's details and the downloads.</figcaption>
</figure>

**What's in it:**
- **Three ways to set the area:** draw a polygon or rectangle with a live area readout, upload a zipped shapefile (reprojected in the browser from its .prj), or upload GeoJSON. A file with several polygons can be used merged or one polygon at a time. Searches are capped at 2,500 km² (965 mi²).
- Paths, footways, bridleways, cycleways and steps from OpenStreetMap, with tracks as an option, each labeled with the hiking routes it belongs to
- A map styled by trail type with a popup for each trail (surface, access, difficulty, routes and a link to the OpenStreetMap record), and a stats panel with total length in miles or km, segment and named-trail counts, and charts of length by type and by surface
- Filters by trail type or named trails only. The map, the stats and the downloads all use the same filtered list.
- Downloads as GeoJSON, a zipped shapefile or KML, with the boundary if you want it. Each file carries the OpenStreetMap license.

<details class="deep-dive" markdown="1">
<summary>How it's built</summary>

**Sources:** Trail data from OpenStreetMap contributors (ODbL), queried live through the public Overpass API. The sample boundary is Acadia National Park from the National Park Service (public domain), saved in UTM zone 19N so the upload has to reproject it.

**Sample run:** On the Acadia boundary the app finds 766 trail segments, 187 miles of trail and 159 named trails across Mount Desert Island, Schoodic Peninsula and Isle au Haut. A segment is one OpenStreetMap way and one trail is often several, so the named-trail count merges ways that share a name.

**The web app:** everything runs in the browser. It's built with Vite, React 19 and strict TypeScript and has 105 Vitest tests. The geometry, query, upload and export code never imports React or the map SDK, so the tests run it in Node.

<figure>
  <a class="live-figure" href="https://ahotimski00.github.io/trail-extractor/"><img src="/assets/img/trail_extractor.png" loading="lazy" alt="Open the live Trail Extractor. Screenshot: trails on Mount Desert Island in Acadia National Park drawn in orange, blue and pink by trail type, next to a panel showing 187 miles of trail, 766 segments, 159 named trails and a bar chart of length by trail type"><span class="live-badge" aria-hidden="true">Live app ↗</span></a>
  <figcaption>The Acadia National Park boundary after a search, with trails styled by type next to the stats panel. Click the picture to open the live app.</figcaption>
</figure>

*1. A shapefile writer of its own*: the app writes the .shp, .shx and .dbf bytes itself. It writes trails the boundary cuts in two as multipart lines. UTF-8 attributes are capped at 254 bytes without splitting a character, and 10-character field names are made unique. Each zip also gets .prj and .cpg files and a README with the license and the full field names. Tests read the output back with shpjs.

*2. Clipping at the property line*: Overpass gets the boundary simplified to 200 vertices and grown outward by the simplification tolerance, so no trail near the edge is missed. The app then cuts each trail at the exact boundary and recomputes its length, so totals count only what's inside.

*3. A busy public server*: the Overpass API runs on volunteer servers and searches can take 30 to 60 seconds at peak times. The app sends one request at a time and makes up to three attempts, with waits of 2 and 4 seconds. It honors Retry-After and can be cancelled at any point, including between attempts. A newer search or a changed area cancels the old one, and a late result for a replaced area is dropped. The basemap has a fallback too: if the ArcGIS key is missing or rejected, the map switches to OpenStreetMap tiles and says so.

*4. One list behind the map, stats and downloads*: all app state lives in one React reducer. The filtered trail list is computed once and passed to the map, the charts and the download section, so a filter change updates all three at once. The ArcGIS map only draws that state and never keeps any of its own.

*5. More than color*: the trail colors come from the Okabe-Ito palette, checked for color vision deficiency, and each trail type also has its own dash pattern. Drawing needs a pointer, so keyboard users can set the area by uploading a file and reach each named trail through a list under the charts.

**Limits:** OpenStreetMap completeness varies. Some trails are missing, some mapped paths are informal or closed, and tags like surface and access are often blank. The results are a starting inventory to check on the ground. Lengths are computed on a sphere, within about half a percent of an ellipsoidal calculation. That's close enough for trail planning but not for survey work.

</details>


## Conservation Network Map: Maine
{: #conservation-network data-toc="Conservation Network Map"}

**Where do Maine's conservation organizations hold land, how big are they, and how do they connect to each other, to funders and to federal, state and tribal governments? My interactive map shows all of it.** Every link on the map is a public record, and every record links back to its source. It covers organizations and public bodies only. No person names are collected or shown.

[Live demo](https://ahotimski00.github.io/conservation-network-map/){: .project-btn .project-btn--main} [Code (MIT)](https://github.com/ahotimski00/conservation-network-map){: .project-btn}
{: .project-links}

`TypeScript` `Vite` `sigma.js` `graphology` `3d-force-graph (three.js)` `MapLibre GL JS` `d3-sankey` `Python` `httpx` `polars` `geopandas` `rapidfuzz` `networkx` `DuckDB` `BigQuery` `MCP` `pytest`
{: .project-tags}

<figure class="demo-video" markdown="0">
  <video width="1920" height="1080" poster="/assets/video/conservation_network_demo_poster.jpg" controls muted playsinline preload="metadata" aria-label="Screen recording of the Conservation Network Map with captions: selecting Maine Coast Heritage Trust so its partners and land light up, the network turning in 3D with funding moving along its links, the federal money Sankey for that organization, then back to all federal conservation money in Maine">
    <source src="/assets/video/conservation_network_demo.mp4" type="video/mp4">
    <a href="/assets/video/conservation_network_demo.mp4">Download the walkthrough video</a>
  </video>
  <figcaption>Captioned walkthrough, 22 seconds: selecting an organization, its funding links in 3D, and its federal money before returning to all of Maine.</figcaption>
</figure>

**What's in it (December 2026 build):**
- **473 organizations and public bodies**, with **3,969 evidence records** behind **1,099 collaboration links**
- **12,851 conserved parcels** from the state's Maine Conserved Lands layer
- **$581M in federal conservation awards** (FY2008 to FY2026) and **1,851 itemized grants** from IRS filings (tax years 2018 to 2025)

<details class="deep-dive" markdown="1">
<summary>How it's built</summary>

**Sources:** IRS Form 990 e-file XML and the IRS Business Master File, USAspending.gov awards and subawards, Maine Conserved Lands, PAD-US 4.1, and the Maine Land Trust Network and Land Trust Accreditation Commission directories. Every source is public.

**The web app:** Vite and TypeScript, with no backend.

*1. Linked network and map*: a force-directed sigma.js network sits beside a MapLibre parcel map. Clicking an organization lights up its partners in the graph and its land on the map, and the side panel lists every link with its source record. Node color is sector, node area is annual budget and line width is dollars or number of records. Discs are pushed apart so none overlap, and clicking a color in either legend shows only that kind of organization or land. A 3D view lays the same network out in depth for orbiting and zooming, and loads only when someone switches to it.

*2. Ego view and year slider*: the ego view puts one organization in the center with its direct partners on a ring. The year slider filters links and parcels by year, or steps through the years with Play.

*3. Federal money*: a d3 Sankey follows prime awards from agency to program to recipient to place of performance. It uses prime awards only, so subaward dollars are never counted twice. Selecting one organization narrows it to that organization's money for work in Maine: its own awards, subawards it received and subawards it passed on. The year slider steps through them one year at a time.

*4. Accessible tables*: every organization and every link is also in sortable, filterable tables that work from the keyboard, with CSV download. None of the data is locked inside a canvas. The page has a skip link and a screen-reader live region, and it follows the system dark mode and reduced-motion settings. It keeps the selection in the URL, so a view can be shared as a link.

**Reading IRS filings without downloading them:** The IRS publishes 990 XML only in monthly zips of 70 MB to 3.7 GB. The pipeline reads each zip's central directory once through HTTP range requests (asking the server for only part of a file), then fetches single filings. Pulling 1,869 returns costs a few hundred MB of index files plus small reads, instead of tens of gigabytes. It also handles Deflate64-compressed members and batches split across sibling archives.

**Entity resolution:** Federal awards and parcel records carry no EIN (the IRS tax ID), so the pipeline matches their names against the national IRS Business Master File. It normalizes names, pulls candidates from an inverted index by their rarest word, and scores them with rarity-weighted token overlap, rapidfuzz similarity and location agreement. Generic words count for little, so "Kennebunk Land Trust" never matches "Kittery Land Trust". Scores fall into auto-accept, review and reject bands, and only auto-accepted and hand-reviewed matches reach the map.

| Check | Precision at the auto-accept threshold |
|---|---|
| 1,902 Schedule I recipients whose EIN the filer reported (EIN hidden, matched by name and address) | 97.4% (84.6% coverage) |
| Same, matched with only a state hint, like parcel holders | 97.7% |
| Same, conservation organizations only | 98.2% |
| Hand-labeled sample of auto-accepted name-only matches (parcels, PAD-US, USAspending, directories) | 97 of 98 decided (99.0%) |
| Hand-labeled sample of review-band matches | 15 of 22 (68%), so that band stays off the map until reviewed |

Most of the remaining misses in the automatic check are filer mistakes, such as a transposed EIN on the return, or several IRS entities sharing one name.

**Data-sharing finding:** PAD-US 4.1, the national protected-areas inventory, records which shared dataset each of its records came from. In Maine the largest contributors are TNC Secured Areas (4,702 records), Maine Conserved Lands (4,404 records, from a 2021 snapshot) and the National Conservation Easement Database (2,707 records, some dating back to 2011). Comparing PAD-US with the current state layer shows:
- **498 parcels (about 174,500 acres) acquired since 2022** are in the state layer but likely not yet in PAD-US. 422 of them are held by nonprofits.
- **13 of 96 organizations** that hold land in the state layer aren't named as a holder anywhere in PAD-US (about 12,300 acres, from a name-level comparison).

The map outlines that newer land, and each organization's panel says whether its newer land is likely missing from the national inventory.

**Network analysis:** networkx computes degree, betweenness and Louvain clusters (with a fixed seed) on the collaboration links. A bridge score, betweenness times the number of other clusters among an organization's partners, picks out the organizations that tie clusters together. Coalition listings and dataset links are drawn but kept out of the metrics, so a directory doesn't show up as a hub.

**Limits:** Most partnerships never appear in a filing or dataset. 176 of 287 core Maine conservation organizations have no recorded link, and 120 of those file only a 990-N postcard with no financial data. The app labels them "no recorded link", which means no public record, not no relationship. An About panel gives each source's as-of date, the matching precision and the known gaps.

**Privacy:** The 990 parser reads an allow-list of XML elements and never touches officer, compensation or individual-grant sections. Grants to individuals are dropped, and holder names that look like a person's are never matched, stored or logged.

An MCP server (the standard way to give an AI assistant tools) gives Claude eight read-only tools over a DuckDB copy of the data: partners, shared funders, land holders in an area and federal money. Each tool runs fixed SQL and logs every query. On test questions with independently computed answers, Claude scored 40.5 of 42, and a targeted rerun after fixes scored 20 of 20.

One command loads the same data into BigQuery and runs 30 checks against DuckDB. All 30 pass in a test project, with polygon acres within about 0.2%, since BigQuery measures area on the sphere. The tools can also run on BigQuery as a read-only service account, capped at 1 GB per query, and 44 live tests pass.

**Optional text extraction:** A separate command sends listed public web pages to the Anthropic API and gets back partner organizations as structured output. It sits outside the default build and stays off unless someone supplies an API key. A link is kept only if its supporting quote appears word for word in the page. These links show on the map as "from text, unverified" until a person accepts or rejects each one.

</details>

<div class="carousel-wrapper">
  <button class="carousel-btn left" onclick="scrollCarousel('carousel3', -1)">&#10094;</button>
  <div class="carousel" id="carousel3">
    <figure>
      <img src="/assets/img/conservation_network_overview.webp" loading="lazy" alt="Conservation Network Map overview: a force-directed network of Maine conservation organizations colored by sector, beside a map of Maine with conserved parcels shaded by holder type, and a summary panel listing the most connected organizations and the bridges between clusters">
      <figcaption>The default view: the network on the left, conserved parcels on the map, and the most connected organizations and bridges in the summary panel.</figcaption>
    </figure>
    <figure>
      <img src="/assets/img/conservation_network_selected_org.webp" loading="lazy" alt="Maine Coast Heritage Trust selected: its partners are highlighted in the network with links drawn to each one, its parcels are outlined on the map, and the side panel shows its budget, mapped acres and a list of grants with links to the IRS Schedule I records">
      <figcaption>Selecting an organization highlights its partners and its land. Each link in the side panel cites its source record.</figcaption>
    </figure>
    <figure>
      <img src="/assets/img/conservation_network_3d.webp" loading="lazy" alt="The network in 3D view on a dark background with Maine Coast Heritage Trust selected: lines run from it to its partners, colored by sector, while the map beside it outlines the trust's parcels and the side panel lists its grants">
      <figcaption>The 3D view: the same network laid out in depth, here with Maine Coast Heritage Trust and its partners selected.</figcaption>
    </figure>
    <figure>
      <img src="/assets/img/conservation_network_federal_money.webp" loading="lazy" alt="Sankey diagram of federal conservation awards in Maine flowing from agencies such as NOAA, U.S. Fish and Wildlife Service and USDA Forest Service, through programs, to recipient organizations and place of performance">
      <figcaption>Federal money: prime awards from agency to program to recipient to place of performance.</figcaption>
    </figure>
    <figure>
      <img src="/assets/img/conservation_network_money_focus.webp" loading="lazy" alt="Sankey diagram focused on The Nature Conservancy: federal money for work in Maine flows from the U.S. Fish and Wildlife Service and NOAA through programs and one pass-through subaward to the Conservancy, then out as subawards to Forest Society of Maine, the Passamaquoddy Tribe, Atlantic Salmon Federation, Penobscot Nation, Maine Coast Heritage Trust and others">
      <figcaption>One organization's federal money for work in Maine: what The Nature Conservancy received, and the subawards it passed on to partners.</figcaption>
    </figure>
    <figure>
      <img src="/assets/img/conservation_network_data_sharing.webp" loading="lazy" alt="Data sharing panel listing the datasets that feed PAD-US in Maine with record counts and source years, next to a map where parcels conserved since 2022 and likely missing from PAD-US are outlined, and a list of the holders with the most such parcels">
      <figcaption>Data sharing: which datasets feed PAD-US in Maine, and the land conserved since 2022 that likely hasn't reached it yet.</figcaption>
    </figure>
  </div>
  <button class="carousel-btn right" onclick="scrollCarousel('carousel3', 1)">&#10095;</button>
</div>


## chm-3dep: canopy height from USGS 3DEP lidar
{: #canopy-height data-toc="chm-3dep canopy height"}

**From a boundary file and free USGS 3DEP lidar, my Python command-line tool chm-3dep makes a 1 m canopy height map and a forest structure summary.** I ran it on the Smithsonian Conservation Biology Institute (SCBI) in Front Royal, Virginia, and compared the result with the global canopy height maps from Meta and WRI and from ETH Zurich. At this site, Meta's newest map reads 9 m short in the tallest forest and ETH's reads 13 to 15 m too tall over fields and young stands.

[Live map](https://ahotimski00.github.io/chm-3dep/){: .project-btn .project-btn--main} [Code (MIT)](https://github.com/ahotimski00/chm-3dep){: .project-btn}
{: .project-links}

`Python` `PDAL` `rasterio` `geopandas` `scikit-image` `pystac` `OpenLayers` `pytest`
{: .project-tags}

<figure>
  <a class="live-figure" href="https://ahotimski00.github.io/chm-3dep/"><img src="/assets/img/chm_3dep_live_map.jpg" loading="lazy" alt="Open the live chm-3dep map. Screenshot: 1 m canopy heights in shades of green over aerial imagery of the Smithsonian Conservation Biology Institute, with the property outline, a stats panel showing 60% canopy cover and a readout of 36.3 m for the tree under the pointer"><span class="live-badge" aria-hidden="true">Live map ↗</span></a>
  <figcaption>The live map, zoomed in on SCBI's northern forest. Individual crowns show at 1 m, pale areas are fields and pasture, and hovering reads the height of any cell. Click the picture to open the live map.</figcaption>
</figure>

**Results at SCBI:**
- **1,239 ha** mapped from 73 million lidar points (5.9 per m²) in about 25 minutes on an 8-core laptop
- 60% canopy cover, counting 1 m cells taller than 2 m, and a 95th percentile height of 34.4 m
- About 95,000 tree tops with crown outlines, plus height and cover statistics for every hectare
- 38 ha of new canopy and 35 ha of canopy loss between the 2011 and 2020 surveys. New canopy is mostly old fields filling in, and loss follows clearings and forest edges.

**Checking the global maps:** I sampled 2,000 random 10 m blocks and compared each product with the 95th percentile of the lidar heights in the block. That is the fair scale for maps made from satellite imagery.
- Meta/WRI canopy height v2 reads 4.3 m short on average (r = 0.94). It's close where vegetation is under 5 m but 9.1 m short in stands 25 m and taller. Once crowns close, satellite imagery has little texture or shadow left to measure height from.
- ETH Global Canopy Height 2020 reads 8.5 m too tall on average, and 13 to 15 m too tall over fields and young stands. It is close to the lidar in stands 25 m and taller. Its 10 m pixels, trained on 25 m footprints from NASA's GEDI space lidar, spread forest height into open ground nearby.

<details class="deep-dive" markdown="1">
<summary>How it's built</summary>

**Sources:** USGS 3DEP lidar from 2020 and 2011 (public domain), the SCBI outline from PAD-US, FEMA's USA Structures building footprints, and the Meta/WRI and ETH canopy height maps (CC BY 4.0).

**The web map:** a static OpenLayers page that reads the canopy height and change Cloud-Optimized GeoTIFFs directly, with no tile server. `chm stac` also writes a STAC catalog describing every output file, with flight dates and projection.

*1. Download only what's under the boundary*: 3DEP point clouds sit on AWS as Entwine Point Tiles, an octree of small compressed files. chm-3dep copies only the nodes under the boundary. The octree index lists every node's point count, so the tool knows the download size before any points move and stops above 2 GB unless told otherwise. The SCBI download was 1.0 GB.

*2. Height above the ground under each point*: instead of subtracting a ground raster from a surface raster, PDAL measures each point's height above a triangle mesh of nearby ground points. On slopes, that avoids the error from a cell's tallest point sitting uphill of where its ground value was taken. Tiles overlap by 20 m, so the mesh sees ground on both sides of every seam.

*3. Filling pits without rounding off gaps*: a cell reads too low when the laser slips between branches. A cell more than 2 m below all but two of its eight neighbors takes their median (6% of cells at SCBI). Requiring nearly all the neighbors to be taller keeps the corners of real canopy gaps, which a plain median filter would round off.

*4. Buildings aren't trees*: this survey doesn't classify buildings, so they're set to 0 m using FEMA's footprints. The NEON research tower at SCBI needed its own mask, after it showed up as a 52 m tree.

*5. Tests on real points*: 47 tests run in about 15 seconds. Two of them build a 200 m square of real 3DEP points stored in the repo, once as a single tile and once split into four. This checks that tile seams don't show.

**Limits:** The 2020 survey was flown in winter with the leaves off, so more pulses reach the ground and canopy cover reads low. Meta's maps show 70 to 71% cover against the lidar's 60%, and part of that gap is the missing leaves. The lidar (2020) and Meta's imagery (2018) are two years apart. The tree tops are canopy trees seen from above, and I haven't checked them against field plots. The sparser 2011 survey biases change toward growth, so change is mapped on 5 m cells with a 200 m² minimum patch.

</details>


## Bigger Apple: felt minutes across New York's rivers
{: #bigger-apple data-toc="Bigger Apple"}

**I'm building a model that measures how much less people commute across New York's rivers, borough lines and highways than transit time alone predicts, and puts that gap in minutes.** The model compares where people actually commute with how long the trip takes on transit. So far, the gap at the Hudson is worth about 42 "felt minutes" on top of the ride itself. The model measures the gap, not what causes it.

**Status:** work in progress, on public data only. The code (MIT) and the interactive map will be linked here once they're public.
{: .project-status}

{% comment %}TODO(Al): add the repository link (github.com/ahotimski00/bigger-apple, MIT) once the repo is public.{% endcomment %}
{% comment %}TODO(Al): add a "Live map" link here and on the home card once the map is deployed.{% endcomment %}

`Python` `r5py` `pyfixest` `geopandas` `pandas` `osmium-tool` `MapLibre GL` `OpenFreeMap` `pytest`
{: .project-tags}

<figure>
  <img src="/assets/img/bigger_apple_transit_vs_felt.webp" loading="lazy" alt="Two maps of Hudson County, Manhattan and Brooklyn side by side, both from Downtown Jersey City at the 7 to 9 AM peak. Left, transit time: nearly every tract is colored green to orange, within 90 minutes. Right, felt time: Manhattan, Brooklyn and Queens turn gray, and the tracts nearest the Hudson on both sides are purple">
  <figcaption>The interactive map from Downtown Jersey City at the morning peak, in transit time (left) and felt time (right). Green to orange is 0 to 90 minutes. Once the felt minutes of each river, borough line and highway are added, most of New York falls past 90, and the purple tracts are within 30 minutes by transit but past 30 in felt time.</figcaption>
</figure>

**Results so far:**
- **Hudson: 42 felt minutes** (95% range 38 to 46). A commute across it draws 26% (23 to 29%) of the commuters of an equally long trip that stays on one side.
- East River: about 5 felt minutes. The Brooklyn-Queens border shows no measurable gap (-0.9 felt minutes, range -2.8 to 1.1).
- Adding transfers or a second fare to the model barely moves the Hudson gap: 41.8 felt minutes with transfers, 40.0 with a second fare.
- The gap is biggest for state and local government jobs, which often come with residency rules: 124 felt minutes, against 34.5 for private jobs alone, about 7 below the all-jobs figure.
- Driving times don't close it. With car times in the model, a Hudson crossing still draws only 24 to 26% of the commuters of an equally long same-side trip. In the test where everyone drives at rush hour, the toll would match the whole gap only if drivers valued their time at $15.05 an hour or less, below USDOT's standard $21.80.
- Rent tracks actual job access, not felt distance. In the simplest model, a tract that reaches 10% more jobs has about 2.1% higher median rent, and the felt gap adds nothing measurable. Hudson County rents sit where its actual access predicts.
- Flood exposure doesn't show up in rents either. 19% of Hudson County's resident workers live on blocks in FEMA's 1% annual-chance flood zone (22% on blocks Hurricane Sandy flooded), against 1 to 5% in each NYC borough. The map's Find a place view filters tracts by rent, jobs within reach and flood exposure.

<details class="deep-dive" markdown="1">
<summary>How it's built</summary>

**Sources:** Census LODES 2024 commuting flows between census tracts, 15 published GTFS timetables (MTA, PATH, NJ Transit, LIRR, Metro-North and three ferries), OpenStreetMap (ODbL), Census ACS and Zillow rents, NYC taxi and Uber/Lyft trip records for October 2024, and FEMA flood zones with the Hurricane Sandy flood extent (NJDEP, NYC Open Data, FEMA). All of it is public.

**Study area:** the five boroughs of New York City and Hudson County, NJ: 2,510 census tracts and 6.3 million tract pairs.

<figure>
  <img src="/assets/img/bigger_apple_model_diagram.webp" loading="lazy" alt="Diagram in three columns. Inputs: commuting counts, transit timetables, streets, tracts and barriers, household cars and taxi trip times. Process: 1. plan every trip, 2. count the barriers, 3. fit the gravity model, 4. turn effects into felt minutes. Outputs: felt minutes for each barrier, highlighted, then tests, the interactive map, a rent check and bus scenarios">
  <figcaption>Inputs, process and outputs. Each test reruns the model with one more factor.</figcaption>
</figure>

*1. Every trip, every minute*: r5py plans the transit trip between every pair of tracts for each departure minute from 7 to 9 AM, walking to and between stops, and keeps the typical (median) time.

*2. A gravity model with a term for every tract*: the model predicts commuters for each pair from trip time and the barriers crossed. It's a PPML regression (Poisson pseudo-maximum likelihood, which handles the many pairs with no commuters) fit with pyfixest, with a term for every home tract and every job tract, so a tract's size or job count can't pass for a barrier.

*3. Minutes instead of coefficients*: each barrier's coefficient divided by the coefficient on one extra minute of travel is its felt minutes. The 95% ranges use standard errors clustered by both home and job tract, carried through the ratio with the delta method. As a check, a bootstrap of 200 reruns on resampled home tracts gave narrower ranges on an earlier version of the travel times, so the reported ones are the cautious choice.

*4. One factor at a time*: each test reruns the model with one more factor: the transfers a trip needs, a second fare between transit systems, job type, and car times with rush-hour slowdowns measured from NYC taxi trips.

*5. What-if timetables*: bus scenarios edit NJ Transit timetables (more frequent buses, a new route) and replan every trip from Hudson County's 183 tracts. A bus every 10 minutes on every route would put 12% more jobs within 30 minutes at the morning peak and 41% more at midday.

**Limits:** felt minutes measure how much less people commute across a line than its travel time predicts. They don't say why: housing, the kinds of jobs on each side, habit and history all land in the same number. The timetables are schedules, so real delays aren't in the data, and LODES records where people live and work, not how they travel. Every result so far uses census tracts; a test with other zone shapes is planned before I call the numbers final.

</details>


## Land ownership and boundary change detection
{: #land-ownership data-toc="Land ownership changes"}

**County parcel owners are often shell LLCs, so my pipeline resolves them to their parent companies and flags ownership and boundary changes between snapshots.** It covers the Southeast U.S., one state per run.

`Python (ArcPy)` `ArcGIS Pro` `Relational Database` `Regrid` `Data Harmonization`
{: .project-tags}

<figure>
  <img src="/assets/img/thumbs/land_ownership.svg" loading="lazy" alt="Diagram: two parcel snapshots, an earlier and a later date, compared by owner and by boundary. Each parcel falls into one of four groups: owner change, boundary change, owner and boundary change (including partial sell-offs), or no change, which is filtered out.">
  <figcaption>How each parcel is sorted between two snapshots. Parcels with no change are filtered out.</figcaption>
</figure>

**Outcomes:**
- **93% less QA review effort per state run**, from about 2 analyst-weeks to under a day
- Analysis and outreach can target the parent company instead of each shell LLC
- A versioned record of ownership and parcel boundary changes across the Southeast U.S.

**Goal:** Watch tax parcel data for ownership changes and boundary changes, including partial sell-offs. These changes point to areas worth a closer look for acquisitions, conservation planning and market analysis.

<details class="deep-dive" markdown="1">
<summary>How it's built</summary>

**Context:** Timberland companies often hold land through several layers of LLCs, so it's hard to see who controls a large block of forest. I built this system to see through those layers. It tracks the trends that matter most for conservation: who is buying land, who is selling it off in pieces and how fast the landscape is changing. It focuses on the Southeast U.S., where timber harvesting pressure and forest loss are most acute. Each run covers one state by design, and it can run on any area where Regrid has parcel data.

**Problem:** Counties record owner names inconsistently. The same company shows up under dozens of spellings, such as "Company IIX" and "Conpany IX", and layered LLCs hide the company in control. Resolving these names and finding real changes between snapshots by hand was slow and error-prone at this scale.

**What I built:** A geodatabase pipeline that turns raw Regrid parcel data into a clean, time-stamped ownership layer, in three stages.

*1. Entity resolution*: I built a relational database of recorded child-LLC-to-parent-LLC relationships. Then I wrote a Python package, `matchmaker`, that fuzzy-matches each inconsistent owner name against the known child LLCs in that database. The performance-critical parts use C-based Python libraries, so it scales to large datasets. After the automated matching, a person verifies each assignment before it's written to the ownership layer. The output is a feature class that attributes every tax parcel to its resolved parent owner.

*Data source note: I build the corporate family database from official public LLC filings. It runs on a local relational database today. I designed it to connect to a corporate family API, such as OpenCorporates, if one becomes available.*

*2. Temporal differencing*: I compare two parent ownership layers from different dates with spatial overlay: intersections, erase (difference) operations and symmetric difference. That isolates the parcels whose owner or geometry changed between snapshots. An area threshold drops tiny geometry differences caused by survey corrections or coordinate precision. Only real boundary changes, including partial sell-offs, get flagged. Regrid's parcel geometries come standardized and pre-validated, so the pipeline needs no geometry repair step.

*3. Change classification*: Comparing a parcel across two snapshots has four possible outcomes. The pipeline keeps the three that mean change and drops the fourth:
- Different owner, same boundary
- Different owner, different boundary (including partial sell-offs)
- Same owner, different boundary
- Same owner, same boundary *(no change, filtered out)*

**Versioning:** Each state has its own geodatabase, with a date-stamped feature class from every pipeline run. The schema is the same in every run, so runs can be compared in code without manual alignment. The archive can answer "who owned this parcel on this date?" It also supports trend analysis over any span the snapshots cover.

**What the change output is for:**
- **Habitat fragmentation:** large contiguous blocks being subdivided and sold off in smaller pieces
- **Parcelization rate:** how fast forest tracts are being split up in a region
- **Consolidation and divestment:** one owner quietly assembling adjacent parcels, or steadily selling off its holdings
- **Transfer velocity:** how often parcels in sensitive areas change hands, an early sign of development pressure
- **Industrial-to-private conversion:** corporate timberland passing to residential developers or extractive operators
- **Conservation targeting:** parcels next to protected land that are at higher risk, to prioritize easement outreach

**Limits:** A parent company shows up only where an LLC filing records the link, and fuzzy matches still need a person to verify them. The area threshold that removes survey noise can also hide small real changes. Snapshot dates differ by county, and each run is started by hand, one state at a time.

**Next steps:** I want the pipeline to run on its own as new parcel data arrives, to cover more states and to connect a corporate family API such as OpenCorporates.

</details>


<div class="carousel-wrapper">
  <button class="carousel-btn left" onclick="scrollCarousel('carousel1', -1)">&#10094;</button>
  <div class="carousel" id="carousel1">
    <figure>
      <img src="/assets/img/TCF7.jpg" loading="lazy" alt="Owner name lookup against records database">
      <figcaption>Referencing owner name with the records database to fetch a parent LLC.</figcaption>
    </figure>
    <figure>
      <img src="/assets/img/TCF8.jpg" loading="lazy" alt="Similarity scoring for unmatched owner names">
      <figcaption>When there's no exact match, a similarity score finds the closest record.</figcaption>
    </figure>
    <figure>
      <img src="/assets/img/TCF9.jpg" loading="lazy" alt="Pipeline overview">
      <figcaption>Pipeline overview.</figcaption>
    </figure>
    <figure>
      <img src="/assets/img/TCF10.jpg" loading="lazy" alt="Parent LLC map, West Virginia">
      <figcaption>Sample map of parent LLCs in West Virginia.</figcaption>
    </figure>
    <figure>
      <img src="/assets/img/TCF11.jpg" loading="lazy" alt="County-level LLC maps">
      <figcaption>Sample maps of parent LLCs at the county level in WV.</figcaption>
    </figure>
    <figure>
      <img src="/assets/img/TCF12.jpg" loading="lazy" alt="Change type differentiation">
      <figcaption>Differentiating change types between timestamps: owner, boundary, or both.</figcaption>
    </figure>
  </div>
  <button class="carousel-btn right" onclick="scrollCarousel('carousel1', 1)">&#10095;</button>
</div>


## Salesforce → ArcGIS Online sync
{: #salesforce-sync data-toc="Salesforce sync"}

**Our project layers in ArcGIS Online update from Salesforce project records through a scheduled one-way sync I built in-house.**

**Status:** Moving to production.
{: .project-status}

`Salesforce` `ArcGIS Online`
{: .project-tags}

{% comment %}TODO(Al): add the language and libraries used (Python? ArcGIS API for Python?).{% endcomment %}

<figure>
  <img src="/assets/img/thumbs/salesforce_sync.svg" loading="lazy" alt="Diagram in three steps: project records are read from Salesforce, a person reviews each proposed match between a record and a map feature, and the approved matches update the map in ArcGIS Online.">
  <figcaption>Records move one way, from Salesforce to the map, and a person reviews each proposed match.</figcaption>
</figure>

**How it works:** The sync only reads from Salesforce and can't delete map features. It proposes which map feature each Salesforce record belongs to, and a person reviews those matches. It's tested, it picks up where it left off after a failure, and it logs what it changes.

<details class="deep-dive" markdown="1">
<summary>Process diagram</summary>

<figure class="process-diagram">
{% include diagrams/salesforce-sync.svg %}
<figcaption>Process diagram of the sync.</figcaption>
</figure>

</details>


## Habitat mitigation credit estimator
{: #habitat-credits data-toc="Habitat credit estimator"}

**Conservation Fund staff use this ArcGIS Pro Python toolbox to estimate the mitigation credits a potential project could generate.** It classifies every acre of the property into a crediting type, and it saves an estimated 108 staff hours a year.

`Python (ArcPy)` `ArcGIS Pro`
{: .project-tags}

<figure>
  <img src="/assets/img/thumbs/habitat_credits.svg" loading="lazy" alt="Diagram: three input layers (the property, PAD-US protected lands and USFWS high-probability warbler habitat) feed three priority rules (habitat interior, then edge zones, then distance from habitat), and each acre of the property gets one crediting type.">
  <figcaption>Three input layers go in, and each acre of the property gets one crediting type from the first priority rule that fits.</figcaption>
</figure>

**Inputs:** the property boundary, PAD-US protected lands, and a U.S. Fish and Wildlife Service (USFWS) layer of high-probability golden-cheeked warbler habitat.

**How it works:**
- Each acre gets one crediting type by fixed priority. Habitat interior comes first, then edge zones, then distance from habitat.
- It handles protected-land seams. {% comment %}TODO(Al): one line on what the seam handling does.{% endcomment %}
- Every run writes a gap report. {% comment %}TODO(Al): what the gap report checks.{% endcomment %}
{% comment %}Figure removed for now: _includes/diagrams/habitat-credits.svg. Re-add once the section is expanded.{% endcomment %}


## Urban growth in LA County's Very High Fire Hazard Severity Zones
{: #fire-hazard data-toc="Fire zone growth in LA"}

MS Capstone Project · CAS EE 644 · Boston University · Spring 2025
{: .project-status}

**Finding:** New development spread into LA County's Very High Fire Hazard Severity Zones during the 14 years the maps went unrevised. Much of it came before the hazard designation meant to restrict it. My classification maps about 16,600 ha of new development, and a formal accuracy assessment (below) corrects that to about 5,700 ha with wide uncertainty. The direction is clear; the size is uncertain.

`Google Earth Engine` `Landsat 5` `Landsat 8` `Random Forest` `CAL FIRE FHSZ` `ArcGIS Pro`
{: .project-tags}

<figure>
  <img src="/assets/img/fhsz_map_comparison.webp" loading="lazy" alt="2007 vs 2025 FHSZ boundary comparison, LA County">
  <figcaption>2007 vs. 2025 CAL FIRE FHSZ boundary changes in LA County: blue areas gained Very High designation, red areas lost it.</figcaption>
</figure>

<details class="deep-dive" markdown="1">
<summary>Methods and full findings</summary>

**Context:** In early 2025, CAL FIRE released the first comprehensive update since 2011 to its Local Responsibility Area (LRA) Fire Hazard Severity Zone (FHSZ) maps. Wildfire frequency and severity rose sharply during that gap of about 14 years. The 2025 Eaton Fire and the 2017 Tubbs Fire both burned areas the earlier maps underestimated. I set out to measure what land cover change actually happened inside those Very High zones while the maps stayed the same.

**Study area:** The union of the 2007 and 2025 CAL FIRE LRA "Very High" FHSZ boundaries in Los Angeles County, the most populous U.S. county (9.6 million residents). Total study area: **168,490 hectares**.

**Methodology:**

*Imagery and compositing*: The study covers 17 years of Landsat (2007-2024). I used Landsat 5 imagery for 2007 and Landsat 8 imagery for 2024, both through Google Earth Engine. For each sensor I built a year-long composite with cloud and cloud-shadow masking and quality pixel selection. Max-NDVI pixel selection kept the composites true to vegetation type and seasonal variation.

*Classification schema*: I designed a 9-class, two-date change detection schema that separates stable land cover from conversion to developed land. Three classes are dedicated to development conversion, to show where new development happened and what cover it replaced:

| Class | Description |
|---|---|
| Stable Developed | Urban, roads, high-density housing, suburbs, solar panels |
| Stable Herbaceous | Shrubbery, chaparral, previously burnt areas |
| Stable Tree | Dense vegetation, trees, previously burnt areas |
| Stable Bare | Desert, sand, development lots, mining, landfills |
| Herbaceous to Developed | New development from herbaceous cover |
| Tree to Developed | New development from forested cover |
| Bare to Developed | New development from bare/graded land |
| Stable Other | Water, reservoirs, golf courses, crop fields, snow |
| Other to Other | Uncategorized change: vegetation loss, reservoir fill/drain, riverbanks |

*Model*: A Random Forest classifier with 200 decision trees, trained on reference data collected in Google Earth Engine. I assessed accuracy with stratified random sampling, weighted confusion matrices, area estimates and uncertainty quantification (standard error per class).

**Results:**

- The map flags about 16,600 ha of new development across the three conversion classes. That is raw mapped area, and the accuracy assessment below adjusts it to about 5,700 ha, with wide uncertainty.
- **Bare to Developed**, the largest raw conversion class (about 12,000 ha mapped), has a user's accuracy of only 0.12. Most of that area is commission error, and its accuracy-adjusted estimate is closer to 2,000 ha.
- Wherever it landed, new development concentrated around **Santa Clarita**. The 2025 FHSZ update expanded the Very High zones in the same area, so development and the hazard designation grew together.
- **Rolling Hills** in southern LA County showed the largest FHSZ loss between the maps. There the 2025 update moved established developed areas to a lower hazard class.
- The stable classes classified reliably: Stable Developed, Stable Herbaceous and Stable Tree all have strong accuracy. The weakness is in the rare development-conversion classes.

**Accuracy assessment, reproduced and stress-tested.** I rebuilt the assessment from the 317 map and reference points and applied Olofsson et al. (2014) good-practice estimation. The code and results are in a separate repo: [github.com/ahotimski00/fhsz-accuracy-assessment](https://github.com/ahotimski00/fhsz-accuracy-assessment). Area-adjusted overall accuracy is **67% (± 5%)**. The assessment makes two things explicit:
- The three development classes rest on only 3 to 30 reference points each, so their individual accuracies have wide confidence intervals.
- Bare to Developed has low user's accuracy. That's why the raw mapped area of new development (about 16,600 ha) corrects to a design-based estimate near 5,700 ha.

A class-merge sensitivity test shows where most of the remaining error sits. Merging the two spectrally similar stable-vegetation classes raises overall accuracy to 79%. So most of the error is confusion between kinds of green vegetation, not errors in detecting development.

![Reproduced confusion matrix](/assets/img/fhsz_confusion_matrix.png){: loading="lazy"}

![Per-class accuracy with 95% confidence intervals](/assets/img/fhsz_per_class_accuracy.png){: loading="lazy"}

**Takeaway:** The communities now living in Very High Fire Hazard Severity Zones were mostly built before the hazard designation existed or was enforced. Hazard zoning lagged behind land cover change, and municipal planning and insurance regulation lagged with it.

**The 2025 Palisades fire.** This classification shows where and when development happened, but not whether a building can survive a fire. After the January 2025 Palisades fire, blocks inside the Very High zone burned while individual homes came through intact. In one pair of neighbors, a house built in 1951 survived, and the house next door, built in 2006, burned. The older house had been updated with modern fire-resistant materials. The newer one was built to code but not hardened to the same standard. Owners can retrofit their own homes, but system-wide change usually waits for a top-down fire code, and the FHSZ map defines where that code applies. The missing piece is a parcel-level risk layer, the kind property insurers now build. Hazard layers aren't updated often enough to keep up with a fast-changing environment.

![Post-fire aerial of the Palisades burn zone, with boxes marking homes that survived amid destroyed blocks](/assets/img/fhsz_burn_context.webp){: loading="lazy"}

![Two neighboring homes in the Palisades burn zone: the 2006 build burned while the older 1951 build, updated with fire-resistant materials, survived](/assets/img/fhsz_home_comparison.webp){: loading="lazy"}

*Map history: CAL FIRE released LA County's LRA Very High FHSZ maps in draft (recommended) form in 2007-2008 and formally issued them in 2011. The 2025 revision is the first comprehensive update since. This study's earlier boundary is the 2007 draft (recommended) layer. Source: [CAL FIRE Office of the State Fire Marshal](https://osfm.fire.ca.gov/what-we-do/community-wildfire-preparedness-and-mitigation/fire-hazard-severity-zones).*

</details>

<div class="carousel-wrapper">
  <button class="carousel-btn left" onclick="scrollCarousel('carousel2', -1)">&#10094;</button>
  <div class="carousel" id="carousel2">
    <figure>
      <img src="/assets/img/fhsz_landsat_composite.webp" loading="lazy" alt="Landsat 2007 annual composite, LA County">
      <figcaption>Landsat 5 annual composite (2007): max-NDVI pixel selection with cloud and cloud shadow masking over the study area.</figcaption>
    </figure>
    <figure>
      <img src="/assets/img/fhsz_classification_output.webp" loading="lazy" alt="Land cover change classification output map">
      <figcaption>Random Forest classification output showing land cover change classes across the 168,490 ha study area, 2007-2024.</figcaption>
    </figure>
  </div>
  <button class="carousel-btn right" onclick="scrollCarousel('carousel2', 1)">&#10095;</button>
</div>


<div class="lightbox-overlay" id="lightbox">
  <button class="lightbox-close" id="lightbox-close">&#10005;</button>
  <button class="lightbox-nav" id="lightbox-prev">&#10094;</button>
  <div class="lightbox-content">
    <img id="lightbox-img" src="" alt="">
    <p class="lightbox-caption" id="lightbox-caption"></p>
  </div>
  <button class="lightbox-nav" id="lightbox-next">&#10095;</button>
</div>

<script>
function scrollCarousel(id, direction) {
  const carousel = document.getElementById(id);
  const slideWidth = carousel.clientWidth;
  carousel.scrollBy({ left: direction * slideWidth, behavior: 'smooth' });
}

(function () {
  const overlay  = document.getElementById('lightbox');
  const lbImg    = document.getElementById('lightbox-img');
  const lbCap    = document.getElementById('lightbox-caption');
  const prevBtn  = document.getElementById('lightbox-prev');
  const nextBtn  = document.getElementById('lightbox-next');

  // The arrows step through the pictures of one project only: each picture
  // belongs to the nearest project heading (h2) above it.
  var images = Array.prototype.slice.call(document.querySelectorAll('.page__content img, .carousel img'))
    .filter(function (img) { return !img.closest('#lightbox') && !img.closest('a'); });
  var headings = Array.prototype.slice.call(document.querySelectorAll('.page__content h2'));
  var items = [];
  var gallery = [];
  var current = 0;

  function sectionOf(img) {
    var section = -1;
    headings.forEach(function (h, i) {
      if (h.compareDocumentPosition(img) & Node.DOCUMENT_POSITION_FOLLOWING) section = i;
    });
    return section;
  }

  function buildItems() {
    items = images.map(function (img) {
      var fig = img.closest('figure');
      var capEl = fig && fig.querySelector('figcaption');
      var caption = capEl ? capEl.textContent.trim() : (img.alt || '');
      return { src: img.src, caption: caption, section: sectionOf(img) };
    });
  }

  function show(index) {
    current = ((index % gallery.length) + gallery.length) % gallery.length;
    var item = gallery[current];
    lbImg.src = item.src;
    lbImg.alt = item.caption;
    lbCap.textContent = item.caption;
    lbCap.style.display = item.caption ? '' : 'none';
    prevBtn.style.visibility = gallery.length > 1 ? 'visible' : 'hidden';
    nextBtn.style.visibility = gallery.length > 1 ? 'visible' : 'hidden';
  }

  function open(index) {
    var clicked = items[index];
    gallery = items.filter(function (item) { return item.section === clicked.section; });
    show(gallery.indexOf(clicked));
    overlay.classList.add('active');
    document.body.style.overflow = 'hidden';
  }

  function close() {
    overlay.classList.remove('active');
    lbImg.src = '';
    document.body.style.overflow = '';
  }

  buildItems();

  images.forEach(function (img, i) {
    img.addEventListener('click', function () { open(i); });
  });

  prevBtn.addEventListener('click', function (e) { e.stopPropagation(); show(current - 1); });
  nextBtn.addEventListener('click', function (e) { e.stopPropagation(); show(current + 1); });
  document.getElementById('lightbox-close').addEventListener('click', close);
  overlay.addEventListener('click', function (e) { if (e.target === overlay) close(); });
  document.addEventListener('keydown', function (e) {
    if (!overlay.classList.contains('active')) return;
    if (e.key === 'Escape') close();
    if (e.key === 'ArrowLeft') show(current - 1);
    if (e.key === 'ArrowRight') show(current + 1);
  });
})();
</script>
