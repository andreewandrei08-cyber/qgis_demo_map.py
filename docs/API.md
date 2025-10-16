# Public API Documentation

This repository currently exposes a single executable script `qgis_demo_map.py`. The script is intended to be run inside a QGIS Python environment (PyQGIS) and performs a full demo workflow:

- Generates random points near Lviv in EPSG:3857
- Builds 500 m buffers and dissolves them
- Writes the output to a GeoPackage
- Creates a simple map layout and exports a PNG

Because the script is presently implemented as a single, top-level executable without function or class boundaries, there is no importable Python API surface (no public functions or classes). This document specifies the intended public API should you refactor the script into reusable functions. It also documents CLI-style execution and environment requirements.

## Environment
- QGIS 3.22+ with PyQGIS and Processing
- Python that ships with QGIS (recommended)
- Optional: system Python if you set up PyQGIS bindings properly

## CLI Execution
Run the script from within the QGIS Python console, or via `qgis_process` / a QGIS-enabled Python environment. Example pseudo-invocations are shown in `docs/USAGE.md`.

## Intended Modular API (proposed)
Refactor `qgis_demo_map.py` into the following functions for reuse and testing. Names are suggestions and can be adapted to your style. Return values should be QGIS layer objects or file paths where appropriate.

### generate_random_points(extent: QgsRectangle, count: int, crs: str) -> QgsVectorLayer
Generate `count` random points within the given `extent` in the specified CRS.
- **Parameters**
  - `extent`: QGIS rectangle defining bounds (e.g., around Lviv)
  - `count`: number of points to generate
  - `crs`: EPSG code string (e.g., `"EPSG:3857"`)
- **Returns**: a memory vector layer with generated points
- **Example**
```python
points_layer = generate_random_points(lviv_extent_3857, 50, "EPSG:3857")
```

### buffer_features(layer: QgsVectorLayer, distance_m: float, dissolve: bool = True) -> QgsVectorLayer
Create buffer polygons around input features.
- **Parameters**
  - `layer`: input point/line/polygon layer
  - `distance_m`: buffer distance in meters
  - `dissolve`: whether to dissolve the resulting polygons
- **Returns**: a vector layer containing buffers
- **Example**
```python
buffers = buffer_features(points_layer, 500, dissolve=True)
```

### save_to_geopackage(layer: QgsVectorLayer, gpkg_path: str, layer_name: str) -> str
Persist a layer to a GeoPackage.
- **Parameters**
  - `layer`: layer to save
  - `gpkg_path`: destination file path (e.g., `"outputs/demo.gpkg"`)
  - `layer_name`: name for the dataset in the container
- **Returns**: full path to the written GeoPackage
- **Example**
```python
out_path = save_to_geopackage(buffers, "outputs/demo.gpkg", "buffers")
```

### create_simple_layout(map_layers: list[QgsMapLayer], title: str) -> QgsLayout
Build a simple layout with the provided layers and a title.
- **Parameters**
  - `map_layers`: list of layers to display
  - `title`: map title
- **Returns**: a `QgsLayout` object
- **Example**
```python
layout = create_simple_layout([buffers], title="Buffers 500 m (Lviv)")
```

### export_layout_to_png(layout: QgsLayout, png_path: str, dpi: int = 300) -> str
Export the provided layout to a PNG file.
- **Parameters**
  - `layout`: layout to export
  - `png_path`: output PNG file path (e.g., `"outputs/demo.png"`)
  - `dpi`: export resolution
- **Returns**: full path to the PNG
- **Example**
```python
png_file = export_layout_to_png(layout, "outputs/demo.png", 300)
```

## End-to-End Example (proposed, runnable after refactor)
```python
lviv_extent_3857 = QgsRectangle(2600000, 6450000, 2620000, 6470000)  # example
points_layer = generate_random_points(lviv_extent_3857, 50, "EPSG:3857")
buffers = buffer_features(points_layer, 500, dissolve=True)
_ = save_to_geopackage(buffers, "outputs/demo.gpkg", "buffers")
layout = create_simple_layout([buffers], title="Buffers 500 m (Lviv)")
_ = export_layout_to_png(layout, "outputs/demo.png", 300)
```

## Stability and SemVer
- Until the functions above exist in code, there is no guaranteed API stability.
- After refactoring, follow semantic versioning: breaking changes only in major releases.

## Notes
- If you plan to expose this as a small library, place the code in a package directory (e.g., `src/qgis_demo_map/`) and keep the top-level script as a thin CLI wrapper.
