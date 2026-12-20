# Test Plan

This document lists the integration tests executed on the complete Sentinel system: the Ubuntu Server virtual machine, the Apache web server, the PHP back-end API and the dashboard. Each test was run on the live system, observed, and captured as a screenshot (see the `evidence/` folder).

All 16 tests passed.

## Test Cases

| ID | Test | Procedure | Observed result | Result | Evidence |
|----|------|-----------|-----------------|--------|----------|
| T1 | All endpoints respond | Run `./tests/test_endpoints.sh` | 6 passed, 0 failed (all HTTP 200) | PASS | evidence/fig18-endpoint-test.png |
| T2 | Apache status | `curl` status.php with Apache running | `apache_status` = running, `raw_state` = active, uptime shown | PASS | evidence/fig19-api-json.png |
| T3 | HTTP health | `curl` health.php with Apache running | `http_status` = online, HTTP 200, response time in ms | PASS | evidence/fig19-api-json.png |
| T4 | CPU and memory are real | `curl` cpu.php and memory.php, then compare dashboard refreshes | CPU 6.12% and memory 26.68%; dashboard values vary between refreshes (8.3%, 7.2%, 5.2%) | PASS | evidence/fig19-api-json.png, evidence/fig24-dashboard-running.png |
| T5 | Error log | `curl` errors.php | 20 entries returned, parsed into time, module, level and message | PASS | evidence/fig20-errors-part1.png |
| T6 | Access log | `curl` access.php | Entries returned with IP, method, path, status code and bytes | PASS | evidence/fig22-access-part1.png |
| T7 | Ports | `sudo ss -tlnp` | php listening on 8080 and apache2 on 80 | PASS | evidence/fig17-ports.png |
| T8 | Detect Apache stop | `sudo systemctl stop apache2`, then status.php and health.php | stopped / inactive; health offline with error "Connection failed." | PASS | evidence/fig25-apache-stopped.png |
| T9 | Dashboard shows outage | Stop Apache while the dashboard is open | Apache and HTTP cards show Stopped and Offline in red; 2 red alerts; history rows marked stopped / Offline | PASS | evidence/fig28-dashboard-apache-stopped.png, evidence/fig29-check-history.png |
| T10 | Monitor keeps running | Same as T9 | Dashboard and API keep answering while Apache is down (separate service on port 8080) | PASS | evidence/fig28-dashboard-apache-stopped.png |
| T11 | Detect Apache recovery | `sudo systemctl start apache2` | running / active (uptime 21 s); health online, HTTP 200 | PASS | evidence/fig26-apache-started.png |
| T12 | Dashboard shows recovery | Start Apache while the dashboard is open | Cards return to Running and Online; alerts replaced by "All checks passed" | PASS | evidence/fig30-dashboard-recovered.png |
| T13 | Auto-refresh (5 s) | Observe the Check history rows | New rows appear every 5 seconds (5:04:52, 5:04:47, 5:04:42) | PASS | evidence/fig29-check-history.png |
| T14 | Back-end unavailable (CLI) | `./scripts/stop_backend.sh`, then `curl` status.php | curl error 7: failed to connect to localhost port 8080 | PASS | evidence/fig27-backend-stop-start.png |
| T15 | Back-end unavailable (dashboard) | Stop the back-end while the dashboard is open | Red banner, cards show N/A, log tables show an error message, alerts listed | PASS | evidence/fig31-backend-unreachable.png |
| T16 | Back-end recovery | `./scripts/start_backend.sh` | Sentinel starts again; dashboard returns to normal data | PASS | evidence/fig32-backend-recovered.png |
