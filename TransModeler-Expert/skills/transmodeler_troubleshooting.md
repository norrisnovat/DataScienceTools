# TransModeler Troubleshooting Guide

This file contains problem-cause-solution patterns for common issues in TransModeler. Add new patterns as they are discovered during help study and real-world use.

---

## Network Appears as Thin Centerlines Only

**Possible Causes:**
- Network was imported as a GIS overlay instead of network objects
- Lane assignments were not made
- Segment display is turned off in Display Manager

**Checks:**
- Open Display Manager and confirm network layer is set to show lanes
- Inspect link properties to verify lane count is assigned
- Confirm network topology was generated (not just geometry imported)

---

## Connectivity Check Reports Disconnected Links

**Possible Causes:**
- Nodes are not snapped correctly during import
- Links share coordinates but are not topologically connected
- One-way restrictions prevent valid paths

**Checks:**
- Zoom into reported disconnected locations
- Verify node IDs match at both ends of each link
- Check directional attributes (A-B vs B-A)
- Re-import with tighter snapping tolerance if needed

---

## Simulation Runs but No Vehicles Appear

**Possible Causes:**
- Demand matrix is empty or not assigned to the scenario
- No routing paths are defined between origin and destination zones
- Time period mismatch between demand matrix and simulation time

**Checks:**
- Open Demand > OD Setup and confirm matrix has non-zero values
- Verify the scenario references the correct demand matrix
- Check simulation start time matches the demand loading period

---

## Signals Not Working as Expected

**Possible Causes:**
- Phase timing does not match movement assignments
- Conflicting movements are assigned to the same phase
- Signal plan is not activated for the simulation run

**Checks:**
- Review phase and movement table for the intersection
- Confirm signal plan is linked to the scenario
- Run simulation in slow mode and observe phase cycling visually

---

## Import Fails or Produces Distorted Network

**Possible Causes:**
- CRS mismatch between shapefile and project
- Special characters in field names or values
- Geometry errors in the source shapefile

**Checks:**
- Reproject shapefile to match project CRS before importing
- Open the shapefile in QGIS and run geometry validity check
- Strip special characters from attribute fields

---

*Last updated: (auto-updated by agent after each study run)*
