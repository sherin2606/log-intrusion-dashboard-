# log-intrusion-dashboard-# Log Analysis & Intrusion Detection Dashboard

A log analysis pipeline that detects suspicious SSH login activity using both
**rule-based detection** (classic brute-force signatures) and **machine
learning anomaly detection** (Isolation Forest), combining security-analyst
logic with a data science workflow.

## Why this project

Rule-based detection catches obvious, fast attacks but misses attackers who
spread their attempts out to stay under a threshold. This project demonstrates
both approaches side by side — and shows where each one succeeds or fails.

## Tech Stack

- **Python** — pandas, scikit-learn
- **Detection**: sliding-window rule engine + Isolation Forest anomaly model
- **Dashboard**: Streamlit *(in progress)*
- **Reference framework**: [MITRE ATT&CK](https://attack.mitre.org/)

## How it works

```
generate_sample_logs.py → auth.log (raw)
        ↓
    ingest.py            → parsed_logs.csv (structured)
        ↓
   ┌────┴─────┐
rules.py   anomaly_model.py
   ↓             ↓
rule_alerts.csv   anomaly_alerts.csv
```

1. **`generate_sample_logs.py`** — generates a synthetic SSH `auth.log` with
   normal login traffic plus two planted attackers: a fast brute-forcer and a
   slow, low-and-slow attacker.
2. **`ingest.py`** — parses raw log lines into a structured DataFrame
   (timestamp, host, status, user, IP, port) and saves it to CSV.
3. **`rules.py`** — flags any IP with **5+ failed logins within 60 seconds**,
   a classic brute-force signature. Mapped to
   [MITRE ATT&CK T1110 – Brute Force](https://attack.mitre.org/techniques/T1110/).
4. **`anomaly_model.py`** — builds behavioral features per IP (failure ratio,
   attempts/minute, distinct usernames tried) and runs an Isolation Forest to
   flag statistically unusual IPs, including ones the rule engine misses.

## Getting Started

```bash
git clone https://github.com/<your-username>/log-intrusion-dashboard.git
cd log-intrusion-dashboard
pip install -r requirements.txt

cd src
python generate_sample_logs.py
python ingest.py
python rules.py
python anomaly_model.py
```

Each script prints a summary to the console and writes its output to
`data/processed/`.

## Sample Results

On the synthetic dataset, the pipeline correctly flags the fast brute-force
IP (40 failed attempts in under a minute) via **both** the rule engine and
the anomaly model. The low-and-slow attacker (15 attempts spread over ~40
minutes) stays under the rule's threshold and requires a lower `contamination`
setting in the anomaly model to catch — a good illustration of why relying on
static thresholds alone isn't enough in real intrusion detection.

| Detector | Fast brute-force IP | Low & slow IP |
|---|---|---|
| Rule-based (T1110) | ✅ Detected | ❌ Missed (under threshold) |
| Isolation Forest | ✅ Detected | ⚠️ Needs tuning |

## Project Structure

```
log-intrusion-dashboard/
├── data/
│   ├── raw_logs/           # sample auth.log
│   └── processed/          # parsed logs + alert outputs
├── src/
│   ├── generate_sample_logs.py
│   ├── ingest.py
│   ├── rules.py
│   └── anomaly_model.py
├── dashboard/               # Streamlit app (coming soon)
├── requirements.txt
└── README.md
```

## Roadmap

- [ ] Streamlit dashboard: live table of alerts, time-series chart, severity scoring
- [ ] Swap synthetic logs for a public dataset (e.g. NSL-KDD) for stronger validation
- [ ] Alerting via email/Telegram webhook on high-severity events
- [ ] Precision/recall evaluation against labeled attack data

## Disclaimer

This project uses synthetic, locally generated log data only. It is intended
as a learning/portfolio project and is not connected to any live network or
production system.
