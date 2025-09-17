# OpenStreetMap Tile Server with Docker
## Step 1: Create Docker Volumes
```
docker volume create osm-data
docker volume create osm-tiles
```
## Step 2: Download the latest india map data 
```
wget https://download.geofabrik.de/asia/india-latest.osm.pbf -O india-latest.osm.pbf

```
## Step 3: Import OSM Data into the Docker Container [for the first time]
```
docker run --rm -it
-v $PWD/india-latest.osm.pbf:/data/region.osm.pbf
-v osm-data:/data/database
-v osm-tiles:/data/tiles
overv/openstreetmap-tile-server import
```
## Step 4: Start the Tile Server 
```
docker-compose up -d
```
##  Step 5: View the Map
- example:
```
http://localhost:8080/#map=12/18.5204/73.8567
```