# How to Check Website Availability from Different Countries

[Русский](../ru/check-website-availability.md) · [All guides](README.md)

A website can work for one visitor and fail for another. DNS resolution, routing, CDN behavior and regional policies may all vary. A useful availability test compares independent vantage points instead of relying on a single browser or a successful ping.

## 1. Start with DNS

On Linux or macOS, use `dig` (install it if it is missing):

```bash
dig example.com A +short
dig example.com AAAA +short
dig @1.1.1.1 example.com A +short
dig @8.8.8.8 example.com A +short
```

A records identify IPv4 addresses; AAAA records identify IPv6 addresses. Different answers are not automatically a fault: a CDN may direct users to different edges. Inspect the full DNS response if a resolver returns no address or NXDOMAIN.

## 2. Test the actual HTTP service

```bash
curl -sS -o /dev/null -L --max-redirs 5 --connect-timeout 5 --max-time 20 \
  -w 'HTTP=%{http_code} IP=%{remote_ip} total=%{time_total}s\n' \
  https://example.com/
```

This sends a GET request, follows redirects and reports the final response code. A 200 response confirms an HTTP response, not the health of every feature. A 403 may come from an access policy or a web application firewall. A 503 may originate from the application or an intermediary. A displayed 000 is not an HTTP status: inspect curl's error message to identify the failed stage.

ICMP echo and HTTPS are different tests. An origin can ignore ping while serving pages normally.

## 3. Compare independent networks

Run the same request from a remote server, a mobile network or another connection. If you do not have a remote machine, [IPIR's website availability checker](https://ipir.io/en/availability) is another starting point. Use the same URL and protocol, and compare measurements collected at similar times.

| Observation | Next check |
|---|---|
| Failure in only one network | DNS, routing, local filtering |
| Failure only over IPv6 | AAAA, IPv6 route, CDN configuration |
| Matching 5xx from multiple networks | Application, reverse proxy, server logs |
| HTTP 200 but broken user interface | JavaScript, APIs, assets, authentication |

## 4. Record evidence

Keep the UTC timestamp, test region and network, destination hostname and IP, HTTP status and error message. Remove tokens and private URLs before sharing logs. A single remote measurement does not establish worldwide availability; repeat the checks before drawing conclusions about the scope of an incident.

[About this guide and its publisher](../README.md)
