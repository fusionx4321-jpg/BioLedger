# ESP32-to-BIOLEDGER Data Contract v1

This contract is the stable boundary between sensor firmware and the Python application. Firmware may change internally without changing the model pipeline, provided it continues to emit valid version `1.0` events.

## Transport

- Encoding: UTF-8 JSON Lines (`application/x-ndjson`).
- One JSON object per line.
- Lines end with `\n`.
- Timestamps inside a scan use monotonic milliseconds (`t_ms`).
- `session_start.started_at` uses timezone-aware ISO-8601 UTC or an explicit offset.
- No NaN, Infinity, empty-string measurement, or made-up normal value is permitted.
- Unavailable optional measurements are JSON `null` or omitted where the schema allows it.

The same event stream can be sent over USB serial, saved to a file, or sent to an authenticated HTTPS ingestion endpoint. Binary batching can be introduced in a future schema version after the first hardware capture is working.

## Event order

```text
session_start   exactly once and first
sample          25-400 events/second, normally 100 Hz
vitals          normally once/second after the algorithm has stabilized
session_end     exactly once and last
```

All events in one stream have the same `session_id`.

## Example

```jsonl
{"type":"session_start","schema_version":"1.0","session_id":"019f-session-001","device_id":"BIO-KIOSK-001","firmware_version":"0.1.0","started_at":"2026-08-01T12:00:00+05:30","sample_rate_hz":100,"ppg_sensor_model":"MAX30102","temperature_sensor_model":"TBD","temperature_site":"finger_skin","adc_bits":18,"red_led_current_ma":6.4,"ir_led_current_ma":6.4}
{"type":"sample","session_id":"019f-session-001","seq":0,"t_ms":0,"red":118201,"ir":127540,"finger_present":true,"skin_temp_c":33.1}
{"type":"sample","session_id":"019f-session-001","seq":1,"t_ms":10,"red":118240,"ir":127602,"finger_present":true,"skin_temp_c":33.1}
{"type":"vitals","session_id":"019f-session-001","t_ms":1000,"heart_rate_bpm":76,"spo2_percent":97,"skin_temp_c":33.1,"algorithm_version":"max30102-v0.1.0"}
{"type":"session_end","session_id":"019f-session-001","duration_ms":60000,"sample_count":6000,"ended_reason":"completed"}
```

The short example illustrates structure only. A model-ready 60-second scan at 100 Hz contains approximately 6,000 sample events and at least 30 valid HR and SpO2 observations.

## Required model-readiness gates

The Python ingestion layer currently requires:

- Completed `session_end`.
- At least 60 seconds recorded.
- At least 95% of expected raw PPG samples received.
- Finger present for at least 90% of raw samples.
- No raw-sample sequence gaps.
- At least 50% one-per-second coverage for HR and SpO2.
- Matching device and receiver sample counts.

An acquisition may be stored even when it fails these gates, but it must not be scored as a valid scan.

## Measurement meanings

| Field | Unit | Meaning |
|---|---|---|
| `red` | ADC count | Unfiltered MAX30102 red-channel FIFO value |
| `ir` | ADC count | Unfiltered MAX30102 infrared-channel FIFO value |
| `t_ms` | ms | Monotonic time from scan start |
| `heart_rate_bpm` | beats/min | Device algorithm estimate, not a reference label |
| `spo2_percent` | % | Device algorithm estimate, not a reference SaO2 label |
| `skin_temp_c` | degrees C | Sensor-site temperature; not core body temperature unless separately validated |
| `finger_present` | boolean | Firmware contact decision |
| `motion_index` | device-defined | Optional non-negative motion/artifact magnitude |

## Safety rules

- Do not clamp unusual physiological measurements into a normal range.
- Broad contract ranges catch corrupt packets, not medical abnormality.
- Do not transmit `0` to mean missing.
- Do not infer SBP/DBP from MAX30102 in schema v1.
- Cuff BP, weight and profile observations will use separate versioned observation endpoints in the kiosk application.
- Store the raw channels and algorithm version so calculated values remain auditable.

## Legacy model adapter

`bioledger.acquisition.to_legacy_frames` converts an accepted session into the current notebook API:

```python
from bioledger.acquisition import parse_jsonl, to_legacy_frames

with open("session.jsonl", "r", encoding="utf-8") as stream:
    session = parse_jsonl(stream)

frames = to_legacy_frames(session)

# Existing function in the research notebook:
result = predict_bioledger_fingertip_scan(
    frames.signal_df,
    frames.numeric_df,
    skin_temp_c=frames.skin_temp_c,
)
```

The adapter uses the IR channel as `PLETH` by default and never invents `PULSE` or `RESP`. The production model will be retrained on raw MAX30102 data before market claims are made.

## Firmware values still to finalize

- Exact ESP32 variant.
- Exact temperature-sensor model.
- MAX30102 LED currents, pulse width, averaging and ADC range.
- Finger-presence threshold.
- Device HR/SpO2 algorithm and version.
- USB serial versus local HTTPS transport.
- Secure provisioning and production device identity.

