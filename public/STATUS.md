# FreeWave VPN status

- Last run: 2026-12-05 20:39:11 UTC
- TCP candidates: 483
- Tested through Xray: 483
- Passed real HTTPS request through VLESS: 383
- Failed VLESS test: 100
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 383
- Successful 1024 KiB download tests: 330
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 185.95.231.156:443 | 51 ms | 1.0 ms | 72.54 Mbps | 3/3 | 0.946 |
| 2 | 185.95.231.156:443 | 57 ms | 2.6 ms | 69.77 Mbps | 2/2 | 0.896 |
| 3 | 185.95.231.156:443 | 56 ms | 2.8 ms | 67.87 Mbps | 2/2 | 0.885 |
| 4 | 185.95.231.156:443 | 59 ms | 2.7 ms | 60.05 Mbps | 2/2 | 0.817 |
| 5 | 169.40.42.231:443 | 80 ms | 7.0 ms | 61.56 Mbps | 2/2 | 0.765 |
| 6 | 185.95.231.156:443 | 61 ms | 8.4 ms | 55.65 Mbps | 4/4 | 0.763 |
| 7 | 169.40.42.74:443 | 82 ms | 11.1 ms | 56.63 Mbps | 3/3 | 0.717 |
| 8 | 169.40.42.231:443 | 105 ms | 23.2 ms | 60.94 Mbps | 5/5 | 0.707 |
| 9 | 169.40.42.89:443 | 86 ms | 0.2 ms | 53.36 Mbps | new | 0.704 |
| 10 | 169.40.42.90:443 | 128 ms | 10.5 ms | 58.41 Mbps | 4/4 | 0.681 |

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
