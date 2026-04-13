# Example: Importing a Road Network into TransModeler

## Scenario

Importing a road network originally built in QGIS for a mid-sized urban area. The network includes links (centerlines) and nodes (intersections). The goal is to produce a simulation-ready TransModeler network.

## Inputs

- `links.shp` — road centerlines with attributes: road name, speed limit, number of lanes, direction
- `nodes.shp` — intersection points with attributes: node ID, signal flag
- Coordinate system: WGS84 UTM Zone 14N (EPSG:32614)

## Steps Taken

1. Opened QGIS and verified geometry validity for both shapefiles (no self-intersections, no duplicate nodes)
2. Confirmed CRS matches TransModeler project setting (UTM Zone 14N)
3. In TransModeler: File > Import > Network from GIS
4. Selected `links.shp`, mapped fields:
   - Name → Road Name
   - Lanes → Number of Lanes
   - Speed → Posted Speed
   - OneWay → Direction flag
5. Selected `nodes.shp`, mapped fields:
   - NodeID → Node ID
   - Signal → Signalized flag
6. Ran Tools > Check Connectivity — found 3 disconnected segments
7. Fixed disconnected segments by adjusting node positions in the editor
8. Re-ran Check Connectivity — no errors
9. Generated roadway objects from centerlines
10. Visually confirmed lane display in Display Manager

## Result

A fully connected network with lanes, nodes, and signal flags ready for signal timing assignment and demand loading.

## Lessons Learned

- Always run a geometry check in QGIS before importing
- Snapping tolerance should match the precision of the node coordinates
- The OneWay field must be exactly 1, -1, or 0 — text values cause silent import failures
