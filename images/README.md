# GIS Portfolio

A collection of geospatial analyses, risk assessments, and cartographic work built with ArcGIS Pro, QGIS, Hazus 7.0, and related tools. This portfolio documents how raw public-data sources (Census, FEMA, CDC, USGS) move through a reproducible workflow into finished maps that answer specific questions for decision-makers.

**Live site:** [peter-aina.github.io/GIS-portfolio](https://peter-aina.github.io/GIS-portfolio/)

---

## What this portfolio is

This is a curated record of geospatial work, not a feed of every map I have ever made. Each project on the site was selected because it shows something specific about how I think about spatial problems: how I scope a study area, choose a hazard model, defend a symbology decision, or read social vulnerability against physical risk. The maps are paired with the question they answered, the data behind them, and the takeaway, so that a reviewer can evaluate the work rather than just look at the pictures.

The portfolio currently centers on two multi-hazard risk assessments completed for INFO P-502 (Indiana University, Applied Data Science M.S.). Both projects use Hazus 7.0 as the modeling engine and ArcGIS Pro for cartographic finishing. As more work moves out of coursework and into deliverable form, additional projects will be added here.

---

## Why GIS, and why this kind of GIS

Geographic Information Systems are a category of software, but GIS as a practice is something narrower and more useful: the discipline of building defensible answers to questions that have a location. Where is the risk concentrated? Who lives there? What is the cost of a 100-year event versus a 500-year event? Which neighborhoods need outreach first?

These are not abstract questions. County emergency managers, public-health departments, infrastructure planners, and insurance underwriters need answers to them on a working timeline, and the answers have to be defensible enough that someone can write a check or evacuate a neighborhood based on them. A map that looks beautiful but cannot be reproduced or explained is not useful in that setting.

The work in this portfolio is built with that audience in mind. Symbology choices are deliberate, not aesthetic. Classification methods are documented. Data sources are traceable. When a number appears on a map, the table behind that number is reproducible.

---

## Tools and stack

The maps on this site were produced with a stack that reflects what is actually used in professional risk and emergency-management work, rather than what is trendy:

**Modeling and analysis**
- Hazus 7.0 (FEMA's standardized loss-estimation methodology) for hurricane wind, riverine flood, and other natural hazard scenarios
- ArcGIS Pro for spatial joins, clipping, classification, and cartographic layout
- QGIS as a secondary tool where licensing or workflow makes it the right choice

**Data sources**
- FEMA Hazus default datasets, National Risk Index, and the Resilience Analysis and Planning Tool
- CDC Social Vulnerability Index and CDC WONDER
- U.S. Census Bureau TIGER/Line boundaries and the American Community Survey
- USGS 3D Elevation Program (3DEP) and the National Hydrography Dataset
- HURREVAC for historical storm tracks

**Supporting infrastructure**
- Python (pandas, geopandas, arcpy) for data preparation and batch processing
- SQL for querying Hazus output tables and joining to spatial layers
- Git and GitHub for version control and hosting

---

## Projects in this portfolio

### Hurricane Michael damage and loss assessment, Florida Panhandle

A Hazus 7.0 hurricane wind analysis for Gadsden, Leon, and Wakulla counties (1,967 sq mi, population 381,645) following the Category 5 landfall of Hurricane Michael near Mexico Beach on October 10, 2018. The analysis covers hazard inputs (wind speed, peak gust, storm track, terrain), physical damage (building counts by occupancy and construction type), economic loss (~$32.7M across all three counties), debris generation (~196,445 tons, over 99% from trees), and a comparison of CDC SVI and FEMA Community Resilience Challenges Index for the three counties.

Gadsden County absorbed 56% of total economic loss despite representing only 11.7% of the area's population, with residential buildings accounting for over 90% of damage. The county also had the highest social vulnerability (SVI 0.9545) and the highest community-resilience challenges (90th percentile), which is the kind of overlap that should drive crisis-management priorities.

### Hamilton County flood risk assessment, Central Indiana

A Hazus 7.0 riverine flood analysis for Hamilton County, Indiana (402 sq mi, population 387,036) using five return periods (10, 25, 50, 100, and 500-year) plus Average Annualized Loss. The analysis covers the terrain and transportation context of the Upper White River Watershed, the count of substantially damaged buildings under each scenario (4 to 20 buildings), total economic loss by return period ($163.11M to $343.74M), and an AAL of $20.45M as a single-number summary of long-term annual flood cost.

The maps share consistent classification breaks across return periods (set from the 500-year scenario) so they can be read directly against one another. The risk pattern concentrates along the White River corridor through Noblesville, Carmel, and Fishers, and along Fall Creek. Social vulnerability is generally low across the county (SVI 0.032), but a few tracts in Hortonville and Westfield show notably higher vulnerability, and most of those tracts do not overlap with the highest physical-risk areas, which has implications for how outreach resources should be targeted.

---

### Population density for Central Indiana

An interactive ArcGIS Online map (Instant Apps, Interactive Legend template) showing population density across Central Indiana. Legend classes can be turned on and off to isolate density ranges. It is embedded live on the site's landing page and in the Projects section.

---

## Repository structure

```
gis-portfolio/
├── index.html              # The portfolio site itself
├── 404.html                # "Page not found" page (GitHub Pages serves it automatically)
├── favicon.ico             # Browser tab icon
├── images/                 # All map images and the profile photo
│   ├── meta/               # Link-preview image (og-image.jpg) and app icons
│   ├── web/                # Compressed WebP copies (800px and 2000px) used by the site
│   ├── economy.jpg         # Hurricane Michael economic loss (hero)
│   ├── Flood_SVI.jpg       # Hamilton County flood + SVI (hero)
│   ├── E10.jpg ... E500.jpg     # Hamilton economic loss by return period
│   ├── B10.jpg ... B500.jpg     # Hamilton substantially damaged buildings by return period
│   ├── AAL.jpg                  # Hamilton Average Annualized Loss
│   ├── WindSpeed1.jpg, PeakGust3.jpg, ST4_1.jpg, Terrain.jpg   # Michael hazard inputs
│   ├── damaged.jpg              # Michael damaged building counts
│   ├── Building_debris.jpg, Tree_debris.jpg, Combined_debris.jpg, Utility.jpg
│   ├── Elevation_hamiliton.jpg, Ham_Road.jpg, SVI_Full_Flood.jpg
│   └── profile_photo.png        # About-section photo
└── README.md               # This file
```

The site is a single static HTML file. There is no build step, no framework, and no JavaScript dependencies beyond a small script in the same file. The script runs the map viewer (select any map to see it full size, then use the arrow keys, the on-screen arrows or a swipe to move through that group), the mobile menu, and the nav highlight that marks the section you are reading.

The map images are exported from ArcGIS Pro at 300 DPI as full-resolution JPEGs. The site never loads those originals: it uses the WebP copies in `images/web/`, 800 px wide for thumbnails and 2000 px for the full-size view, which keeps pages fast while preserving the legibility of small symbology elements.

---

## About me

I hold an M.S. in Applied Data Science from Indiana University Indianapolis (May 2026) and work on data and GIS at The Polis Center at the IU Indianapolis Luddy School. My work sits at the intersection of geospatial analysis and data engineering. Before graduate school I spent several years in fintech analytics, including fraud and risk work at Kraken and Wise Payments, which shaped how I think about defensibility and reproducibility in any analytical pipeline.

I am interested in geospatial collaborations, hazard and resilience work, and conversations about data infrastructure for public-interest analysis.

**Contact**
- Email: ainapeter.o@gmail.com
- LinkedIn: [linkedin.com/in/peteraina](https://www.linkedin.com/in/peteraina/)
- GitHub: [github.com/peter-aina](https://github.com/peter-aina)
- Location: Indianapolis, Indiana

---

## License and attribution

All maps and analyses in this portfolio are produced by the author unless otherwise credited. Source datasets (Census, FEMA, CDC, USGS) are public-domain or openly licensed by their producing agencies and remain subject to those terms. The portfolio site code in this repository is provided as-is for reference; if it is useful to you as a starting point for your own portfolio, you are welcome to adapt it.
