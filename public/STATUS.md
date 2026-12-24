# FreeWave VPN status

- Last run: 2026-12-24 23:02:10 UTC
- TCP candidates: 492
- Tested through Xray: 492
- Passed real HTTPS request through VLESS: 374
- Failed VLESS test: 118
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 374
- Successful 1024 KiB download tests: 362
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.52:52014 | 75 ms | 3.8 ms | 47.00 Mbps | 4/4 | 0.867 |
| 2 | 38.128.66.160:52014 | 129 ms | 11.6 ms | 60.78 Mbps | new | 0.862 |
| 3 | 173.232.182.88:52014 | 80 ms | 8.3 ms | 43.30 Mbps | 2/2 | 0.807 |
| 4 | 142.214.215.218:52014 | 107 ms | 7.5 ms | 48.93 Mbps | new | 0.792 |
| 5 | 173.232.182.7:52014 | 87 ms | 9.9 ms | 42.77 Mbps | 4/4 | 0.780 |
| 6 | 173.232.182.178:52014 | 106 ms | 29.1 ms | 48.75 Mbps | new | 0.771 |
| 7 | 173.232.182.115:52014 | 75 ms | 2.0 ms | 33.43 Mbps | 2/2 | 0.748 |
| 8 | 173.232.182.115:52014 | 75 ms | 6.2 ms | 33.89 Mbps | 5/5 | 0.745 |
| 9 | 173.232.182.25:52014 | 75 ms | 0.1 ms | 32.08 Mbps | new | 0.740 |
| 10 | 173.232.182.79:52014 | 100 ms | 26.3 ms | 43.47 Mbps | 3/3 | 0.736 |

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
