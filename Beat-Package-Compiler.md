Beat Package Compiler is used by [ElastiBuild](ElastiBuild) to produce Windows Installer packages for [Elastic Beats](https://www.elastic.co/products/beats). Beats is the platform for single-purpose data shippers. They send data from hundreds or thousands of machines and systems to Logstash or Elasticsearch.

### Supported Beats:
  - [Auditbeat](https://www.elastic.co/products/beats/auditbeat) - Audit the activities of users and processes on your system
  - [Filebeat](https://www.elastic.co/products/beats/filebeat) - Filebeat sends log files to Logstash or directly to Elasticsearch
  - [Heartbeat](https://www.elastic.co/products/beats/heartbeat) - Ping remote services for availability and log results to Elasticsearch or send to Logstash
  - [Metricbeat](https://www.elastic.co/products/beats/metricbeat) - Metricbeat is a lightweight shipper for metrics
  - [Packetbeat](https://www.elastic.co/products/beats/packetbeat) - Packetbeat analyzes network traffic and sends the data to Elasticsearch
  - [Winlogbeat](https://www.elastic.co/products/beats/winlogbeat) - Winlogbeat ships Windows event logs to Elasticsearch or Logstash

### Notes:
- MSI Upgrade Codes are generated using UUID v5 from *canonical* `{beatname}`. Canonical name treats `winlogbeat` and `winlogbeat-oss` as the same beat for upgrade purposes.
- Configuration files (.yml), Kibana dashboards, security and monitoring modules, etc are installed into `%ProgramData%\Elastic\Beats\{beatname}` directory.
- Beats that support running as Windows Service are registered as such. Service will **not** be started automatically after installation finishes, because configuration file likely lacks proper host information for elasticsearch. Installer puts an example configuration file `{beatName}.example.yml` in the data directory. Please copy this example file to `{beatName}.yml` and make changes according to your environment. Once `{beatName}.yml` is created, user can start the Beat Windows service and configure from your favorite shell. Another option is to manually edit the configuration file to point Beats to an Elasticsearch cluster. 
- When running as a Windows Service, Beats will create their `logs` and `data` directories in the location mentioned above.
- [Packetbeat](https://www.elastic.co/products/beats/packetbeat) requires libpcap-compatible library installed before starting the service per [Installation Guide](https://www.elastic.co/guide/en/beats/packetbeat/current/packetbeat-installation.html).

### Known Issues:
See [Known Issues](Known-Issues) page.