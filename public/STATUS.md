# FreeWave VPN status

- Last run: 2026-12-16 21:13:03 UTC
- TCP candidates: 491
- Tested through Xray: 491
- Passed real HTTPS request through VLESS: 252
- Failed VLESS test: 239
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 252
- Successful 1024 KiB download tests: 217
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 142.214.215.218:52014 | 132 ms | 24.6 ms | 47.56 Mbps | new | 0.916 |
| 2 | 207.244.243.12:443 | 121 ms | 6.7 ms | 35.59 Mbps | 2/2 | 0.816 |
| 3 | 207.244.243.12:443 | 135 ms | 5.6 ms | 34.07 Mbps | new | 0.773 |
| 4 | 5.161.16.83:443 | 122 ms | 4.3 ms | 29.69 Mbps | new | 0.748 |
| 5 | 207.244.243.12:443 | 136 ms | 3.4 ms | 31.16 Mbps | 3/3 | 0.740 |
| 6 | 92.113.194.7:52014 | 145 ms | 13.6 ms | 33.07 Mbps | new | 0.739 |
| 7 | 5.161.16.83:443 | 131 ms | 5.8 ms | 29.31 Mbps | new | 0.725 |
| 8 | 92.113.194.7:52014 | 135 ms | 11.7 ms | 30.47 Mbps | new | 0.725 |
| 9 | 74.208.55.79:2053 | 166 ms | 3.4 ms | 30.11 Mbps | new | 0.686 |
| 10 | 185.95.231.156:443 | 158 ms | 16.2 ms | 25.55 Mbps | 2/2 | 0.633 |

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
