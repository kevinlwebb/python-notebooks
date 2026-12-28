# Python GeoData

Hands-on **Python geospatial data science** notebooks exploring vector geometries, raster imagery, and urban spatial analysis (including New York City datasets).

## Architecture & Layout

```text
Python-GeoData/
├── Vector.ipynb           # Vector geometry operations (GeoPandas / Shapely)
├── Raster.ipynb           # Raster imagery processing
├── Vector + Raster.ipynb  # Combined vector & raster spatial workflows
├── NYC/                   # New York City geospatial datasets and maps
├── General/               # General geospatial examples
└── requirements.txt
```

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

## License

MIT — see [LICENSE](../LICENSE).
