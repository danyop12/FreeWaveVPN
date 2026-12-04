# FreeWave VPN status

- Last run: 2026-12-04 08:05:04 UTC
- TCP candidates: 493
- Tested through Xray: 493
- Passed real HTTPS request through VLESS: 194
- Failed VLESS test: 299
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 194
- Successful 1024 KiB download tests: 166
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 185.95.231.156:443 | 71 ms | 2.5 ms | 45.20 Mbps | new | 0.966 |
| 2 | 185.95.231.156:443 | 73 ms | 2.8 ms | 45.12 Mbps | 3/3 | 0.955 |
| 3 | 169.40.42.163:443 | 90 ms | 1.8 ms | 44.17 Mbps | new | 0.892 |
| 4 | 169.40.42.163:443 | 95 ms | 4.7 ms | 40.40 Mbps | new | 0.833 |
| 5 | 169.40.42.163:443 | 93 ms | 0.2 ms | 39.27 Mbps | new | 0.831 |
| 6 | 169.40.42.89:443 | 137 ms | 38.2 ms | 47.68 Mbps | new | 0.821 |
| 7 | 169.40.42.231:443 | 172 ms | 33.9 ms | 46.08 Mbps | 2/2 | 0.780 |
| 8 | 169.40.42.35:443 | 93 ms | 2.4 ms | 35.10 Mbps | new | 0.780 |
| 9 | 169.40.42.35:443 | 142 ms | 7.7 ms | 42.29 Mbps | 5/5 | 0.779 |
| 10 | 169.40.42.202:443 | 166 ms | 17.9 ms | 44.65 Mbps | 3/3 | 0.778 |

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
