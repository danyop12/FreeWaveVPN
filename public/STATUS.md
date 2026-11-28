# FreeWave VPN status

- Last run: 2026-11-28 20:14:20 UTC
- TCP candidates: 413
- Tested through Xray: 413
- Passed real HTTPS request through VLESS: 149
- Failed VLESS test: 264
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 149
- Successful 1024 KiB download tests: 113
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 159.89.87.21:28190 | 73 ms | 6.3 ms | 50.19 Mbps | 3/3 | 0.933 |
| 2 | 169.40.42.202:443 | 92 ms | 10.2 ms | 44.58 Mbps | 2/2 | 0.820 |
| 3 | 169.40.42.231:443 | 149 ms | 25.6 ms | 45.36 Mbps | 4/4 | 0.746 |
| 4 | 169.40.42.90:443 | 161 ms | 8.8 ms | 42.94 Mbps | 2/2 | 0.725 |
| 5 | 169.40.42.202:443 | 207 ms | 15.9 ms | 44.17 Mbps | 3/3 | 0.710 |
| 6 | 185.95.231.156:443 | 112 ms | 19.8 ms | 37.63 Mbps | 3/3 | 0.701 |
| 7 | 169.40.42.168:443 | 178 ms | 47.2 ms | 42.14 Mbps | 2/2 | 0.681 |
| 8 | 169.40.42.74:443 | 125 ms | 21.2 ms | 34.23 Mbps | 3/3 | 0.648 |
| 9 | 169.40.42.90:443 | 215 ms | 11.5 ms | 35.00 Mbps | 3/3 | 0.610 |
| 10 | 169.40.42.90:443 | 212 ms | 6.4 ms | 33.34 Mbps | 4/4 | 0.596 |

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
