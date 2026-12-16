# Netflix Catalog Lakehouse on Azure Databricks

**Azure Data Factory · ADLS Gen2 · Databricks Auto Loader · PySpark · Delta Lake**

This project tracks the composition of the Netflix catalog across countries, genres, and release years. It combines title metadata with cast, director, category, and country records to support analysis of both movies and TV shows.

![Azure Data Factory and Auto Loader ingest catalog files into Bronze. PySpark builds Silver relationships and Gold catalog summaries.](assets/architecture.svg)

## Ingestion architecture

Azure Data Factory copies reference extracts from GitHub into ADLS Gen2. Databricks Auto Loader processes incoming title files incrementally and records ingestion progress in a checkpoint. Both paths feed the Bronze layer, where the original extracts remain available for reprocessing.

## Catalog model

PySpark standardizes dates and text fields in Silver. The title ID links the main catalog to separate sets of people, countries, and genres. A title can have several directors and belong to several genres without changing the grain of the title table.

| Dataset | Grain | Attributes |
|---|---|---|
| Titles | One row per title | Type, release year, date added, maturity rating |
| Credits | One title and contributor per role | Cast member or director |
| Countries | One title and country | Production geography |
| Categories | One title and genre | Content classification |

Movie runtimes and TV season counts use separate numeric fields. This preserves the units behind the source duration values and keeps runtime comparisons specific to films.

## Gold reporting layer

- **Catalog growth** tracks additions by month and content type using the date a title joined the catalog.
- **Release trends** group titles by original release year to show the age distribution of the collection.
- **Geographic coverage** counts distinct titles associated with each production country.
- **Genre mix** compares movie and TV representation within each category.

## Reference

[Netflix Data Engineering Project with Azure Data Factory and Databricks](https://www.youtube.com/watch?v=uc-u_juRg-w) · Ansh Lamba
