# Week 08 Monitoring, Logging, and Alerting

This lab answers three questions about a web service. How much traffic is coming in, how many requests are failing, and how long are responses taking? A browser page sends fast, slow, and intentionally failing requests so each signal can be inspected on demand.

## Observability topology

```mermaid
flowchart TD
    Browser["Browser or synthetic traffic"] --> App["Python web app"]
    App --> Logs["Docker local log collector"]
    App --> Metrics["Prometheus client /metrics"]
    Prometheus["Prometheus scraper and rule engine"] -->|Scrapes every 5 seconds| Metrics
    Prometheus --> Alertmanager["Alertmanager"]
    Alertmanager -->|Webhook| App
    Prometheus --> Charts["Prometheus RED graphs"]
```

Each request log carries a UTC timestamp, severity, method, normalized path and route, HTTP status, duration, and correlation ID. Compare `X-Request-ID` in the response to `correlationId` in stdout. Synthetic 500s log the Python traceback. Docker collects and rotates stdout for local inspection. Alertmanager sends firing and resolved notifications to the lab webhook, which records a JSON receipt in the same log stream.

## Run the stack

Install Docker with Compose v2 and Python 3. On Windows, start Docker Desktop and use its Linux containers mode. Run these from the folder containing `compose.yaml`.

```powershell
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose exec -T prometheus promtool check config /etc/prometheus/prometheus.yml
docker compose logs -f --no-log-prefix app
```

Open a second terminal for commands while the first follows app logs.

| Page | URL |
| --- | --- |
| App and RED graph links | [localhost:8000](http://localhost:8000/) |
| Raw metrics | [localhost:8000/metrics](http://localhost:8000/metrics) |
| Scrape health | [localhost:9090/targets](http://localhost:9090/targets) |
| Alert rules | [localhost:9090/alerts](http://localhost:9090/alerts) |
| Notification routing | [localhost:9093](http://localhost:9093/) |

```powershell
curl.exe -i http://localhost:8000/api/fast
curl.exe -i http://localhost:8000/api/slow
curl.exe -i http://localhost:8000/api/error
```

Use `curl` in a Unix shell. The fast and slow endpoints return 200. The slow endpoint waits about 800 ms. The error endpoint deterministically returns 500 so a recording can reproduce the same incident. Metrics, the webhook, and favicon requests are excluded from RED measurements. Unknown paths use one `__unmatched__` label so arbitrary URLs and query strings cannot create new series.

### Trigger and observe the alert

1. Wait until the Prometheus target is **UP** and `HighErrorRate` shows **Inactive**. Give Prometheus at least two successful scrapes.
2. Open the Alerts page and start the incident in a second terminal. On macOS or Linux, substitute `python3` for `py -3`.

   ```powershell
   py -3 scripts/incident.py --seconds 90
   ```

3. Refresh the Alerts page every five seconds. Capture **Pending** while the rule holds and **Firing** after 30 seconds of sustained breach. A fresh incident usually goes pending after the next scrape and evaluation, depending on how much traffic is in the one-minute window.
4. Look for an `alert.webhook` log with `alert_status` set to `firing`. Use the app’s Request rate, Error percentage, and Latency percentiles links to view the Prometheus graphs. Run several slow requests to make the latency spike visible.
5. After the burst ends, the alert clears once the rolling window falls below the threshold. The receiver can also log a resolved notification.

The alert combines a 5xx ratio **above 5%** with at least **0.5 requests/second** over a rolling one-minute window. The conditions must hold for **30 seconds**. The rate floor prevents one failed request in otherwise quiet traffic from triggering an alert. This short evaluation design suits the local demo. Real thresholds should reflect actual traffic and a service-level objective.

| RED signal | Prometheus query |
| --- | --- |
| Request rate | `week08:requests_per_second:rate1m` |
| Error rate as a percentage | `100 * week08:error_ratio:rate1m` |
| Latency p50, p95, p99 in seconds | `week08:request_duration_seconds:quantile1m` |

The duration histogram includes fine buckets for fast requests and boundaries around the 800 ms slow route. Percentiles are estimates based on bucket counts. `http_active_requests` tracks in-flight requests.

## AI disclosure and prompt appendix

ChatGPT generated the implementation and documentation from the assignment. The [prompt record and audit](docs/AI_PROMPT_LOG.md) identifies the submitted instruction, the supplied scaffold specification, and specific corrections reviewed in the final code.

## QA summary

Run the integration suite on a fresh stack so previous demo traffic and webhook receipts cannot affect the result.

```powershell
docker compose down
docker compose up -d --build
py -3 scripts/verify.py
```

The script checks real HTTP responses, Docker stdout, Prometheus scrape health, the alert lifecycle, and Alertmanager webhook delivery. GitHub Actions is configured to run the same suite on pushes and pull requests. See the [QA record](docs/QA_RESULTS.md) for what was verified in the authoring workspace and what needs a Docker run. 

```powershell
docker compose down
```

Reference [Prometheus alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/).
