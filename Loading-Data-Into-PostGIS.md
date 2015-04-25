Let's get some simple geospatial data and load it into PostGIS.

0. First, make sure that PostgreSQL and PostGIS are installed, and that `shp2pgsql` is on your path (or you know where to find it).

1. Download census blocks for your favorite county

    - Visit https://www.census.gov/geo/maps-data/data/tiger-line.html and browse to [2010 TIGER/Line Shapefiles](https://www.census.gov/geo/maps-data/data/tiger-line.html)
    - Use the web interface to download 2010 blocks for a county of you choice
    - Will download as a .zip containing a .shp and other files -- keep them together.

2. Load blocks to database using shp2pgsql

    `shp2pgsql -s 4269 ~/Downloads/tl_2010_27131_tabblock10/tl_2010_27131_tabblock10.shp > psql`

3. View loaded data in QGIS or MapBox Studio