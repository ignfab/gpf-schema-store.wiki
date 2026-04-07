# ROADMAP

Goal : This project should be replaced by Geoplateforme **API calls providing a keyword-based search engine for collections** (like https://www.data.gouv.fr/api/1/datasets/?q=ecole&page=1&page_size=20) and **detailled schemas for collections** (like Table Schema)

## 0.0.x - PoC

* [x] Scrap GetCapabilities and DescribeFeatureType from https://data.geopf.fr/wfs
* [x] Allow overwrites and completions (`src/data/BDTOPO_V3/batiment.(json|yaml)` with [bdtopoexplorer.ign.fr - batiment](https://bdtopoexplorer.ign.fr/?id_theme=61&id_classe=331) source data)
* [x] Ensure that it improves search at MCP level (see [experiment with MiniSearch on a branch](https://github.com/ignfab/geocontext/blob/07aa15cc6854792df98d014bd40d25c4b981bfb0/src/gpf/wfs.ts#L14-L51))

## 0.1.x - MVP - allow MCP integration

* [x] [#4](//github.com/ignfab/gpf-schema-store/issues/4) - Improve data management to ease change detection and overwrite updates (create unique file for each WFS FeatureType)
* [x] [#5](//github.com/ignfab/gpf-schema-store/issues/5) - Review available data on [data.geopf.fr](http://data.geopf.fr/wfs) and improve filtering to **keep only relevant ones** (remove gpf publication test datasets, local data,...)
* [x] [#6](//github.com/ignfab/gpf-schema-store/issues/6) - Integrate the lightweight search engine (`search(q: string)`) based on MiniSearch from the MCP [ignfab/geocontext](https://github.com/ignfab/geocontext))
* [x] [#8](//github.com/ignfab/gpf-schema-store/issues/8) - Improve logging to avoid problem in the MCP
* [ ] [#6](//github.com/ignfab/gpf-schema-store/issues/6) Add functional tests for the search :

```yaml
- query: "bâtiment"
  expected: ["BDTOPO_V3:batiment","BDCARTO_V5:batiment"]
...
```
* [ ] [#6](//github.com/ignfab/gpf-schema-store/issues/6) Define a first working strategy for the search to match expectations (ponderate between datasets, ...)

## 0.2.x - use more data source

Use more WFS infos :

* [ ] Retrieve keywords from DescribeFeatureType
* [ ] Parse namespace to extract version (`"ADMINEXPRESS-COG.2026"` -> `{"version": "2026"}`)
* [ ] [#16](https://github.com/ignfab/gpf-schema-store/issues/16) Gather more internal metadata. Revisit the first naive metadata extraction.

Integrate validation schemas : 

* [ ] [#14](https://github.com/ignfab/gpf-schema-store/issues/14) for https://www.geoportail-urbanisme.gouv.fr/ ( wfs_sup / wfs_du / wfs_scot )

<!--
How to retrieve infos about "ADMINEXPRESS-COG"?

Notify cartes.gouv.fr team that it could be useful to have an URL like `https://cartes.gouv.fr/api/products/ADMINEXPRESS-COG` to retrieve metadata (and **ensure it doesn't exists for now** before facing ISO 19115 metadata...)
-->

* [ ] [#17](https://github.com/ignfab/gpf-schema-store/issues/17) Retrieve relevant informations from ISO 19115 metadata from https://data.geopf.fr/csw ⚠️ **Tables schema not included in these metadata** ⚠️

<details>
<summary>=>ISO 19115 is not trivial!</summary>

- See [IGNF/validator - doc/metadata.md](https://github.com/IGNF/validator/blob/master/doc/metadata.md) for the model
- See MetadataURL in GetCapabilities for the links :

```bash
curl -sS "https://data.geopf.fr/wfs?SERVICE=WFS&VERSION=2.0.0&REQUEST=GetCapabilities" | xmllint --format - | grep MetadataURL
```

</details>

## Ideas for the next steps

### Prepare Géoplateforme integration

<details>
<summary>
Use abstractions to prepare replacement?
</summary>

- `SearchEngine` <- `MinisearchSearchEngine` / `GpfSearchEngine` ( client for [https://data.geopf.fr/recherche/api/indexes/geoplateforme](https://cartes.gouv.fr/aide/fr/guides-developpeur/tutoriels/gestion-des-index-recherche/index-standard/) )
- `CollectionStore` <- `LocalCollectionStore` (with overwrites) / `GpfApiCollectionStore` ( client for the OGC API Feature )

</details>

* [ ] **Use an existing metamodel (Table Schema or IGN Validator)** instead of [src](src/types.ts) to align with validation requirements (**not required** for now as **an LLM doesn't parse data and doesn't care about model changes**)
* [ ] Illustrate the **expected service at Géoplateforme level** with a **Lightweight REST API** :
    * [x] Get all collections (`/api/collections`) - **too fat** for an LLM (seen on GeoServer implementation)
    * [ ] Get collections by id (`/api/collections/{id}`) - **required to allow the MCP to query features**
    * [ ] Search collection (`/api/collections/search?q={text}`) - **required to allow the MCP to find data**
    * [ ] Get collections by namespace (aka serie) (`/api/collections?namespace=BDTOPO_V3`) - not required for MCP

### Experiment the use an LLM to generate schemas

- Input : data/wfs/{namespace}/{name}.json + document (HTML/PDF)
- Output : data/overwrite/{namespace}/{name}.json (**that can be reviewed / completed**)

### Create a lightweight viewer

* [ ] Display collection grouping by product (personal experiment is available here : https://www.quadtreeworld.net/geekeries/wfs-explorer/)
* [ ] Allow user to **search collection with a form** (as having to use a LLM based tool to find available data is not very eco-friendly...)
