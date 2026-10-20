# ROADMAP

Goal : This project should be replaced by Geoplateforme **API calls providing a keyword-based search engine for collections** (like https://www.data.gouv.fr/api/1/datasets/?q=ecole&page=1&page_size=20) and **detailled schemas for collections** (like Table Schema)

The roadmap is tracked with the [GitHub milestones](https://github.com/ignfab/gpf-schema-store/milestones?state=all) :

| Milestone | Status | Description |
|-----------|--------|-------------|
| [0.1.x - MVP](https://github.com/ignfab/gpf-schema-store/milestone/1) | ✅ closed | Allow MCP integration and improve BDTOPO_V3 / BDCARTO_V5 discovery |
| [v0.2.x - New Catalog Model](https://github.com/ignfab/gpf-schema-store/milestone/2) | ✅ closed | New Catalog Model |
| [v0.3.x - Dataset Based Selection](https://github.com/ignfab/gpf-schema-store/milestone/3) | 🚧 in progress | Select the WFS collections from config/datasets.yaml (CSW metadata records) and quick fixes for geocontext |
| [v0.4.x - Schemas from Reference Documentation](https://github.com/ignfab/gpf-schema-store/milestone/7) | 💡 unplanned | Build the schemas from reference documentation outside the WFS (CNIG standards via the GpU validator, INSEE dictionaries...) |
| [v0.5.x - CSW based search](https://github.com/ignfab/gpf-schema-store/milestone/6) | 📋 open | Use the CSW metadata records (datasets, products, notes) to improve the search |
| [v0.6.x - Improve primary key management](https://github.com/ignfab/gpf-schema-store/milestone/8) | 💡 unplanned | Declare the identifier properties (cleabs...) as primary keys via the overwrites and resolve a cleabs to its typename |
| [v0.X - Schema Formats and Viewer](https://github.com/ignfab/gpf-schema-store/milestone/4) | 📋 open | Schema formats and viewer |
| [v0.X - Schema Store Consolidation](https://github.com/ignfab/gpf-schema-store/milestone/5) | 📋 open | Schema Store Consolidation |

## Datasets

The analysis of the candidate datasets to enable is documented in [[Datasets analysis|Datasets-Analysis]].
