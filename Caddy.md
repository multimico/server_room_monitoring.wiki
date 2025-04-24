# Overview

## What is Caddy:

Caddy is a modern web server that acts as a reverse proxy for the other services in this project. It handles incoming HTTPS requests and forwards them to the correct container (like InfluxDB, Grafana, or Prometheus). One of the main benefits of using Caddy is that it can automatically fetch and renew **Let's Encrypt SSL certificates**, making HTTPS setup really simple.
As the Caddy documentation explains: 

_Caddy is the first and only web server to use HTTPS automatically and by default._
_Automatic HTTPS provisions TLS certificates for all your sites and keeps them renewed. It also redirects HTTP to HTTPS for you! Caddy uses safe and modern defaults -- no downtime, extra configuration, or separate tooling is required._

You can read more about **Let's Encrypt SSL certificates** [here](https://letsencrypt.org/)

Also, follow this [link](https://caddyserver.com/docs/automatic-https?utm_source=chatgpt.com) to read more about Caddy. 

## Set up:
Caddy reads its configuration from a file called **Caddyfile**, which defines how incoming requests should be routed.
Each **reverse_proxy** line tells Caddy to forward requests for a specific domain to the corresponding Docker container inside the internal network.
All traffic is automatically secured with HTTPS using Let’s Encrypt.
The email is used for SSL certificate registration.
The dummy :80 block is required by Caddy, even if nothing is configured for HTTP.

If you want to learn how a Caddyfile should be setup, [here](https://caddyserver.com/docs/caddyfile-tutorial) is a good starting point. 

Caddy makes it possible to access the services from outside the server using clean and secure URLs like:

https://grafana-dlp.esi.li/

https://influxdb-dlp.esi.li/

https://prometheus-dlp.esi.li/

For this project, the domain **esi.li** was created to represent the server’s IP address. This domain was set up for ease of access and secure communication within a protected school network, allowing external access to these services while maintaining internal security. The domain helps to mask the actual IP address, providing a more user-friendly and secure way to access the services without exposing direct IP addresses or ports.


