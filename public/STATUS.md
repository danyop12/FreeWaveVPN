# FreeWave VPN status

- Last run: 2026-12-17 13:16:35 UTC
- TCP candidates: 489
- Tested through Xray: 489
- Passed real HTTPS request through VLESS: 169
- Failed VLESS test: 320
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 169
- Successful 1024 KiB download tests: 130
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 5.161.29.23:443 | 39 ms | 1.5 ms | 77.28 Mbps | 2/2 | 0.976 |
| 2 | 5.161.16.83:443 | 41 ms | 2.1 ms | 77.20 Mbps | new | 0.955 |
| 3 | 5.161.29.23:443 | 42 ms | 6.0 ms | 76.16 Mbps | new | 0.935 |
| 4 | 5.161.29.23:443 | 73 ms | 6.1 ms | 79.95 Mbps | new | 0.848 |
| 5 | 5.161.29.23:443 | 40 ms | 2.4 ms | 57.26 Mbps | new | 0.828 |
| 6 | 67.220.95.205:52014 | 45 ms | 2.1 ms | 54.11 Mbps | new | 0.775 |
| 7 | 5.161.29.23:443 | 43 ms | 2.9 ms | 50.72 Mbps | new | 0.760 |
| 8 | 173.232.186.7:52014 | 72 ms | 1.4 ms | 52.53 Mbps | new | 0.672 |
| 9 | 185.95.231.156:443 | 130 ms | 53.2 ms | 46.11 Mbps | 2/2 | 0.514 |
| 10 | 185.95.231.156:443 | 76 ms | 1.9 ms | 29.07 Mbps | 4/4 | 0.500 |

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
