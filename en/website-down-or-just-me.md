# Is a Website Down or Is It Just Me?

[Русский](../ru/website-down-or-just-me.md) · [All guides](README.md)

When a website stops loading, identify the scope before restarting services or changing DNS settings. The fault may be in the browser, local network, DNS, CDN or origin server. These checks do not require access to the website's infrastructure unless you own it.

## 1. Determine the scope

Open another known website. If everything fails, check your internet connection. If only one destination fails, try a different browser and mobile connection. Multiple devices on the same Wi-Fi may still share the same router and resolver, so this alone is not an independent test.

## 2. Inspect HTTP status and timing

```bash
curl -sS -o /dev/null --connect-timeout 5 --max-time 20 \
  -w 'HTTP=%{http_code}\nDNS=%{time_namelookup}s\nTCP=%{time_connect}s\nTLS=%{time_appconnect}s\nTTFB=%{time_starttransfer}s\nTOTAL=%{time_total}s\n' \
  https://example.com/
```

Curl timing fields are cumulative from the start of the operation. For a direct HTTPS connection, subtract TCP time from TLS time to approximate the handshake duration. Subtract TLS time from TTFB to approximate the interval between a secure connection and the first response byte, including request transmission. This is not pure backend execution time.

| Status | Meaning |
|---|---|
| 2xx | Successful HTTP response |
| 3xx | Redirect; inspect Location |
| 4xx | Request or access rejected |
| 502/504 | Gateway-to-upstream problem |
| 503 | Temporarily unavailable |
| 000 | No HTTP response; inspect curl's error |

## 3. Compare an outside result

Use [IPIR to check website availability](https://ipir.io/en/availability) and compare the result with your local test. For a critical incident, confirm from another independent network as well. A healthy homepage does not guarantee that authentication, checkout or APIs work.

## 4. If you operate the website

Inspect reverse proxy and application logs, disk space, memory and load. On a Linux Docker host, useful first checks include:

```bash
docker compose ps
docker compose logs --tail=100
df -h
free -h
```

Avoid restarting every service before preserving evidence. When the failure is reproducible from multiple networks and logs identify a failing component, fix that component and repeat the original test.

[About this guide and its publisher](../README.md)
