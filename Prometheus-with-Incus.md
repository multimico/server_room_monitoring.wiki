# Incus Metrics Setup - Quick Reference Guide
## Overview
Configure Incus to expose metrics on port 8444 and access them remotely from another server using authenticated curl requests.
## Steps
### On the Incus Server (1180)

1. Enable metrics endpoint:
_To expose only the metrics API endpoint on the 8444 port, enter the following command:_
```bash
incus config set core.metrics_address ":8444"
```

2. Generate client certificates for authentication:
```bash
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:secp384r1 -sha384 -keyout metrics.key -nodes -out metrics.crt -days 3650 -subj "/CN=metrics.local"
```

3. Add certificate to Incus trusted certificates:
```bash
incus config trust add-certificate metrics.crt --type=metrics
```

**This step needs to be repeded for all host machines**

### On the Monitoring Server (1163)

4. Test connectivity with ping:
```bash
ping clt-lab-n-1180.zhaw.ch
```
5. Test port connectivity:
```bash
nc -zv clt-lab-n-1180.zhaw.ch 8444
```
6. Copy certificates manually from 1180 to 1163:
**Needs to be done just once**

On 1180 server, display certificates:
```bash
cat ~/metrics.crt
cat ~/metrics.key
```
On 1163 server, create certificate files:
```bash
cat > metrics.crt << 'EOF'
# Paste certificate content here
EOF

cat > metrics.key << 'EOF'
# Paste key content here
EOF

chmod 600 ~/metrics.key
```

7.Test curl (will return "# EOF" without running instances):
```bash
curl --cert metrics.crt --key metrics.key -k https://clt-lab-n-1180.zhaw.ch:8444/1.0/metrics
```
### Back on Incus Server (1180) - Create VM for Metrics

8. Check available networks:
```bash
incus network list
```

9. Create a VM to generate metrics:
```bash
# with network
incus launch images:ubuntu/22.04 monitoring --network networkname

# with profile
incus launch images:ubuntu/22.04 monitoring --profile profilename
```

### Final Test on Monitoring Server (1163)

10. Curl metrics endpoint (now with actual metrics):
```bash
curl --cert metrics.crt --key metrics.key -k https://clt-lab-n-1180.zhaw.ch:8444/1.0/metrics
```


### Important Notes

* Metrics are only generated when instances (VMs or containers) are running
* The -k flag skips SSL certificate verification (use proper CA certs in production)
* Keep the .key file secure with chmod 600
* Metrics are in Prometheus format, ready for scraping

### Troubleshooting

* If you get "# EOF" only: No instances are running
* If connection refused: Check connectivity with ping and nc
* If authentication error: Verify certificates are correctly copied and trusted
