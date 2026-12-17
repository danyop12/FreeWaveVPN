# FreeWave VPN status

- Last run: 2026-12-17 22:14:08 UTC
- TCP candidates: 494
- Tested through Xray: 494
- Passed real HTTPS request through VLESS: 271
- Failed VLESS test: 223
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 271
- Successful 1024 KiB download tests: 241
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 142.214.215.218:52014 | 119 ms | 19.1 ms | 49.25 Mbps | new | 0.946 |
| 2 | 173.232.182.160:52014 | 105 ms | 30.6 ms | 45.35 Mbps | new | 0.923 |
| 3 | 142.214.215.218:52014 | 143 ms | 38.0 ms | 42.47 Mbps | new | 0.814 |
| 4 | 5.161.16.83:443 | 109 ms | 2.4 ms | 30.34 Mbps | new | 0.774 |
| 5 | 5.161.29.23:443 | 122 ms | 5.9 ms | 32.47 Mbps | 3/3 | 0.764 |
| 6 | 92.113.194.7:52014 | 143 ms | 22.8 ms | 34.92 Mbps | 2/2 | 0.741 |
| 7 | 5.161.29.23:443 | 126 ms | 8.6 ms | 30.51 Mbps | 2/2 | 0.732 |
| 8 | 92.113.194.7:52014 | 133 ms | 10.7 ms | 30.94 Mbps | new | 0.722 |
| 9 | 216.152.155.194:52014 | 173 ms | 17.2 ms | 35.97 Mbps | new | 0.720 |
| 10 | 92.113.194.7:52014 | 133 ms | 7.1 ms | 30.34 Mbps | 2/2 | 0.719 |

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
