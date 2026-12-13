# FreeWave VPN status

- Last run: 2026-12-13 21:49:08 UTC
- TCP candidates: 486
- Tested through Xray: 486
- Passed real HTTPS request through VLESS: 292
- Failed VLESS test: 194
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 292
- Successful 1024 KiB download tests: 250
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 207.244.243.12:443 | 120 ms | 1.5 ms | 34.10 Mbps | 3/3 | 0.996 |
| 2 | 154.40.137.87:443 | 122 ms | 41.5 ms | 28.38 Mbps | 3/3 | 0.863 |
| 3 | 207.244.243.12:443 | 186 ms | 74.0 ms | 34.23 Mbps | new | 0.851 |
| 4 | 38.128.66.32:52014 | 122 ms | 1.7 ms | 23.26 Mbps | 3/3 | 0.817 |
| 5 | 188.164.248.143:443 | 213 ms | 14.4 ms | 27.36 Mbps | new | 0.749 |
| 6 | 188.164.248.143:443 | 207 ms | 9.9 ms | 26.24 Mbps | new | 0.739 |
| 7 | 66.70.179.198:2053 | 178 ms | 1.8 ms | 21.85 Mbps | 2/2 | 0.703 |
| 8 | 188.164.248.143:443 | 293 ms | 14.6 ms | 26.74 Mbps | new | 0.696 |
| 9 | 38.145.220.193:443 | 169 ms | 0.1 ms | 20.25 Mbps | 5/5 | 0.688 |
| 10 | 45.144.112.55:443 | 219 ms | 6.2 ms | 23.16 Mbps | new | 0.683 |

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
