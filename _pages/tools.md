---
layout: single
title: "Tools"
permalink: /tools/
author_profile: true
toc: true
toc_sticky: true
toc_label: "Tools"
toc_icon: "wrench"
classes: toc-left projects-page
---
Open-source libraries and interactive demos that stand on their own outside the longer case studies on the [Projects](/projects/) page.

## cogsieve

**cogsieve is a Python library for screening parcels and other polygons by how much of their area falls in a given raster class.** It reads only the pixels it needs from remote Cloud-Optimized GeoTIFFs, so it never downloads a full scene. I built demos on public data for solar siting, tree equity and wildfire risk.

[Live demo](https://ahotimski00.github.io/cogsieve/){: .project-btn .project-btn--main} [Code (MIT)](https://github.com/ahotimski00/cogsieve){: .project-btn}
{: .project-links}

`Python` `rasterio` `geopandas` `exactextract` `pystac-client` `Planetary Computer` `MapLibre GL` `TypeScript` `pytest` `GitHub Actions`
{: .project-tags}

The live demo maps 13,712 San Diego County parcels, with a tab for solar siting and one for wildfire. Move a cutoff and the parcels that fail drop out right away. Click one to see why it passed or failed.
{: .project-status}

<figure class="demo-video" markdown="0">
  <div class="demo-video__frame">
    <video width="1280" height="848" poster="/assets/video/cogsieve_demo_poster.png" autoplay muted loop playsinline preload="auto" aria-label="Screen recording of the cogsieve demo: moving the flat ground and open land cutoffs for San Diego County parcels, switching to the wildfire tab, then opening a parcel that passes and one that fails">
      <source src="/assets/video/cogsieve_demo.mp4" type="video/mp4">
      <a href="https://ahotimski00.github.io/cogsieve/">Open the live demo</a>
    </video>
    <button type="button" class="demo-video__toggle" aria-label="Pause the demo video" aria-pressed="false">
      <svg class="demo-video__icon-pause" viewBox="0 0 16 16" aria-hidden="true"><rect x="3" y="2" width="3.5" height="12" rx="1"/><rect x="9.5" y="2" width="3.5" height="12" rx="1"/></svg>
      <svg class="demo-video__icon-play" viewBox="0 0 16 16" aria-hidden="true"><path d="M4 2.5v11a1 1 0 0 0 1.5.86l9-5.5a1 1 0 0 0 0-1.72l-9-5.5A1 1 0 0 0 4 2.5z"/></svg>
    </button>
  </div>
  <script>
  (function () {
    var frame = document.currentScript.previousElementSibling;
    var video = frame.querySelector('video');
    var button = frame.querySelector('.demo-video__toggle');
    function sync() {
      var paused = video.paused;
      frame.classList.toggle('is-paused', paused);
      button.setAttribute('aria-pressed', String(paused));
      button.setAttribute('aria-label', paused ? 'Play the demo video' : 'Pause the demo video');
    }
    button.addEventListener('click', function () {
      if (video.paused) { video.play(); } else { video.pause(); }
    });
    video.addEventListener('play', sync);
    video.addEventListener('pause', sync);
    if (window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      video.removeAttribute('autoplay');
      video.pause();
    }
    sync();
  })();
  </script>
  <figcaption>Recorded walkthrough, 28 seconds. I move the flat ground and open land cutoffs, and the counts and map update with each move. The wildfire tab follows, then two parcels near Borrego Springs: one that passes and one that is mostly cropland and drops out.</figcaption>
</figure>

**What it does:** You pass in a GeoDataFrame of polygons and a categorical raster, such as land cover, slope class or burn severity. cogsieve computes the exact share of each polygon that falls in each class and keeps the polygons that meet a per-class threshold. Screens chain into a funnel, and each one is set up by a single `CoverageScreen` dataclass.

**Speed:** On a single LCMAP land cover screen, cogsieve finishes in 10.7 seconds and `rasterstats`, the usual pure-Python tool, takes 320 seconds. That makes cogsieve 30x faster, measured back to back on the same machine against the same Planetary Computer COG. A two-screen funnel over 25,000 San Diego County parcels (buildable land cover from USGS LCMAP, then slope from USGS 3DEP elevation) runs end to end in 12 seconds.

**Demo results:**

- Solar siting, San Diego County: of 7,400 taxable parcels of 20 acres or more, 420 are at least 60% open land and 80% nearly flat.
- Tree equity, Los Angeles County (not in the live demo): low canopy in an urban setting marks 6,213 of 6,591 block groups as priority planting areas. The cutoffs are under 5% trees and at least 70% built area in the 10 m IO LULC 2023 land cover map.
- Wildfire, San Diego County: 1,084 of the same 7,400 parcels burned at moderate or high severity in 2007 across at least 10% of their area.

<details class="deep-dive" markdown="1">
<summary>How it's built</summary>

I used `exactextract` for the coverage math. The textbook zonal statistics workflow vectorizes the raster, intersects it with the polygons and sums the area of each fragment. That miscounts pixels on polygon edges, because a pixel half inside the polygon is either counted whole or dropped, and it builds large intermediate vector tables along the way. `exactextract` computes each pixel's exact fractional overlap in C++, which gives cleaner numbers with less code.

I read rasters remotely as Cloud-Optimized GeoTIFFs. The LCMAP and MTBS rasters cover the continental U.S. and run to tens of gigabytes each (LCMAP is about 30 GB). The usual workflow downloads the scene, clips it locally and then runs the analysis. cogsieve uses GDAL's `/vsicurl/` driver through rasterio to send HTTP range requests for only the tiles that overlap each polygon's bounding box. Screening all 6,591 census block groups in Los Angeles County for the tree equity demo downloaded 4.4 MB in 163 range requests.

Each screen is one frozen `CoverageScreen` dataclass that holds the raster URL, pass classes, track classes, threshold and an `invert` flag. Solar siting looks for parcels with high buildable land cover and tree equity looks for block groups with low canopy cover, and the only difference between the two is the class codes and the flag. That kept the wildfire and tree equity demos to a few hundred lines each, with no changes to the engine.

The pipeline caches each screen's per-polygon coverage fractions in a content-addressed GeoParquet file, keyed by polygon hash, screen name, classes and threshold. A re-run with the same inputs replays from the cache, and each screen in a funnel only sees the polygons that passed the one before. The live demo scores every parcel ahead of time, so moving a slider only compares those scores with the new cutoff in the browser. Tests check its counts against the Python results.

The code is typed with mypy and linted with ruff, and CI runs on GitHub Actions for Python 3.11 and 3.12. It's MIT licensed with no proprietary dependencies. The tests run against a synthetic four-quadrant raster and never touch the network, so CI finishes in under a second and a contributor can check a change without network access.

</details>

## parcel-lineage

**A Python library that reconciles messy county parcel owner names into their true holdings and tracks ownership change over time.** County rolls record the same company under many spellings and bury the controlling entity under tiers of shell LLCs; parcel-lineage resolves those to show who owns what.

[Code (MIT)](https://github.com/ahotimski00/parcel-lineage){: .project-btn}
{: .project-links}

`Python` `pandas` `rapidfuzz` `shapely` `requests` `pytest` `mypy` `ruff`
{: .project-tags}

<figure>
  <img src="/assets/img/thumbs/parcel_lineage.svg" loading="lazy" alt="Diagram of Hamilton County, NY parcels before and after reconciliation. Before, seven recorded spellings look like seven mid-sized owners. After, they are one owner, Lyme Timber, the largest private holder at 50,970 acres. Overall, 711 raw owner strings become 684 owners.">
  <figcaption>In Hamilton County, NY, seven recorded names turn out to be one timberland owner.</figcaption>
</figure>

**What it does:**

- **Owner-name reconciliation** with no lookup table: normalize (ignoring legal suffixes like LLC and CO) and fuzzy-cluster the spelling variants of a raw roll into one canonical owner, and optionally roll a known corporate family up under one parent via a curated keyword alias.
- **Entity resolution** against a corporate-family table: roll spelling-clean owners up to their ultimate parent, flagging low-confidence matches for human review.
- **Change detection** between two time-stamped snapshots: classify each parcel as owner change, boundary change (including partial sell-offs), both, or no change, with an area threshold that filters survey noise.

<figure>
  <img src="/assets/img/parcel_lineage_workflow.png" loading="lazy" alt="parcel-lineage ownership reconciliation workflow: fetch parcels, normalize owner names, reconcile owners, aggregate acreage, rank and map">
  <figcaption>The ownership pipeline, end to end.</figcaption>
</figure>

**Live on real data:** `fetch_parcels` pulls any public ArcGIS REST parcel layer via a `ParcelSource` config. Pointed at New York's statewide service for Hamilton County (Adirondack timberland), the reconciliation collapses 711 raw owner strings to 684, and a curated alias rolls a known timberland family together:

```
   776,227 ac  State Of New York        [2 names merged]
    50,970 ac  Lyme Timber              [7 names merged]
    44,661 ac  Northway Forests, LLC
    36,192 ac  Whitney Industries LLC   [2 names merged]
```

Lyme Timber is recorded under 7 distinct LLC names ("Lyme Adirondack Timberlands II", "Lyme / LAT I, LLC", "Lyme Adk Timberlands II, LLC", and more), so without reconciliation it looks like several mid-sized owners instead of the single largest private holder in the county.

<figure>
  <img src="/assets/img/parcel_lineage_hamilton.png" loading="lazy" alt="Largest private landowners in Hamilton County, NY after owner-name reconciliation; owners whose names were merged are highlighted">
</figure>

Fetching geometry as well maps where those holdings sit: the six largest private owners' parcels across Hamilton County, each named with its acreage, over state land, lakes and rivers.

<figure class="figure--tall">
  <img src="/assets/img/parcel_lineage_hamilton_map.webp" loading="lazy" alt="Map of Hamilton County, NY: the six largest private owners' parcels in plum, rose and lavender, each labeled with its name and acreage, over New York State land, lakes and rivers">
</figure>

<details class="deep-dive" markdown="1">
<summary>How it's built</summary>

*Reconciliation has two knobs, and both are honest by design.* Fuzzy clustering (with legal suffixes ignored) collapses spelling variants of one name; a curated keyword alias rolls distinct names of a known corporate family up to one parent. The alias is a hand-supplied input, not inferred, so it groups the seven Lyme Timber names without fabricating relationships that a shared word alone cannot prove. The fully precise path, a corporate-family table from public filings, plugs into `resolve_owners`.

*County-agnostic loader.* `ParcelSource` names the service URL and the owner, id, and acres fields, so pointing it at another county or state only means editing the config.

*Public and verifiable.* Built on public data and public code, so it can be read and run end to end. Typed, ruff-linted, hermetic tests (no network in the suite), MIT-licensed.

</details>
