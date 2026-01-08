# A collection of open resources for teaching **foundational practical skills in GIS/Geoinformation/Geovisualization**

The ultimate goal is to have a comprehensive list of topics that each contains a full written script for a tutorial video, plus a video (screencast + narration) produced using the script. The envisioned workflow is to have an automated tool generate speech from the script, and (manually) produce a screen recording to go along with the generated audio track. This should result in a manageable workflow for producing and, importantly, updating the videos.

Each topic should be covered (if applicable) for at least 3 platforms: QGIS, command line/Python scripting, and ESRI (preference should be given to open platforms). An additional video with theoretical knowledge may be optionally provided where applicable, but the focus is on practical application.

As a start, the goal is to compile a comprehensive TOC as well as links to existing resources (videos, tutorials) for each of the entries.

#### Meta

- [[Subtopic page template]]
- [[Tools for video production]]
- FAQs (not yet ;) )

## Table of contents

### Fundamental skills outside of the geo domain / Computer literacy

(e.g. see this document on [Computer Literacy for Geosciences](https://gist.github.com/floledermann/a6b53f0493e9c25cb59b289daf428c07) )

### Prerequisite theoretical knowledge for working with geodata

*(This is mostly theoretical knowledge, not even sure if this is within the scope of this project. Still, these are necessary prerequisites for understanding the practical tutorials imo. -- FL)*

- Coordinate Systems

- Map projections

- Coordinate Reference Systems & EPSG Codes

Above three items are covered in the FOSSGIS 2023 talk by [Javier Jimenez Shaw – Introduction to Coordinate Systems](https://media.ccc.de/v/fossgis2023-23413-introduction-to-coordinate-systems#t=79)

- Models for geographic information
  - Vector model
    - Entities, properties, fields, attributes, ...
  - Topological vector model
    - The OpenStreetMap data model
  - Raster model
  - Point clouds
  - 3D vector models

- Provisioning geographic information
  - File formats
    - GPKG
    - SHP
    - GeoTIFF
  - Geodata services
    - WFS
    - WMS/WMTS
  - More file formats
    - WKT
    - GeoJSON
    - TopoJSON
    - OSM
    - ...

### GIS fundamental skills

- Software installation / Platforms
  - QGIS
  - Python
  - Containers
  - Notebooks
  - ESRI
- GIS projects and data files
- Layers and symbology fundamentals
- Checking / setting CRS & reprojecting data
- Vector layer symbology

### Data creation & editing

### Data visualization & advanced symbology

- Layer ordering, feature order within layer, symbol levels
- Classification & graduated symbols
- Dynamic symbology basics (e.g. QGIS expressions)

### GIS operators and analysis

### Automating workflows, teamwork & reproducibility

### Geodatabases

- Database fundamentals
  - Tables & Relations
  - SQL
  - Indexes
  - sqlite
  - Postgres
  - Other products: Oracle, ... ?
- Spatial databases
  - Spatial data types
  - Spatial queries
  - spatialite, geopackage
  - Spatial indexes

### Web maps and online map services

### Data sources

- OpenStreetMap
  - Data model & VGI data creation
  - Acquiring OSM data
  - Tools for OSM data

### Map design and production

- Map layout
  - Auxiliary map elements
  - Layout basics, grids
  - Map legend
- Producing maps for screens
  - PDF vs. image output
  - Resolution, minimum dimensions
- Producing printed maps

---

## Related resources

(add these to the matching chapters)

- [Automating GIS Processes](https://autogis-site.readthedocs.io/en/latest/), University of Helsinki, Finland
- [Computer Literacy for Geosciences](https://gist.github.com/floledermann/a6b53f0493e9c25cb59b289daf428c07), Florian Ledermann, TU Wien, Austria (TOC only)
- [GIS&T Body of Knowledge](https://gistbok-topics.ucgis.org/UCGIS)
- [OpenCourseWare for GIS](https://courses.gisopencourseware.org/course/)
- [Video Tutorials](https://courses.gisopencourseware.org/course/view.php?id=8)
- [GIS learning resources](https://courses.gisopencourseware.org/course/view.php?id=18)
- [A Gentle Introduction to GIS (QGIS)](https://docs.qgis.org/3.40/en/docs/gentle_gis_introduction/index.html)

## Contributors

- [Florian Ledermann](https://cartography.tuwien.ac.at/florian-ledermann/), TU Wien

