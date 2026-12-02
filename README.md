# Linux Hardening Audit & Log-Monitoring Toolkit

A Bash toolkit for Nginx access log analysis and basic threat detection on Linux.

I built it to practise Linux administration, Bash scripting and log analysis in a lab. It reads an Nginx access log, finds suspicious HTTP requests and scanning activity, spots unusual traffic, and produces alerts and a report.

## Project Objectives

- Practise Linux administration and Bash scripting.
- Analyse Nginx access logs.
- Identify suspicious HTTP requests and reconnaissance activity.
- Detect repeated requests and unusual traffic patterns.
- Check User-Agent strings for known scanning tools.
- Combine several indicators into one alert.
- Assign severity levels and risk scores.
- Generate a security report.
- Use ShellCheck to improve script quality.
- Run code checks automatically with GitHub Actions.

## Features

The toolkit has seven Bash scripts. Each one handles one part of the monitoring process.

| Script | Description |
|---|---|
| `log-analyzer.sh` | Summarises an Nginx access log: HTTP statistics, top source IPs, top requested URLs and suspicious activity. |
| `security-alerts.sh` | Detects repeated requests to suspicious paths and activity from known scanning tools. |
| `security-alerts-severity.sh` | Labels suspicious activity LOW, MEDIUM or HIGH based on request counts. |
| `time-window-detection.sh` | Finds repeated suspicious requests from the same IP within one minute. |
| `user-agent-detection.sh` | Detects known scanning and security tools from User-Agent strings. |
| `alert-correlation.sh` | Combines several indicators, calculates a risk score per IP and raises severity-based alerts. |
| `generate-report.sh` | Writes a Markdown security report with HTTP statistics and observations. |

## Project Structure

```text
log-monitoring-toolkit/
├── .github/
│   └── workflows/
│       └── shellcheck.yml
├── .gitignore
├── alert-correlation.sh
├── generate-report.sh
├── log-analyzer.sh
├── security-alerts-severity.sh
├── security-alerts.sh
├── security-findings.md
├── security-report.md
├── time-window-detection.sh
└── user-agent-detection.sh
```

- `security-findings.md` holds my notes on what the testing found.
- `security-report.md` is the report produced by `generate-report.sh`.
- `.github/workflows/shellcheck.yml` runs ShellCheck automatically (see Code Quality and Automation).

Raw Nginx access logs and generated files are kept out of Git where appropriate.

## Environment

I developed and tested the toolkit on Ubuntu Server with:

- Bash
- Nginx, running in a Docker-based web lab
- Git and GitHub
- ShellCheck

## Requirements

- Linux with Bash
- Nginx access logs in Combined Log Format
- `awk`, `grep`, `sort`, `uniq`, `head` and `wc`
- ShellCheck, only for script quality checks

Install everything on Ubuntu:

```bash
sudo apt update
sudo apt install bash gawk grep coreutils shellcheck
```

## Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/xoverlitex/linux-hardening-log-toolkit.git
cd linux-hardening-log-toolkit
```

Make the scripts executable:

```bash
chmod +x *.sh
```

Put an Nginx access log named `nginx.log` in the project directory, or pass a different log path when you run a script.

## Usage

Every script takes the Nginx log path as its first argument. If you give none, it uses `nginx.log`.

### 1. Log analysis

```bash
./log-analyzer.sh nginx.log
```

It reports:

- Total HTTP requests.
- Status code counts and response classes (2xx, 3xx, 4xx, 5xx).
- Number of 404, 429 and 5xx responses.
- Top source IPs and most requested URLs.
- Requests to suspicious paths.
- Requests from known scanner User-Agents.

### 2. Security alerts

```bash
./security-alerts.sh nginx.log
```

It finds repeated requests to sensitive paths and requests from known scanning tools.

You can set a threshold as the second argument:

```bash
./security-alerts.sh nginx.log 5
```

The default threshold is three suspicious requests from the same IP.

### 3. Severity classification

```bash
./security-alerts-severity.sh nginx.log
```

| Severity | Suspicious requests |
|---|---|
| LOW | Fewer than 3 |
| MEDIUM | 3 to 5 |
| HIGH | 6 or more |

You can also set a threshold. It is the minimum number of suspicious requests needed before an alert is shown:

```bash
./security-alerts-severity.sh nginx.log 5
```

### 4. Time-based detection

```bash
./time-window-detection.sh nginx.log
```

It groups suspicious requests by source IP and minute. The default threshold is three suspicious requests per minute.

```bash
./time-window-detection.sh nginx.log 5
```

### 5. User-Agent detection

```bash
./user-agent-detection.sh nginx.log
```

It looks for User-Agent strings that contain one of these signatures:

Nmap, SQLmap, Nikto, Masscan, Gobuster, Dirbuster, Feroxbuster, FFUF, Wfuzz, WPScan, Nuclei, Hydra and ZGrab.

For each match it shows the source IP, the tool signatures, the request count and an example User-Agent.

Exit codes:

| Code | Meaning |
|---|---|
| 0 | No suspicious User-Agents found |
| 1 | Error, for example an unreadable log file |
| 2 | Suspicious User-Agents found |

### 6. Alert correlation

```bash
./alert-correlation.sh nginx.log
```

It combines these indicators for each source IP:

- Requests to sensitive paths.
- Successful responses to sensitive-path requests.
- Known scanner User-Agents.
- Scripted clients such as curl and wget.
- Request bursts.
- A high share of HTTP 4xx responses.
- Possible brute-force patterns.

Each IP gets a risk score from the indicators it triggers:

| Severity | Risk score |
|---|---|
| LOW | 3 |
| MEDIUM | 4 to 5 |
| HIGH | 6 or more |

The default burst threshold is 30 requests per minute. You can change it:

```bash
./alert-correlation.sh nginx.log 20
```

Each alert shows the source IP, risk score, total requests, peak request rate and the reasons for the alert.

Exit codes:

| Code | Meaning |
|---|---|
| 0 | No correlated security events |
| 1 | Error |
| 2 | Alerts generated |

### 7. Report generation

```bash
./generate-report.sh nginx.log
```

It writes a Markdown report called `security-report.md` with:

- Total HTTP requests.
- Number of 404, 429 and 5xx responses.
- Basic security observations.
- A short conclusion.

You can also choose the log file and the output file name:

```bash
./generate-report.sh nginx.log my-report.md
```

## Detection Examples

These are the rules the scripts use, followed by what they found in my lab (see Security Testing).

**Sensitive paths.** Requests to paths often probed during reconnaissance:

```text
/.env
/.git
/wp-login.php
/phpmyadmin
/etc/passwd
```

**Scanner User-Agents.** Requests whose User-Agent contains a signature such as Nmap, SQLmap, Nikto, Masscan or Gobuster.

**Repeated requests.** Several suspicious requests from the same IP.

**Request bursts.** A lot of requests from one IP within one minute.

**Possible brute force.** High request volume together with a high share of 4xx responses.

An alert tells me where to look. It does not prove that an attack happened or succeeded.

## Security Testing

I tested the scripts in a Docker-based Nginx lab on an Ubuntu Server (`server1`). I generated the traffic myself:

- `10.146.244.2`: an Nmap scan (the User-Agent was the Nmap Scripting Engine).
- `192.168.100.47`: `curl` HEAD requests to `/.env`, `/wp-login.php` and `/etc/passwd`.
- `172.18.0.1`: more `curl` requests to `/.env` and similar paths. This looks like the Docker bridge address, so I think they came from the host.

What I saw on the test log (546 requests in the last run):

- `log-analyzer.sh` listed `/.env`, `/wp-login.php`, `/etc/passwd`, `/HNAP1` and `/evox/about` as suspicious paths, and showed 8 requests from `10.146.244.2` with the Nmap User-Agent. The `/HNAP1`, `/evox/about` and `/sdk` requests came from the Nmap scan, not from my own tests.
- `security-alerts.sh` with the default threshold raised alerts for `172.18.0.1` (8 suspicious requests), `10.146.244.2` (4) and `192.168.100.47` (3), plus 8 scanner requests from `10.146.244.2`. Running it with threshold 9 removed the path alerts. The scanner alert still showed.
- `security-alerts-severity.sh` marked `172.18.0.1` as HIGH, `10.146.244.2` and `192.168.100.47` as MEDIUM, and the Nmap scanner activity as HIGH.
- `time-window-detection.sh` with a threshold of three raised three alerts: two for `172.18.0.1` and one for `10.146.244.2`.

Screenshots (in the [`screenshots`](screenshots/) folder):

| Script | Screenshot |
|---|---|
| `log-analyzer.sh` | [updated-analyzer.png](screenshots/updated-analyzer.png) |
| `security-alerts.sh` | [default-detection.png](screenshots/default-detection.png) |
| `security-alerts-severity.sh` | [severity-classification.png](screenshots/severity-classification.png) |
| `time-window-detection.sh` | [time-based-detection.png](screenshots/time-based-detection.png) |
| Suspicious paths in the raw log | [suspicious-paths.png](screenshots/suspicious-paths.png) |

Not covered by this testing:

- The `/.git` and `/phpmyadmin` rules are in the scripts, but I did not send requests to those paths.
- I did not test every attack type, and I did not check for missed detections.
- I have no recorded results here for `user-agent-detection.sh`, `alert-correlation.sh` and `generate-report.sh`.

## Code Quality and Automation

I used ShellCheck to find common Bash problems in the scripts and fixed what it reported. To run it yourself:

```bash
shellcheck *.sh
```

The workflow in `.github/workflows/shellcheck.yml` runs ShellCheck automatically when changes are pushed or a pull request is opened.

## Limitations

- Detection depends on what is in the Nginx access log, and the scripts expect Combined Log Format.
- Detection uses fixed signatures and thresholds, so unknown attacks will be missed.
- False positives are possible, because normal requests can match a rule.
- User-Agent strings can be changed or faked.
- A 2xx response to a sensitive path means possible exposure, not confirmed data leakage.
- A 429 response does not show which rate limiter produced it.
- I run the scripts by hand on a log file. There is no real-time or central monitoring.
- The toolkit only reads logs. It does not block or prevent attacks.
- Behind a Docker network or proxy, the log may show a gateway IP such as `172.18.0.1` instead of the real client.
- It is basic monitoring and not a replacement for a full SIEM.

## Future Improvements

These are ideas only. None of them is implemented yet.

- More detection signatures and rules.
- Support for more log formats.
- Better alert correlation.
- More detailed reports.
- Wazuh integration.
- Notifications and more monitoring options.

## Disclaimer

This project is for learning and authorised lab testing. Only use these scripts on systems and logs you own or have explicit permission to analyse.
