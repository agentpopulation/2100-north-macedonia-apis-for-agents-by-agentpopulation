<p align="center"><img src="assets/banner.svg" width="100%" alt="North Macedonia: 2,158 API endpoints for AI agents. agentpopulation.com."></p>

# North Macedonia API endpoints

**2,158 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 3 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/North_Macedonia_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 2,158.

Selection rule: rows where `country` is `MK` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/North_Macedonia_API_Endpoints_AgentPopulation_part01.csv.gz` | 2,158 |
| `data/North_Macedonia_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/North_Macedonia_API_Services_AgentPopulation.csv` | 3 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| makstat.stat.gov.mk | makstat.stat.gov.mk | 1,746 |
| data.gov.mk | data.gov.mk | 394 |
| repository.uist.edu.mk | repository.uist.edu.mk | 18 |

## Examples

- [Agricultural area by category of use in hectares, by municipalities, acording to](https://makstat.stat.gov.mk/PXWeb/api/v1/en/MakStat/Zemjodelstvo/Arhiva_Zem/275_RastPr_Op_PovrsNtes05_ang.px) · makstat.stat.gov.mk · 2026-12-16
- [Number of active business entities by sectors of activity according to NKD Rev.1](https://makstat.stat.gov.mk/PXWeb/api/v1/en/MakStat/DelovniSubj/AktDelovniSubjekti/125_DelSub_Mk_01DSSeVr_ml.px) · makstat.stat.gov.mk · 2026-12-16
- [Unemployed and inactive persons by gender and main sources of livelihood,annual](https://makstat.stat.gov.mk/PXWeb/api/v1/en/MakStat/PazarNaTrud/PazarTrudRevizija/NeaktivnoNaselenie/053_PazTrud_Mk_NevNeakSpoPolSredZiv_ml.px) · makstat.stat.gov.mk · 2026-12-16
- [Average electricity prices for industry (denars/KWh), until 2016, half-yearly](https://makstat.stat.gov.mk/PXWeb/api/v1/en/MakStat/Ceni/CeniEnergija/ElektricnaEnergija/175_Ene_Mk_CeniEEIndpol_ang.px) · makstat.stat.gov.mk · 2026-12-16
- [Facilities for livestock and poultry, organic fertilizer and other facilities of](https://makstat.stat.gov.mk/PXWeb/api/v1/en/MakStat/Popisi/PopisZemjodelie/MakIndOpstini/MehanizacijaNavodnuvanje/T18-I-O_en.px) · makstat.stat.gov.mk · 2026-12-17

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 2,140, xml 18.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
