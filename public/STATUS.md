# FreeWave VPN status

- Last run: 2026-12-08 18:37:50 UTC
- TCP candidates: 474
- Tested through Xray: 474
- Passed real HTTPS request through VLESS: 312
- Failed VLESS test: 162
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 312
- Successful 1024 KiB download tests: 266
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 185.95.231.156:443 | 75 ms | 3.7 ms | 40.60 Mbps | new | 0.922 |
| 2 | 159.89.87.21:28190 | 70 ms | 1.1 ms | 36.93 Mbps | 2/2 | 0.904 |
| 3 | 169.40.42.90:443 | 96 ms | 14.0 ms | 36.60 Mbps | 3/3 | 0.800 |
| 4 | 169.40.42.229:443 | 132 ms | 4.4 ms | 39.83 Mbps | 4/4 | 0.795 |
| 5 | 169.40.42.89:443 | 182 ms | 31.3 ms | 44.53 Mbps | 5/5 | 0.793 |
| 6 | 169.40.42.90:443 | 213 ms | 3.4 ms | 43.87 Mbps | 3/3 | 0.787 |
| 7 | 104.17.154.249:443 | 174 ms | 0.8 ms | 41.46 Mbps | new | 0.781 |
| 8 | 169.40.42.231:443 | 95 ms | 4.3 ms | 33.49 Mbps | 7/7 | 0.778 |
| 9 | 169.40.42.35:443 | 168 ms | 42.3 ms | 43.16 Mbps | 2/2 | 0.777 |
| 10 | 38.91.101.196:52014 | 95 ms | 5.0 ms | 33.38 Mbps | new | 0.774 |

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
