# FreeWave VPN status

- Last run: 2026-12-06 07:44:28 UTC
- TCP candidates: 492
- Tested through Xray: 492
- Passed real HTTPS request through VLESS: 245
- Failed VLESS test: 247
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 245
- Successful 1024 KiB download tests: 198
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 169.40.42.90:443 | 226 ms | 1.0 ms | 24.32 Mbps | new | 0.867 |
| 2 | 169.40.42.163:443 | 169 ms | 6.1 ms | 20.23 Mbps | 2/2 | 0.827 |
| 3 | 169.40.42.74:443 | 287 ms | 0.1 ms | 24.04 Mbps | 2/2 | 0.826 |
| 4 | 38.145.220.193:443 | 172 ms | 0.6 ms | 20.14 Mbps | new | 0.825 |
| 5 | 18.144.176.31:443 | 189 ms | 5.2 ms | 20.89 Mbps | 4/4 | 0.819 |
| 6 | 38.83.114.83:52014 | 196 ms | 1.9 ms | 20.73 Mbps | new | 0.811 |
| 7 | 38.91.101.196:52014 | 201 ms | 1.2 ms | 20.80 Mbps | 4/4 | 0.808 |
| 8 | 169.40.42.229:443 | 211 ms | 41.2 ms | 22.21 Mbps | 2/2 | 0.808 |
| 9 | 185.95.231.156:443 | 150 ms | 6.3 ms | 18.19 Mbps | 2/2 | 0.808 |
| 10 | 38.91.101.196:52014 | 203 ms | 1.3 ms | 20.53 Mbps | 2/2 | 0.800 |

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
