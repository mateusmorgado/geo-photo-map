# Field photos × geology

**See the maps live on my portfolio: [morgado.tech → Field photos × geology](https://morgado.tech/#feldfotos)**
(or open the [web map in ArcGIS Online](https://www.arcgis.com/apps/mapviewer/index.html?webmap=1a563f33274041efbc0cc80272f0ae15) directly)

My geology field-course photos on a map, each one with the rock it was taken on.

`build.py` reads the GPS position of every photo, asks the national geological
survey what lies under that point and writes one GeoJSON point layer for
ArcGIS Online, plus web previews with all metadata removed.

![Pop-up for a photo in Jämtland, Sweden: Seve Nappe Complex on the SGU bedrock map](docs/screenshots/sweden-popup.webp)

| Germany: BGR GÜK250 | Sweden: one bookmark per field trip |
|---|---|
| ![Photo pop-up in Hessen over the BGR GÜK250 geological map](docs/screenshots/hessen-popup.webp) | ![Bookmarks panel and photo points on the SGU bedrock map in Jämtland](docs/screenshots/sweden-bookmarks.webp) |

## How it works

```mermaid
flowchart LR
  P[(Field photos<br/>JPEG with GPS EXIF)] --> B[build.py<br/>Python, Pillow]
  C[courses.json<br/>terms_de_en.json] --> B
  B -->|Germany: ArcGIS REST identify| BGR[BGR GÜK250]
  B -->|Sweden: WMS GetFeatureInfo| SGU[SGU bedrock]
  B --> PV[WebP previews<br/>EXIF removed]
  B --> GJ[photos.geojson<br/>one point per photo]
  PV -->|gcloud storage cp| GCS[(Google Cloud Storage<br/>morgado-geo-photos)]
  GJ -->|hosted feature layer| AGO[ArcGIS Online<br/>web map, Arcade pop-ups]
  GCS -->|img_url, thumb_url| AGO
  AGO --> WEB([morgado.tech<br/>and the web map])
```

1. **Read GPS from EXIF.** Latitude, longitude, altitude and capture date come
   straight from each JPEG (Pillow).
2. **Ask the survey what's underneath.**

   | Country | Geology source | Lookup |
   |---|---|---|
   | Germany | BGR, GÜK250 (1:250 000) | ArcGIS REST `identify` on the stratigraphy and petrography layers |
   | Sweden | SGU, bedrock 1:50 000–1:250 000 | WMS `GetFeatureInfo` on `SE.GOV.SGU.BERGGRUND_NA10` |

   German stratigraphy and rock names are translated with `terms_de_en.json`
   (longest term first, so *Oberjura* wins over *Jura*). SGU already returns
   English lithology and tectonic units.
3. **Write privacy-safe previews.** A 1600 px image and a 480 px thumbnail per
   photo as WebP, saved without EXIF, so no GPS or camera data leaves the machine.
4. **Write `photos.geojson`.** One point per photo with course, region, date,
   altitude, rock, age, unit, source and the image URLs.

The map itself is built in ArcGIS Online: the BGR GÜK250 and SGU bedrock layers
underneath, the photo layer on top, Arcade pop-ups and one bookmark per field trip.

## Run

```
py -3 -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python build.py "C:\path\to\photos"
```

The photo folder holds one subfolder per course; `courses.json` maps each
folder to its course, region and country. A folder named `_not-on-map` is skipped.

Output in `out/`: `photos.geojson` and `previews/large`, `previews/thumb`.

## Upload

The previews are served from the public Cloud Storage bucket `morgado-geo-photos`
(Frankfurt). Each feature carries `img_url` and `thumb_url` pointing there.

```
gcloud storage cp --recursive out\previews\large out\previews\thumb gs://morgado-geo-photos/ --cache-control="public, max-age=31536000" --content-type=image/webp
```

Then upload `out/photos.geojson` to ArcGIS Online as a hosted feature layer.

## Stack

Python (Pillow, requests) · ArcGIS REST and OGC WMS · GeoJSON · ArcGIS Online and Arcade · Google Cloud Storage
