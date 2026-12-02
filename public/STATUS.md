# FreeWave VPN status

- Last run: 2026-12-02 02:43:14 UTC
- TCP candidates: 488
- Tested through Xray: 488
- Passed real HTTPS request through VLESS: 337
- Failed VLESS test: 151
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 337
- Successful 1024 KiB download tests: 287
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 38.145.220.193:443 | 62 ms | 7.2 ms | 62.08 Mbps | 2/2 | 0.925 |
| 2 | 216.106.185.158:443 | 50 ms | 2.8 ms | 44.32 Mbps | new | 0.835 |
| 3 | 18.144.176.31:443 | 128 ms | 2.5 ms | 52.02 Mbps | 2/2 | 0.725 |
| 4 | 216.106.185.158:443 | 113 ms | 4.6 ms | 50.61 Mbps | new | 0.724 |
| 5 | 15.204.97.219:23576 | 89 ms | 4.2 ms | 41.73 Mbps | new | 0.680 |
| 6 | 15.204.97.206:23576 | 100 ms | 10.7 ms | 41.82 Mbps | new | 0.655 |
| 7 | 18.144.176.31:443 | 129 ms | 2.6 ms | 41.99 Mbps | new | 0.635 |
| 8 | 15.204.97.216:23576 | 97 ms | 9.2 ms | 28.59 Mbps | new | 0.544 |
| 9 | 205.186.112.19:443 | 78 ms | 5.6 ms | 20.43 Mbps | new | 0.512 |
| 10 | 205.186.112.19:443 | 89 ms | 2.0 ms | 16.03 Mbps | new | 0.456 |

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
