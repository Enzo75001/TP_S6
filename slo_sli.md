# Service Level Objectives (SLO) & Service Level Indicators (SLI)

| SLI Type | Indicator (SLI) | Objective (SLO) | Description |
| :--- | :--- | :--- | :--- |
| **Availability** | Success Rate (non-5xx responses) | 99.5% over 30 days | Percentage of requests that do not result in a server error. |
| **Latency** | p95 Response Time | < 300ms | 95% of requests should be served within 300 milliseconds. |
| **Error Rate** | Failed Requests Ratio | < 1% | The ratio of failed requests (non-200 OK) should be less than 1%. |
| **Saturation** | CPU/Memory Utilization | < 80% average | Average resource utilization should not exceed 80% to ensure headroom for spikes. |
