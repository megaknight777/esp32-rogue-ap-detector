# Rogue Access Point Detection with ESP32

A defensive Wi-Fi security project: low-cost ESP32 sensors that listen to 802.11 management frames and warn when a fake access point ("evil twin") copies a trusted network.

> **Status: work in progress.** Diploma project at Astana IT University, School of Cybersecurity, 2026–2027. This repository currently holds the early single-sensor prototype and a simulation study. There are no results from real hardware yet.

## The problem

Beacon frames are not authenticated in ordinary Wi-Fi networks. Anyone can broadcast the same network name as a trusted access point, and a phone or laptop may connect to the copy. The goal is to detect this with several cheap ESP32 boards instead of desktop PCs or Linux devices.

## How detection works

The target design scores five signs, because a single sign is easy to fake or to trigger by accident.

| Sign in management frames | Points |
|---|---:|
| Our SSID from an unknown BSSID | +60 |
| Two clocks (TSF) on one BSSID | +60 |
| Different encryption | +40 |
| Trusted BSSID on another channel | +30 |
| Deauthentication burst | +30 |

**60 or more:** alert. **30 to 59:** suspicious. **Under 30:** trusted.

For example, an evil twin with the same name and no password scores 60 + 40 = 100 and raises an alert.

## Target architecture

```mermaid
flowchart LR
    R[Real router] -.Wi-Fi.-> S1[Sensor 1<br>ESP32-CAM]
    R -.Wi-Fi.-> S2[Sensor 2<br>ESP32]
    R -.Wi-Fi.-> S3[Sensor 3<br>ESP32]
    F[Evil twin] -.Wi-Fi.-> S1
    F -.Wi-Fi.-> S2
    F -.Wi-Fi.-> S3
    S1 <-->|ESP-NOW| G[Gateway<br>ESP32]
    S2 <-->|ESP-NOW| G
    S3 <-->|ESP-NOW| G
    G -->|USB| L[Laptop<br>shows the alert]
```

## What is in this repository

| File | Purpose |
|---|---|
| `rogue_ap_sensor.ino` | Early sensor prototype. Hops over channels 1–13 and reports the test SSID when it comes from an unknown BSSID. This is the first of the five signs. |
| `simulate.py` | Monte Carlo model of how long a channel-hopping sensor needs to notice a rogue AP |
| `simulation_summary.csv`, `stats.txt`, `fig_latency.*` | Output of the simulation |
| `analyze.py` | Computes detection rate, false alarms and latency from sensor logs |

## Simulation: how long to stay on each channel

A sensor hears one channel at a time, so it has to hop. If it leaves too early, it misses beacons. If it stays too long, a full cycle takes more time.

![Detection latency and share of rogue APs detected within 5 seconds, by dwell time](fig_latency.png)

Results for a frame capture probability of 0.85, with 5,000 simulated trials per row:

| Time on channel | Median latency | Detected within 5 s |
|---:|---:|---:|
| 20 ms | 1.26 s | 99.2% |
| 50 ms | 0.88 s | 99.4% |
| **100 ms** | **0.79 s** | **99.8%** |
| 120 ms | 0.90 s | 99.7% |
| 200 ms | 1.26 s | 99.8% |
| 300 ms | 1.79 s | 99.6% |

About 100 ms per channel gives the lowest median latency, which is close to the standard beacon interval of 102.4 ms.

**These are model results, not measurements.** The model assumes one rogue AP on a random channel, a fixed capture probability and 3 ms lost at each channel switch.

## Run it

**Simulation** (the random seed is fixed, so the numbers are reproducible):

```bash
pip install numpy pandas scipy "matplotlib>=3.9"
python simulate.py
```

**Sensor prototype** (ESP32, Arduino core):

1. Set `TARGET_SSID` and `LEGIT_BSSID` to your own test access point.
2. Flash `rogue_ap_sensor.ino` and open the serial monitor at 115200 baud.
3. Send `s 120 rogue` or `s 120 clean` to start a 60-second trial, and `m` at the moment the test rogue AP is switched on.
4. Save the output to a file and run `python analyze.py trials.log`.

## Roadmap

- [x] Simulation of channel dwell time
- [x] Early prototype code: SSID and BSSID check
- [ ] Publish the five-sign detector and its tests
- [ ] First node on real Wi-Fi
- [ ] Three nodes and a gateway over ESP-NOW
- [ ] Server and dashboard
- [ ] Lab experiments

Targets for the experiments: at least 95% of attacks detected, at most 5% false alarms, and an alert within 10 seconds. These are goals, not results.

## Responsible use

The sensor only listens. It does not create access points or send deauthentication frames. Test it only with your own equipment or with written permission from the network owner.

## Authors

Zhumakhan Berdibekuly and Dauletkhan Amangaliev, Astana IT University.
