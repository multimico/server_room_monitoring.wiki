# Overview

## What is InfluxDB and how is it used here: 

InfluxDB is a time-series database used for storing temperature data collected by the Raspberry Pi 4, of which the setup can be found in the [server_room_temperature](https://github.com/multimico/server_room_temperature.git) repository. The container initializes with a default user, organization, bucket, and token. This setup allows external devices to push time-series data to the database securely and reliably.

### Initialization Process
When the InfluxDB container starts for the first time, it automatically initializes the database using environment variables defined in the docker-compose.yml file. This process is triggered by setting:

```bash
DOCKER_INFLUXDB_INIT_MODE=setup
```

### Here is  what happens during the first initialization:

1. User Creation:
A new admin user is created using the values provided in the following environment variables:

```bash
DOCKER_INFLUXDB_INIT_USERNAME=adlsdlp13
DOCKER_INFLUXDB_INIT_PASSWORD=multimico13
```

Organization and Bucket
The container creates:

An organization called **gs**

A bucket named **server_room**, where time-series data will be stored

These are set by:

```bash
DOCKER_INFLUXDB_INIT_ORG=gs
DOCKER_INFLUXDB_INIT_BUCKET=server_room
```

Admin Token
An API token with full access to the bucket and organization is created:

```bash
DOCKER_INFLUXDB_INIT_ADMIN_TOKEN=example_token
```

This token is later used by external clients like the Raspberry Pi to authenticate and push data to InfluxDB.

Persistent Volumes
The following volumes are mounted to ensure data and configuration persist between container restarts:

```bash
influxdb-data:/var/lib/influxdb2
influxdb-config:/etc/influxdb2
```

Access
The InfluxDB instance is exposed via HTTPS through a Caddy reverse proxy. It can be accessed at:

https://influxdb-dlp.esi.li

It's important that the client (like the Raspberry Pi 4) uses the token, when writing to the database. 