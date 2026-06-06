# GDPS Leaflet demo

This small demo loads ECCC GeoMet GDPS layers via WMS into Leaflet with TimeDimension support.

Quick start:

```bash
# from workspace root
python3 -m http.server 8000
# open http://localhost:8000/index.html
```

Notes:
- The demo uses the public GeoMet WMS at https://geo.weather.gc.ca/geomet
- The "Export" button opens a WMS GetMap request for the current map view — you can save the returned image.
- TimeDimension requests times from the WMS service where available.

Serverless / open locally (no server)

- The demo is a single static HTML file and can be opened directly from your filesystem: open `index.html` in your browser (file://.../index.html).
- Caveat: some browsers restrict cross-origin requests from pages loaded with the `file://` protocol. If some WMS or GetFeatureInfo requests fail when opened directly, try one of the following:
	- Use Firefox (best support for file:// cross-origin requests).
	- Start Chrome with file access enabled (for testing only):

```bash
# macOS / Linux (example)
google-chrome --allow-file-access-from-files
```

	- Host the repo via GitHub Pages (push to repo and enable Pages) or use the small local server above — both are secure and reliable.

If you want, I can add a packaged single-file download or attempt a JSON/CAP Datamart fallback for GetFeatureInfo to avoid CORS issues.

GOES-19 (AWS COG) support

- The demo now includes a small UI to paste a GOES‑19 ABI Cloud-Optimized GeoTIFF (COG) URL hosted on AWS and load it into the map.
- COGs require HTTP range requests; most official AWS GOES open-data COGs support this. If the loader fails, try a different COG URL or run the demo from a server (recommended).
- Helpful links to find GOES‑19 COG URLs:
	- AWS Open Data Registry — GOES: https://registry.opendata.aws/noaa-goes/
	- NOAA GOES-19 S3 bucket details: follow the registry link above and inspect prefixes.

Usage:

1. Copy a GOES‑19 COG object URL from the AWS bucket (see links above).
2. Paste it into the "Paste GOES-19 COG URL" field in the demo and click "Load GOES-19 COG".

If you'd like, I can auto-populate the latest GOES‑19 ABI band URLs by querying the AWS index and add a band selector that fetches the most recent frames automatically.
