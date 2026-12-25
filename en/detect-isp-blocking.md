# How to Investigate Possible ISP Blocking

[Русский](../ru/detect-isp-blocking.md) · [All guides](README.md)

If a website works over a mobile connection but fails on home broadband, that is a reason to investigate, not proof of censorship or ISP blocking. DNS problems, routing faults, IPv6 failures, CDN policies and origin-side restrictions can look similar.

## 1. Rule out the device

Open the exact same URL in another browser and on another device connected to the same network. Then try an independent mobile network. Record the precise error: name resolution failures, timeouts, resets and HTTP 403 responses happen at different stages.

## 2. Compare DNS results

```bash
dig example.com A
dig @1.1.1.1 example.com A
dig @8.8.8.8 example.com A
```

Inspect the status, ANSWER section and resolver address. NXDOMAIN from one resolver and a valid response from another could indicate filtering, misconfiguration or cached data. Plain DNS requests to external resolvers can also be intercepted, so they are not always independent controls.

## 3. Identify the failing layer

```bash
curl -v --connect-timeout 5 --max-time 20 https://example.com/ -o /dev/null
traceroute example.com
```

Curl's verbose output shows connection attempts, TLS negotiation and HTTP headers. Certificate errors can be caused by an incorrect device clock, server configuration or an intermediary TLS proxy. Do not disable certificate validation to turn a failed test into a successful one. Missing traceroute replies do not necessarily indicate that the route is broken.

## 4. Obtain an external observation

Compare your local result with an independent test using [IPIR's availability tool](https://ipir.io/en/availability) or your own remote server. If remote access succeeds but the local request repeatedly fails, the fault may be somewhere between your network and the website. Origin-side regional restrictions remain possible.

| Finding | Possible explanation |
|---|---|
| Unexpected DNS record | Filtering, caching or resolver error |
| TCP timeout | Packet loss, filter, routing or server issue |
| HTTP 451 | Response indicating legal restrictions |
| HTTP 403 | WAF rule, access policy or authentication |

## 5. Confirm before assigning blame

Collect multiple measurements across devices and networks, noting timestamps and providers. Compare findings with statements from the operator, website owner and official notices where available. A single failed request is not sufficient evidence to identify a specific blocking mechanism.

[About this guide and its publisher](../README.md)
