# FreeWave VPN status

- Last run: 2026-12-19 21:27:28 UTC
- TCP candidates: 493
- Tested through Xray: 493
- Passed real HTTPS request through VLESS: 305
- Failed VLESS test: 188
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 305
- Successful 1024 KiB download tests: 257
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 45.86.51.7:52014 | 27 ms | 0.8 ms | 140.31 Mbps | new | 0.960 |
| 2 | 5.161.29.23:443 | 35 ms | 5.9 ms | 150.20 Mbps | 5/5 | 0.913 |
| 3 | 172.111.38.129:52014 | 29 ms | 1.0 ms | 69.23 Mbps | new | 0.684 |
| 4 | 173.232.186.43:52014 | 58 ms | 1.6 ms | 73.71 Mbps | 2/2 | 0.557 |
| 5 | 173.232.186.7:52014 | 59 ms | 5.2 ms | 71.65 Mbps | 5/5 | 0.539 |
| 6 | 173.232.186.43:52014 | 57 ms | 3.5 ms | 66.19 Mbps | 2/2 | 0.528 |
| 7 | 151.245.168.2:52014 | 65 ms | 5.5 ms | 50.87 Mbps | new | 0.452 |
| 8 | 5.161.16.83:443 | 39 ms | 0.0 ms | 21.80 Mbps | 3/3 | 0.443 |
| 9 | 5.161.29.23:443 | 35 ms | 2.0 ms | 17.89 Mbps | 2/2 | 0.443 |
| 10 | 169.197.141.126:52014 | 79 ms | 5.0 ms | 35.54 Mbps | new | 0.375 |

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
