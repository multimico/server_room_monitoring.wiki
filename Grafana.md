# Overview

## What it does:

Grafana is used to visualize the data stored in InfluxDB. It's really helpful for checking trends and making nice dashboards.

## How it is setup:

```yaml
image: grafana/grafana:latest
environment:
  - GF_SECURITY_ADMIN_USER=${GRAFANA_USERNAME}
  - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
volumes:
  - grafana-storage:/var/lib/grafana
  - ./grafana-provisioning/:/etc/grafana/provisioning
  - ./grafana-provisioning/custom.ini:/etc/grafana/grafana.ini
```
* The admin username and password are defined through environment variables **(GRAFANA_USERNAME, GRAFANA_PASSWORD)**.
* Dashboards, data sources, and general settings are provisioned through mounted configuration files.

## Provisioning in Grafana

Provisioning in Grafana allows dashboards, data sources, and other settings to be automatically loaded from configuration files at startup. This is especially useful to keep things consistent between deployments and to make sure nothing gets lost.

In this setup, the dashboard was originally created using the Grafana web interface. After everything was configured and working, the dashboard was exported as JSON and saved to a provisioning folder. This allows Grafana to reload it automatically if restarted or redeployed.

The provisioning directory has the following structure:

```vbnet
grafana-provisioning/
├── dashboards/
│   └── serverroom_temp.json
└── custom.ini
```

* serverroom_temp.json: The full exported dashboard file showing temperature and humidity trends in the server room.

* custom.ini: Used to customize server-level settings such as domain configuration.

**The serverroom_temp.json dashboard includes various visual elements like:**

* A gauge panel for real-time temperature.

* A gauge for humidity.

* A text panel with a Markdown description of the setup.

* A timeseries chart showing temperature changes over time.

* A stat panel showing average values.

This method ensures that all dashboard configurations are version-controlled and recoverable.


### Grafana is accessible via:
https://grafana-dlp.esi.li

Once logged in, the dashboard should be available immediately thanks to the provisioning process.

## Provisioning Without the Web UI

Grafana provisioning also supports a workflow where dashboards and data sources are defined entirely through files—without creating anything manually in the web interface. This is especially useful for reproducibility and automation (e.g., in Docker setups or CI/CD pipelines).

### To set up a dashboard without the UI:

Create a dashboard JSON file:
This file contains the full configuration of the dashboard (panels, queries, layout, etc.). It can be exported from Grafana or written manually.

Place the JSON file into the provisioning folder:
For example, place it in grafana-provisioning/dashboards/.

Define a provisioning config (dashboards.yml):
This file tells Grafana where to look for dashboard JSON files.

Here is a **example** how this file would look like: 

```yaml
apiVersion: 1
providers:
  - name: 'default'
    folder: 'Provisioned Dashboards'
    type: file
    disableDeletion: false
    updateIntervalSeconds: 10
    options:
      path: /etc/grafana/provisioning/dashboards
```

Start Grafana:
On startup, Grafana reads the dashboards.yml and loads any dashboards found in the specified directory.

With this method, dashboards are version-controlled and automatically available, making the deployment process cleaner and more reliable—especially in environments where rebuilding from scratch is common.

For fruther informations of provision [follow this link](https://grafana.com/docs/grafana/latest/administration/provisioning/)
