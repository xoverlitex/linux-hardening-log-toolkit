# Nginx Log Monitoring Toolkit

A Bash-based toolkit for Nginx access log analysis and basic threat detection.

This project was developed to practise Linux administration, Bash scripting, security monitoring and log analysis in a practical environment.

It analyses Nginx access logs to identify suspicious HTTP requests, detect scanning activity, monitor unusual traffic patterns and generate security alerts and reports.

## Project Objectives

- Practise Linux administration and Bash scripting.
- Analyse Nginx access logs.
- Identify suspicious HTTP requests and reconnaissance activity.
- Detect repeated requests and unusual traffic patterns.
- Analyse potentially suspicious User-Agent strings.
- Correlate multiple security indicators.
- Assign severity levels and calculate risk scores.
- Generate security reports.
- Use ShellCheck to improve script quality.
- Automate code checks using GitHub Actions.

## Features

The toolkit contains seven Bash scripts, each responsible for a specific part of the monitoring process.

| Script | Description |
|---|---|
| `log-analyzer.sh` | Analyses Nginx access logs, extracts HTTP statistics, identifies top source IPs, requested URLs and suspicious activity. |
| `security-alerts.sh` | Detects repeated suspicious-path requests and activity associated with known scanning tools. |
| `security-alerts-severity.sh` | Classifies suspicious activity into LOW, MEDIUM and HIGH severity levels based on request counts. |
| `time-window-detection.sh` | Identifies repeated suspicious requests from the same IP within a one-minute window. |
| `user-agent-detection.sh` | Detects known scanning and security tools by analysing User-Agent strings. |
| `alert-correlation.sh` | Correlates multiple security indicators, calculates risk scores and generates severity-based alerts. |
| `generate-report.sh` | Generates a Markdown security report containing HTTP statistics and security observations. |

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

Raw Nginx access logs and generated files are excluded from Git where appropriate.

## Environment

The toolkit was developed for a Linux environment using:

- Ubuntu/Linux
- Bash
- Nginx
- Docker-based web lab
- Git
- GitHub
- ShellCheck

## Requirements

The following tools are required:

- Bash
- awk
- grep
- sort
- uniq
- head
- wc
- ShellCheck (for script quality checks)

Install the required tools on Ubuntu:

```bash
sudo apt update
sudo apt install bash gawk grep coreutils shellcheck
```

## Installation

Clone the repository (replace `YOUR-USERNAME` with your GitHub username):

```bash
git clone https://github.com/YOUR-USERNAME/log-monitoring-toolkit.git
```

Enter the project directory:

```bash
cd log-monitoring-toolkit
```

Make the scripts executable:

```bash
chmod +x *.sh
```

Place an Nginx access log named `nginx.log` inside the project directory, or provide a different log-file path when running the scripts.

The scripts expect Nginx Combined Log Format.

## Usage

All scripts accept an Nginx log-file path as their first argument. If no path is provided, they use `nginx.log` by default.

### 1. Log Analysis

```bash
./log-analyzer.sh nginx.log
```

Extracts information including:

- Total HTTP requests.
- HTTP status-code distribution.
- HTTP response classes (2xx, 3xx, 4xx and 5xx).
- Number of 404, 429 and 5xx responses.
- Top source IP addresses.
- Most frequently requested URLs.
- Requests targeting suspicious paths.
- Requests associated with known scanner User-Agents.

### 2. Automated Security Alerts

```bash
./security-alerts.sh nginx.log
```

The script identifies:

- Repeated requests targeting sensitive paths.
- Requests associated with known scanning tools.

An optional threshold can be supplied:

```bash
./security-alerts.sh nginx.log 5
```

The default threshold is three suspicious requests from the same IP.

### 3. Severity Classification

```bash
./security-alerts-severity.sh nginx.log
```

Classifies detected activity into three severity levels:

| Severity | Request Count |
|---|---|
| LOW | Fewer than 3 |
| MEDIUM | 3–5 |
| HIGH | 6 or more |

An optional detection threshold can be supplied:

```bash
./security-alerts-severity.sh nginx.log 5
```

The threshold determines the minimum number of suspicious requests required before an alert is displayed.

### 4. Time-Based Detection

```bash
./time-window-detection.sh nginx.log
```

Examines suspicious requests and groups them by source IP and minute.

The default threshold is three suspicious requests per minute.

A custom threshold can be supplied:

```bash
./time-window-detection.sh nginx.log 5
```

This helps identify concentrated activity that may indicate automated scanning or repeated probing.

### 5. User-Agent Detection

```bash
./user-agent-detection.sh nginx.log
```

Identifies User-Agent strings associated with known security and scanning tools.

Detection signatures include:

- Nmap
- SQLmap
- Nikto
- Masscan
- Gobuster
- Dirbuster
- Feroxbuster
- FFUF
- Wfuzz
- WPScan
- Nuclei
- Hydra
- ZGrab

The script displays the source IP, detected tool signatures, request count and an example User-Agent.

Its exit codes are:

| Exit Code | Meaning |
|---|---|
| 0 | No suspicious User-Agents detected |
| 1 | Error, such as an unreadable log file |
| 2 | Suspicious User-Agents detected |

### 6. Alert Correlation

```bash
./alert-correlation.sh nginx.log
```

This script combines several security indicators to identify potentially suspicious activity.

It examines:

- Requests targeting sensitive paths.
- Successful responses to sensitive-path requests.
- Known scanner User-Agents.
- Scripted clients such as curl and wget.
- Request bursts from individual IP addresses.
- High HTTP 4xx response ratios.
- Potential brute-force patterns.

Each source IP receives a risk score based on the detected indicators.

The resulting severity levels are:

| Severity | Risk Score |
|---|---|
| LOW | 3 |
| MEDIUM | 4–5 |
| HIGH | 6 or more |

The default request-burst threshold is 30 requests per minute.

A custom threshold can be supplied:

```bash
./alert-correlation.sh nginx.log 20
```

The script produces a consolidated alert containing the source IP, risk score, total requests, peak request rate and reasons for detection.

Its exit codes are:

| Exit Code | Meaning |
|---|---|
| 0 | No correlated security events detected |
| 1 | Error |
| 2 | Security alerts generated |

### 7. Security Report Generation

```bash
./generate-report.sh nginx.log
```

Generates a Markdown report named:

```text
security-report.md
```

The report includes:

- Total HTTP requests.
- Number of HTTP 404 responses.
- Number of HTTP 429 responses.
- Number of HTTP 5xx responses.
- Basic security observations.
- A conclusion summarising the monitoring results.

A custom log file and output filename can be supplied:

```bash
./generate-report.sh nginx.log my-report.md
```

## Detection Examples

The toolkit includes detection rules for activity such as:

### Sensitive Path Requests

Requests targeting paths commonly associated with reconnaissance:

```text
/.env
/.git
/wp-login.php
/phpmyadmin
/etc/passwd
```

### Scanner User-Agents

Requests containing signatures associated with tools such as:

```text
Nmap
SQLmap
Nikto
Masscan
Gobuster
```

### Repeated Requests

Multiple suspicious requests originating from the same IP address.

### Request Bursts

Unusually high request volumes within a one-minute period.

### Potential Brute-Force Activity

A combination of high request volume and a high proportion of HTTP 4xx responses.

These indicators are intended to highlight activity requiring investigation. They do not automatically prove that an attack was successful.

## Code Quality and Automation

ShellCheck is used to identify common Bash scripting issues and improve code quality.

Run ShellCheck manually:

```bash
shellcheck *.sh
```

The project also includes a GitHub Actions workflow that automates ShellCheck checks when changes are pushed or pull requests are opened.

This helps identify scripting problems during development.

## Limitations

- Detection depends on the information available in Nginx access logs.
- The scripts expect Nginx Combined Log Format.
- Detection relies on predefined signatures and thresholds.
- Legitimate requests may trigger false positives.
- User-Agent strings can be modified or spoofed.
- HTTP 2xx responses to sensitive paths indicate potential exposure, not confirmed data disclosure.
- HTTP 429 responses alone do not establish which rate-limiting mechanism generated them.
- The toolkit provides basic security monitoring and is not a replacement for a full SIEM or enterprise security monitoring platform.

## Future Improvements

Possible improvements include:

- Additional detection signatures and rules.
- Support for more log formats.
- Improved alert correlation.
- More detailed reporting.
- Integration with SIEM platforms such as Wazuh.
- Additional monitoring and notification capabilities.

## Disclaimer

This project was developed for educational purposes and authorised laboratory testing.

Only use these scripts against systems and log files you own or have explicit permission to analyse.
