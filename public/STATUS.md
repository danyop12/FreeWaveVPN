# FreeWave VPN status

- Last run: 2026-12-07 08:25:12 UTC
- TCP candidates: 491
- Tested through Xray: 491
- Passed real HTTPS request through VLESS: 250
- Failed VLESS test: 241
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 250
- Successful 1024 KiB download tests: 202
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 185.95.231.156:443 | 110 ms | 0.3 ms | 33.56 Mbps | 2/2 | 0.836 |
| 2 | 185.95.231.156:443 | 110 ms | 0.6 ms | 33.20 Mbps | new | 0.830 |
| 3 | 185.95.231.156:443 | 132 ms | 22.1 ms | 32.92 Mbps | 3/3 | 0.781 |
| 4 | 38.128.66.32:52014 | 129 ms | 4.5 ms | 30.13 Mbps | 2/2 | 0.755 |
| 5 | 169.40.42.90:443 | 181 ms | 2.7 ms | 31.77 Mbps | 2/2 | 0.751 |
| 6 | 169.40.42.163:443 | 141 ms | 5.8 ms | 29.30 Mbps | 2/2 | 0.731 |
| 7 | 169.40.42.231:443 | 179 ms | 52.3 ms | 31.86 Mbps | 2/2 | 0.722 |
| 8 | 169.40.42.74:443 | 241 ms | 21.5 ms | 29.98 Mbps | 5/5 | 0.691 |
| 9 | 169.40.42.89:443 | 197 ms | 20.4 ms | 28.81 Mbps | 3/3 | 0.684 |
| 10 | 38.121.43.108:52014 | 146 ms | 6.7 ms | 26.65 Mbps | 4/4 | 0.683 |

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
