Burp Exporter is a Burp Suite extension that continuously exports settings, sitemap, issues, and traffic into index databases to support agentic penetration testing and research.

## Quick Start

Recommended first-run flow:

1. Load Extension and go to the new Exporter tab.
2. Go to the Config tab.
3. It is conceptually easiest to walk through the config from top to bottom.
4. Most defaults are OK, but **Destinations** will require custom configuration.
5. Optionally, use the **Test Connection** button to validate connectivity and auth before starting export.
6. Use **Export Config** if you want a durable file copy of the current non-secret configuration.
7. Use **Start** to create required indexes and begin exporting.
8. Once the running status indicator turns green, exporter is running.
9. View the **Log** panel for status and errors.
10. View the **Stats** panel for histograms and metrics.



## Documentation in this wiki

- **[Config Panel](Config-Panel)** - Setup and run export
- **[Log Panel](Log-Panel)** - Status and errors
- **[Stats Panel](Stats-Panel)** - Counts, throughput, Overview / Traffic Spill, Database Capacity
- **[Reference](Reference)** - Troubleshooting and deeper detail
- **[Contributor Guide](Contributor-Guide)** - Build, test, and internals

For a Dockerized OpenSearch destination stack, see the [OpenSearch wiki](https://github.com/AnomalousVectors/opensearch/wiki).