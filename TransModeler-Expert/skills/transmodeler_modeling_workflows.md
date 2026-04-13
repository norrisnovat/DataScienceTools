# TransModeler Modeling Workflows

This file contains reusable, practical, step-by-step procedures for common TransModeler tasks. Procedures are derived from the official help documentation and real-world workflows.

---

## Importing a Shapefile Road Network

1. Prepare link and node layers in QGIS or ArcGIS
2. Verify the coordinate reference system (CRS) matches TransModeler's project CRS
3. Clean geometry: remove duplicates, fix topology errors, snap nodes
4. In TransModeler: File > Import > select the shapefile type (links, nodes)
5. Map shapefile fields to TransModeler network attributes
6. Run Check Connectivity after import to verify the network
7. Generate roadway objects (lanes, segments) from imported centerlines
8. Validate signals and connectors
9. Inspect Display Manager to confirm network appears correctly

## Checking Network Connectivity

1. Open the project in TransModeler
2. Go to Tools > Check Connectivity
3. Review the report for disconnected links or nodes
4. Identify isolated subnetworks or dead-end segments
5. Fix issues by adjusting connectors or node positions
6. Re-run Check Connectivity until no critical errors remain

## Assigning Signals to Intersections

1. Identify signalized intersections in the network
2. Select the intersection node
3. Open intersection properties
4. Assign signal timing plan (fixed time or actuated)
5. Define phases, movements, and phase splits
6. Verify green/red/yellow durations sum correctly
7. Run a short simulation to confirm signal behavior visually

## Building a Basic OD Demand Matrix

1. Define traffic zones (TAZs) in the network
2. Go to Demand > OD Setup
3. Create a new OD matrix for the study period
4. Enter or import trip volumes between zone pairs
5. Assign demand matrix to the simulation scenario
6. Verify demand loads using assignment output

---

*Last updated: (auto-updated by agent after each study run)*
