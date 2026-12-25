# nsw-transport-analytics
End-to-end real-time NSW public transport analytics using Databricks, PySpark, Medallion Architecture and Power BI.

## Bronze static GTFS ingestion

The Bronze ingestion pipeline reads static Transport for NSW GTFS files from a Unity Catalog Volume and loads them into managed Delta tables using PySpark.

### Implemented features

- Reusable, configuration-driven ingestion function.
- Source file availability validation.
- Preservation of original GTFS field values.
- Batch identifiers and ingestion timestamps.
- Delta Lake storage.
- Record count validation.
- Ingestion audit logging.
- Initial relational data quality checks.

### Source location

`/Volumes/nsw_transport/reference/gtfs_files/static/current`

### Target schema

`nsw_transport.bronze`

### Execution

Run the `02_bronze_static_ingestion` notebook in Databricks using a Unity Catalog-compatible compute resource.

The current implementation loads the latest static feed as a full snapshot. Historical feed versioning and automated orchestration are planned for subsequent stages.
