# FinanceQA Performance Suite
## JMeter Performance Testing | Financial Services API

A professional performance testing framework built with Apache JMeter 5.6.3,
targeting financial services REST APIs across 4 test scenarios.

---

## Tech Stack
- Apache JMeter 5.6.3
- Java 21 (Temurin)
- REST API Performance Testing
- HTML Dashboard Reporting
- Headless CLI Execution

---

## Test Scenarios

| Scenario | Users | Loops | Total Requests | Purpose |
|----------|-------|-------|----------------|---------|
| Normal Load | 10 | 5 | 550 | Baseline performance |
| Stress Test | 50 | 5 | 1,250 | Beyond normal capacity |
| Spike Test | 100 | 2 | 1,000 | Sudden traffic surge |
| Endurance Test | 20 | 10 | 2,000 | Sustained load over time |

---

## API Endpoints Tested

| Endpoint | Method | Description |
|----------|--------|-------------|
| /users | GET | All account holders |
| /users/1 | GET | Single account holder |
| /posts | GET | All transactions |
| /posts?userId=1 | GET | Account transactions |
| /posts | POST | Create transaction |

---

## Performance Results Baseline

| Test Type | Avg | p95 | p99 | Max | Errors | APDEX |
|-----------|-----|-----|-----|-----|--------|-------|
| Normal Load | 35ms | - | - | 559ms | 0.00% | 1.000 |
| Stress Test | 29ms | 52ms | 80ms | 98ms | 0.00% | 1.000 |
| Spike Test | 32ms | 67ms | 78ms | 107ms | 0.00% | 1.000 |
| Endurance | 29ms | 50ms | 84ms | 124ms | 0.00% | 1.000 |

**APDEX Score: 1.000 across all scenarios** (maximum possible)

---

## How to Run

### GUI Mode
apache-jmeter-5.6.3/bin/jmeter.bat
Open test-plans/API Users - Normal Load.jmx

### Headless CLI Mode (recommended for CI/CD)
```bash
jmeter.bat -n -t "test-plans/API Users - Normal Load.jmx" -l results/results.csv -e -o reports/html-report
```

### View Report
```bash
start reports/html-report/index.html
```

---

## Key Performance Findings
- Zero errors across 4,800+ requests under all load scenarios
- APDEX score of 1.000 — all requests within 500ms tolerance
- API handles 10x user spike with only 3ms average increase
- POST operations show highest latency (46-53ms avg) — expected for writes
- p99 stays under 110ms across all scenarios — strong SLA compliance
- Throughput scales from 9.4/min (normal) to 190.4/sec (spike)

---

## Author
Md Kamruzzaman
Senior QA Engineer
Portfolio: https://mk-qa-engineer.netlify.app
GitHub: https://github.com/dipukamruzzaman
'