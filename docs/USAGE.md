# Usage and Examples

This repository provides a PyQGIS demo script that generates random points around Lviv (EPSG:3857), buffers them by 500 meters with dissolve, writes to a GeoPackage, and exports a simple map layout to PNG.

At present, `qgis_demo_map.py` is a top-level script and not structured as an importable library. The examples below show how to run it and how a future refactor would enable finer-grained use.

## Running inside QGIS Desktop
1. Open QGIS 3.22+
2. Open the Python Console (Plugins → Python Console)
3. Load the script and execute it in the console, or run via Processing if you convert it into a model/script tool.

## Running via qgis_process (headless)
If you refactor the code into functions and wrap with a small CLI, you could run it in a headless environment using QGIS tools or `python` with PyQGIS environment properly set up.

```bash
# Example placeholder – actual command depends on your wrapper
python qgis_demo_map.py --count 50 \
  --extent 2600000 6450000 2620000 6470000 \
  --crs EPSG:3857 \
  --buffer 500 \
  --gpkg outputs/demo.gpkg \
  --png outputs/demo.png
```

## Expected Outputs
- GeoPackage at `outputs/demo.gpkg` with at least one layer (e.g., `buffers`)
- PNG image at `outputs/demo.png`

## Troubleshooting
- Ensure QGIS Python is on `PYTHONPATH` if running outside QGIS Desktop
- Verify Processing plugin is available if you rely on processing algorithms
- Check CRS: operations assume meters when you pass 3857

## Next Steps
- Refactor the monolithic script into reusable functions as proposed in `docs/API.md`
- Add a minimal CLI wrapper (e.g., `argparse`) to expose parameters
- Add tests that run with a PyQGIS-enabled CI image
