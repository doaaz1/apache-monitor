# Testing and Documentation

This folder contains the integration test plan, the evidence screenshots and the problems log for the Sentinel monitoring system, built for the IT361 group project (04).

## Test environment

- Ubuntu Server 26.04.1 LTS on Oracle VirtualBox
- Apache HTTP Server 2.4.66
- Sentinel back-end (PHP, port 8080) and dashboard, accessed through an SSH tunnel

## My role

I was the project manager and was responsible for integration, error detection, testing and documentation. After the server, the API and the dashboard were ready, I put them together and tested the complete system. I ran each test on the live system, checked the result against what was expected, and took a screenshot as evidence.

The tests covered the six API endpoints, the real CPU and memory values, the Apache and back-end logs, and the dashboard behaviour. I also stopped and started Apache and the back-end on purpose, to confirm that the dashboard shows the outage and the recovery correctly.

I also wrote the project documentation. I prepared the report (G04), which covers the installation, configuration, back-end, dashboard and testing, and I recorded every problem found during setup and testing with its cause and solution.
## Results

All 16 integration tests passed. The system detects when Apache stops, shows alerts on the dashboard, detects the recovery, keeps running while Apache is down, and reports clearly when the back-end itself is unavailable.

## Files

- [Test plan](test-plan.md): the 16 test cases (T1 to T16)
- [Problems and solutions](problems-and-solutions.md): issues found during setup and testing
- [Evidence](evidence/): screenshots for each test
