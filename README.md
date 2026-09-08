# UAV Systems Learning Dashboard

Interactive research dashboard for studying an end-to-end UAV autonomy stack:

`Sensors -> Edge AI -> Estimation -> P2P network -> ROS 2/PX4 -> Safety control`

The dashboard consolidates the learning material from four local research prototypes into one navigable reference:

- P2P mesh, UDP multicast, QoS, ROS domain ports, bufferbloat and clock synchronization.
- PX4 Offboard, Micro XRCE-DDS, uORB, setpoint/NaN rules and multi-agent SITL.
- Edge AI/Re-ID, cosine metrics, whitening, INT8 quantization and binary packet layouts.
- FIM/CRLB, Mahalanobis gating, line-of-sight geolocation, Kalman/PID and HOCBF-QP.
- PX4 failsafe parameters, geofence behavior and supervised pre-flight verification.

## Run locally

Open `index.html` in a browser. For a local HTTP server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

Chart.js, Tailwind CSS and KaTeX are loaded from public CDNs. The dashboard still renders its basic HTML structure if those CDNs are unavailable, but charts and math rendering require network access.

## Important scope

This is an educational and simulation-oriented reference, not flight-certified software. Latency, jitter, accuracy, solver timing, radio range and power numbers are illustrative benchmarks. Re-measure them on the target board, kernel, radio and firmware before using them in a real vehicle.

The 172-byte Re-ID packet and 173-byte swarm telemetry packet are intentionally shown as separate schemas. Any production protocol should define versioning, endianness, CRC coverage, alignment and compatibility tests explicitly.

## Safety

Run the PX4/SITL material first. Do not disable failsafes or test Offboard control on an armed vehicle without a physical manual override, geofence, supervised test area and an independent recovery plan.
