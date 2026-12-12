# FreeWave VPN status

- Last run: 2026-12-12 09:46:16 UTC
- TCP candidates: 462
- Tested through Xray: 462
- Passed real HTTPS request through VLESS: 242
- Failed VLESS test: 220
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 242
- Successful 1024 KiB download tests: 188
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 38.145.220.193:443 | 125 ms | 0.6 ms | 28.66 Mbps | new | 0.928 |
| 2 | 38.145.220.193:443 | 122 ms | 1.2 ms | 28.11 Mbps | 2/2 | 0.923 |
| 3 | 38.145.220.193:443 | 120 ms | 2.4 ms | 26.96 Mbps | new | 0.904 |
| 4 | 18.144.176.31:443 | 167 ms | 1.8 ms | 23.92 Mbps | 3/3 | 0.779 |
| 5 | 18.144.176.31:443 | 169 ms | 0.8 ms | 23.56 Mbps | 2/2 | 0.771 |
| 6 | 18.144.176.31:443 | 178 ms | 2.9 ms | 23.32 Mbps | 2/2 | 0.756 |
| 7 | 38.128.66.32:52014 | 175 ms | 2.9 ms | 21.93 Mbps | 2/2 | 0.732 |
| 8 | 185.95.231.156:443 | 180 ms | 1.1 ms | 19.71 Mbps | new | 0.687 |
| 9 | 207.244.243.12:443 | 194 ms | 13.2 ms | 20.72 Mbps | 2/2 | 0.686 |
| 10 | 185.95.231.156:443 | 181 ms | 1.7 ms | 19.68 Mbps | 3/3 | 0.685 |

## Subscription files

- freewave-vless.txt — nodes passing two independent HTTPS probes through Xray
- freewave-best.txt — the single highest-ranked VLESS key for clients that import one key
- freewave-best-base64.txt — Base64 version of the single best key
- freewave-fast.txt — top 25 by relative score
- freewave-fast-base64.txt — Base64 version of the top 25
- freewave-vless-base64.txt — Base64 version of validated nodes
- freewave-albania.txt — validated nodes whose endpoint IP geolocates to Albania (AL)
- freewave-albania-base64.txt — Base64 version of the Albania-only feed
- freewave-tcp.txt — preliminary TCP-only candidates
- metrics.json — detailed test results and rolling reliability scores
- history.json — last 10 scan outcomes per hashed node identifier; contains no VLESS links

> Measurements are from GitHub Actions, not from your phone. Your ISP,
> country, route, time of day, and client settings can change the result.
> The small download test is a snapshot, not a sustained-speed or unlimited-traffic guarantee.
> Two successful HTTPS probes verify two HTTPS destinations through the VLESS tunnel at test time;
> they do not prove all sites/apps, UDP support, privacy, or future uptime.
> Ranking weights: 55% measured download rate, 30% median HTTPS latency, 15% latency stability (median absolute deviation).
> After two observations, a rolling reliability multiplier gently penalizes nodes that repeatedly fail; new nodes are not penalized.
> Reliability history covers at most the last 10 scans and stores SHA-256 identifiers, not VLESS credentials.
> Latency is the median of successful independent HTTPS probes; at least three must pass.
> Download rate uses curl's measured average transfer rate from a 1 MiB probe, not first-byte latency.
> Public nodes are third-party infrastructure and may log metadata or disappear.
