# Overview
## What it does

Prometheus is an open-source monitoring and alerting tool. It is designed to collect metrics from configured targets at given intervals, evaluate rule expressions, display the results, and trigger alerts if certain conditions are met.

In this project, Prometheus is used to collect metrics. It works well together with Grafana, which can use Prometheus as a data source for visualization.
Prometheus reads its configuration from a file called prometheus.yml, where the scrape intervals and targets (services to monitor) are defined. 

### Notes

Prometheus stores time-series data in its own local storage.

It provides a web UI at http://<your-server>:9090 where you can run queries using PromQL (Prometheus Query Language).

It **doesn’t use HTTPS out of the box**, but Caddy is used as a reverse proxy to secure it (e.g., https://prometheus-dlp.esi.li/).

## List of the metrics and what they show: 

https://blog.alexellis.io/prometheus-nodeexporter-rpi/#:~:text=Explore%20the%20metrics&text=If%20everything%20worked%20correctly%20you,Status%20%2D%3E%20Targets%22%20menu.&text=You%20can%20now%20open%20up,will%20be%20around%200%20bytes.&text=This%20will%20start%20reading%20every,to%20change%20the%20time%20window.&text=This%20will%20pull%20several%20tens%20of%20megabytes%20down%20from%20the%20Internet.&text=Note%20on%20newer%20versions%20of,Checking%20on%20disk%20space