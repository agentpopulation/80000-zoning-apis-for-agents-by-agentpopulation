<p align="center"><img src="assets/banner.svg" width="100%" alt="Zoning: 80,031 API endpoints for AI agents. agentpopulation.com."></p>

# Zoning API endpoints

**80,031 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 8,921 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Zoning_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 80,031.

Selection rule: rows whose title contains one of these words: `zoning, zone, zones, zonage`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Zoning_API_Endpoints_AgentPopulation_part01.csv.gz` | 80,031 |
| `data/Zoning_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Zoning_API_Services_AgentPopulation.csv` | 8,921 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ogc.geo-ide.developpement-durable.gouv.fr | ogc.geo-ide.developpement-durable.gouv.fr | 4,339 |
| ArcGIS organization BLh71157WcIevurr | services8.arcgis.com | 415 |
| maps2.dcgis.dc.gov | maps2.dcgis.dc.gov | 407 |
| ArcGIS organization tuxY7TQIaDhLWARO | services6.arcgis.com | 393 |
| maps.etcog.org | maps.etcog.org | 383 |
| ArcGIS Urban Team (ArcGIS Online) | services8.arcgis.com | 361 |
| gis.ecan.govt.nz | gis.ecan.govt.nz | 324 |
| FAMIS (ArcGIS Online) | services.arcgis.com | 323 |
| ArcGIS organization vQ3OYhyPnynK3Zqb | services3.arcgis.com | 317 |
| px.luke.fi | px.luke.fi | 301 |

## Examples

- [Enterprise Zones](https://data.richmondgov.com/resource/4isz-qcfi.json?$limit=5) · data.richmondgov.com · 2026-12-16
- [Land Use Zoning Under Ministerial Review](https://services-eu1.arcgis.com/33tCl0taHHdVAN9O/arcgis/rest/services/AdoptedCDP_MinisterialReviewAshbourne/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Meath County Council (ArcGIS Online) · 2026-12-19
- [Guyana Exclusive Economic Zone](https://services5.arcgis.com/Zhyp002MmHr1lYMW/arcgis/rest/services/Guyana_Environmental_Assessment_Tool_Web_Map_WFL1/FeatureServer/49/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Environmental Protection Agency Guyana (ArcGIS Online) · 2026-12-19
- [TOD Zones](https://services1.arcgis.com/67LSIn5CxTeTDnwV/arcgis/rest/services/MmTSC_Tool_Layers/FeatureServer/9/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 67LSIn5CxTeTDnwV · 2026-12-20
- [FN/Peoria\_Citizenserve / Zoning](https://gis.peoriaaz.gov/arcgis/rest/services/FN/Peoria_Citizenserve/MapServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.peoriaaz.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 72,909, xml 5,304, geojson 1,581, csv 237.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
