# FreeWave VPN status

- Last run: 2026-12-10 22:56:25 UTC
- TCP candidates: 483
- Tested through Xray: 483
- Passed real HTTPS request through VLESS: 227
- Failed VLESS test: 256
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 227
- Successful 1024 KiB download tests: 210
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 207.244.243.12:443 | 133 ms | 8.9 ms | 38.98 Mbps | 4/4 | 0.991 |
| 2 | 207.244.243.12:443 | 146 ms | 18.8 ms | 34.19 Mbps | 2/2 | 0.889 |
| 3 | 207.244.243.12:443 | 164 ms | 35.6 ms | 29.83 Mbps | 2/2 | 0.787 |
| 4 | 154.40.137.87:443 | 175 ms | 5.8 ms | 27.11 Mbps | 2/2 | 0.757 |
| 5 | 185.95.231.156:443 | 157 ms | 6.8 ms | 23.34 Mbps | 3/3 | 0.728 |
| 6 | 185.95.231.156:443 | 173 ms | 7.7 ms | 22.72 Mbps | new | 0.695 |
| 7 | 159.89.87.21:28190 | 162 ms | 18.8 ms | 21.77 Mbps | 2/2 | 0.688 |
| 8 | 185.95.231.156:443 | 201 ms | 33.7 ms | 23.83 Mbps | 3/3 | 0.664 |
| 9 | 38.125.120.177:443 | 191 ms | 35.1 ms | 23.03 Mbps | 2/2 | 0.661 |
| 10 | 38.145.220.193:443 | 176 ms | 0.4 ms | 19.98 Mbps | new | 0.659 |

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
