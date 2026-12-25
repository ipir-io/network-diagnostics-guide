# How to Find Your Public IP Address

[Русский](../ru/find-public-ip-address.md) · [All guides](README.md)

The address a remote website observes may differ from the address assigned to your network interface. Home routers, carrier-grade NAT, VPNs and proxies can change the internet exit point. A local interface command and an online IP checker therefore often report different values.

## 1. Check from your browser

Open [IPIR's connection information page](https://ipir.io/en). The address observed by a remote service belongs to the particular browser request. If you use a VPN or proxy, the displayed address may be its exit address rather than your home router's address.

## 2. Check from a terminal

A dedicated external service can report IPv4 and IPv6 separately:

```bash
curl -4 -fsS --max-time 10 https://api.ipify.org; echo
curl -6 -fsS --max-time 10 https://api6.ipify.org; echo
```

The IPv6 request requires a working IPv6 route. A failed request alone does not establish that IPv6 is unavailable; DNS or the external service could be failing. These requests disclose your connection address to the external provider. Your browser and terminal may also use different proxy settings.

## 3. Inspect local interfaces

Linux:

```bash
ip -br addr
ip route
ip -6 route
```

macOS:

```bash
ifconfig
route -n get default
```

The IPv4 ranges `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16` are private address space. `100.64.0.0/10` is shared address space often used by carrier-grade NAT. IPv6 addresses in `fe80::/10` are link-local.

## 4. Why the result may change

- VPN: the destination observes the exit server.
- CGNAT: several subscribers may share a public IPv4 address.
- Dual stack: different destinations may use IPv4 or IPv6.
- Dynamic addressing: an assigned public address can change over time.

If you suspect CGNAT, compare the router's WAN address with the external result while disconnected from a VPN. A difference may indicate another layer of NAT, but does not automatically identify its type.

## 5. Limits of IP-based identification

IP geolocation is approximate and does not reveal a precise home address. An IP address is not a reliable identifier of an individual. Redact your address and irrelevant connection details before sharing troubleshooting screenshots publicly.

[About this guide and its publisher](../README.md)
