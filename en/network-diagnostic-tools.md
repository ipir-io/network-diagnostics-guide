# Free Network Diagnostic Tools: A Practical Toolkit

[Русский](../ru/network-diagnostic-tools.md) · [All guides](README.md)

Routine network troubleshooting does not require dozens of applications. A small collection of free tools can identify most common failure stages, provided you understand what each measurement actually represents.

## The toolkit

| Tool | Purpose |
|---|---|
| `dig` / `nslookup` | DNS records and resolver responses |
| `ping` | ICMP reachability, latency and probe loss |
| `traceroute` / `tracert` | Observable intermediate hops |
| `mtr` | Repeated route measurements |
| `curl` | HTTP, TLS, response codes and timing |
| `ss` / `lsof` | Local sockets and listening ports |
| Wireshark | Inspection of traffic you are authorized to capture |
| IPIR | External connection information and website checks |

On Ubuntu, install the basic command-line utilities with:

```bash
sudo apt update
sudo apt install dnsutils iputils-ping traceroute mtr-tiny curl iproute2
```

Several commands are already available on macOS. Windows includes `nslookup`, `ping`, `tracert` and, on modern versions, `curl.exe`. Command-line flags may differ across platforms.

## A useful diagnostic order

```bash
dig example.com A +short
ping -c 4 example.com
traceroute example.com
curl -sS -I --connect-timeout 5 --max-time 20 https://example.com/
```

A failed ping is not a reason to skip the subsequent tests. The last command sends HEAD; if the destination does not support HEAD or handles it differently, repeat with a normal GET and `-o /dev/null`. Packet loss shown only at intermediate MTR hops may reflect rate limiting of ICMP responses rather than forwarding loss.

## When browser tools are useful

On a shared computer or phone, a browser-based test can be easier to start. [IPIR's network tools](https://ipir.io/en) provide a starting point for connection diagnostics, with a separate [website availability page](https://ipir.io/en/availability). For deeper analysis, use local commands, logs and authorized packet captures.

## Documentation and further reading

- [curl manual](https://curl.se/docs/manpage.html)
- [Wireshark documentation](https://www.wireshark.org/docs/)
- [MTR source and instructions](https://github.com/traviscross/mtr)

Keep requests proportionate, test only relevant destinations and remove secrets from shared packet captures. Comparing independent diagnostic methods is usually more informative than a single red or green status indicator.

[About this guide and its publisher](../README.md)
