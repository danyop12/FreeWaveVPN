# FreeWave VPN status

- Last run: 2026-11-29 07:38:22 UTC
- TCP candidates: 402
- Tested through Xray: 402
- Passed real HTTPS request through VLESS: 223
- Failed VLESS test: 179
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 223
- Successful 1024 KiB download tests: 165
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 169.40.42.231:443 | 157 ms | 0.7 ms | 23.81 Mbps | 3/3 | 0.884 |
| 2 | 185.95.231.156:443 | 146 ms | 4.2 ms | 23.24 Mbps | 4/4 | 0.883 |
| 3 | 169.40.42.89:443 | 241 ms | 12.6 ms | 24.30 Mbps | 2/2 | 0.820 |
| 4 | 169.40.42.231:443 | 167 ms | 10.6 ms | 20.48 Mbps | new | 0.789 |
| 5 | 169.40.42.35:443 | 279 ms | 0.2 ms | 23.22 Mbps | 3/3 | 0.786 |
| 6 | 169.40.42.35:443 | 239 ms | 75.4 ms | 22.66 Mbps | 3/3 | 0.756 |
| 7 | 169.40.42.90:443 | 275 ms | 1.9 ms | 21.61 Mbps | 2/2 | 0.750 |
| 8 | 169.40.42.163:443 | 228 ms | 60.4 ms | 21.76 Mbps | 3/3 | 0.746 |
| 9 | 169.40.42.202:443 | 271 ms | 25.4 ms | 21.47 Mbps | new | 0.737 |
| 10 | 169.40.42.35:443 | 300 ms | 48.6 ms | 22.10 Mbps | new | 0.732 |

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
