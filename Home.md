Burp Exporter is a Burp Suite extension that continuously exports settings, sitemap, issues, and traffic into index databases to support agentic penetration testing and research.

## Quick Start

Recommended first-run flow:

1. Download the latest jar from [Releases](https://github.com/AnomalousVectors/burp-exporter/releases).
2. Load Extension and go to the new *Exporter* tab.
3. Go to the *Config* tab.
4. Walk through the config from top to bottom. Mouse-over items for tooltips.
    - The Default config will export everything, but *Repeater Tabs*.
    - *Destinations* will require custom configuration.
    - Optionally, use the *Test Connection* button to validate connectivity and auth before starting export.
5. Click the *Start* button to create required indexes and begin exporting.
    - Once the running status indicator turns green, exporter is running.
    - Go to the *Log* tab for status and errors. Watching at *WARNING* level is insightful.
    - View the *Stats* panel for histograms and metrics. Watching the *Database Counts* card and *Misc Stats/Overview* table is insightful.



## Documentation in this wiki

- **[Config Panel](Config-Panel)** - Setup and run export
- **[Log Panel](Log-Panel)** - Status and errors
- **[Stats Panel](Stats-Panel)** - Counts, throughput, Overview / Traffic Spill, Database Capacity
- **[Reference](Reference)** - Troubleshooting and deeper detail
- **[Contributor Guide](Contributor-Guide)** - Build, test, and internals

For a Dockerized OpenSearch destination stack, see the [OpenSearch wiki](https://github.com/AnomalousVectors/opensearch/wiki).