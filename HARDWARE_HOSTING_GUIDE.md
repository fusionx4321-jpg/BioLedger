# BIOLEDGER connected dashboard

## What you can demonstrate now

Open START_FINAL_DASHBOARD.bat. This updates the existing final app; the old public app remains untouched.
Eight pages: personal ledger, raw scan, periodic assessment, follow-up/reward review,
score explanation, appointments, live arrivals/setup, USB capture.
Synthetic replay is always visibly separate from hardware. No demo row becomes a real reading.

## Your hardware boundary

- ESP32: emits the JSONL contract in docs/ESP32_DATA_CONTRACT.md.
- MAX30102: raw red/IR and device-algorithm pulse/SpO2. No made-up algorithm or calibration.
- TMP117: finger skin temperature. Not fever/core temperature.
- MPU6050: optional motion_index; firmware must define units/calculation. This release stores
  it in the raw capture but does not use an unvalidated threshold to accept/reject a scan.
- AD8232: ECG not wired into this software. Do not send ECG as an extra PPG field.
  No electrode hookup until the lab approves power isolation, USB and charging safety.
- R307: fingerprint matching remains on the controller. Use a pseudonymous participant ID
  at the operator station; no biometric image/template upload. Automatic fingerprint-to-ID
  transfer is not implemented.

**Remaining device work:** provide your current .ino, exact ESP32 variant, wiring, MAX30102
configuration and example serial output. A parts list is insufficient for board-specific firmware.
This delivery supplies a tested receiver and gateway, not validated sensor firmware.

## Local laptop demonstration

1. Run SETUP_FINAL_DASHBOARD.bat and INSTALL_HARDWARE_SUPPORT.bat if dependencies are absent.
2. Launch START_FINAL_DASHBOARD.bat. Choose Hardware, then Connect hardware.
3. Close Arduino Serial Monitor. Choose the actual COM port and matching baud (230400 suggested).
4. Enter a consented pseudonymous ID. Connect, then trigger the scan on your firmware.
5. Exactly 60 seconds at effective 100 Hz = 6000 raw samples (125 Hz = 7500).
   Account for MAX30102 FIFO averaging in the effective sampling rate.
6. Send session_start, sample/vitals events and session_end. Pulse and oxygen need at least
   30 valid observations each, not a constant placeholder. No missing-value interpolation.
7. Process and save. The raw stream, quality result, model version/hash and measurements persist.
8. For a safe protocol test only, upload data/final_demo/SYNTHETIC_PROTOCOL_TEST.jsonl:
   it is forced into synthetic_test storage even if labelled hardware by mistake.

## Gateway to a hosted dashboard

The host cannot open a COM port on your laptop. Run this gateway on the laptop attached to ESP32.
The first release uploads completed 60-second scans; local USB shows the waveform while
receiving, hosted Live arrivals polls completed scans every 2 seconds. It does not stream partial
remote waveforms or guess intermediate results.

Use a fresh terminal and set environment variables without committing or sharing their values:

    $env:BIOLEDGER_INGEST_TOKEN = '<random secret of at least 32 characters>'
    $env:BIOLEDGER_INGEST_URL = 'https://ingest.your-private-domain'
    .venv\Scripts\python.exe scripts/hardware_gateway.py --port COM5 --participant LIVE001 --origin hardware --consented

One invocation captures and uploads one session, then closes the port. Repeat for a new person.
Use --file path/to/capture.jsonl instead of --port to upload an existing capture.
Use --origin synthetic_test for a protocol test. A duplicate source/session returns HTTP 409,
not an overwrite. Rejected but structurally valid sessions are stored with rejection reasons.
If upload fails, explicitly save the original firmware capture for retry; gateway has no offline spool.

## Persistent database

Default: demo/final_hardware_private.db (SQLite); local hardware captures are separate from
source demo CSVs. Override BIOLEDGER_DB_PATH with an absolute persistent-disk path.
Tables: captures (source, ID, participant, timestamp, evaluated JSON and raw JSONL),
assessments, actions, appointments and append-only appointment_events.
No automatic purge or overwrite. Stop services before copying the database for a consistent
backup. Store backups encrypted with access controls; do not place database files in Git.
This prototype does not implement per-user roles, tenant isolation, encryption at rest,
clinical audit certification or retention/deletion workflows.

## Hosted single-site deployment

Requires a Linux host with Docker Compose, persistent volume and an HTTPS reverse proxy.
It is NOT guaranteed to run unchanged on any hosting provider or an ephemeral filesystem.
Both services use the same SQLite file on a local Docker volume, not a network filesystem.

1. Set two DIFFERENT random secrets in the host shell:
   BIOLEDGER_OPERATOR_PASSWORD (20+ characters), BIOLEDGER_INGEST_TOKEN (32+ characters).
2. From project root: docker compose -f deployment/connected/compose.yml up --build -d
3. Put your authenticated HTTPS reverse proxy in front of loopback ports:
   dashboard 8502 (support WebSocket upgrades); ingestion 8080 (/v1/captures).
4. Keep both raw ports bound to loopback as supplied. Never expose the ingestion server
   or the Streamlit service directly without TLS on an internet-facing host.
5. Apply proxy body limit 12 MB, rate limit e.g. 5 completed requests/min/device,
   connection/time limits and upstream access control. Never log Authorization headers.
6. Gateway POST /v1/captures uses Bearer token with JSON:
   participant_id, origin ("hardware" or "synthetic_test"), consent (true), jsonl (string).
7. GET /health returns readiness only. No public API lists participant data.
8. Use the operator password to view the hosted dashboard. This is a shared operator account
   for one demonstration, not an employee portal. Rotate secrets after demonstration.

No cloud resources have been created or paid for; Docker/cloud deployment remains to be tested
on the chosen host. Do not place real workplace data in this prototype without institutional
approval, encryption, appropriate access controls and a reviewed data-governance process.

## Health score and discount

"Score & premium explained" displays the existing rule-based index with every weighted
contribution and its exact curves. It is NOT learned health risk. Quality is an acceptance
gate, never a positive health factor. Level 2 and optional Level 3 are context, not additive
numbers pretending to improve a disease model.

The opt-in NEW presentation scenario maps >=85 to 20%, >=70 to 10%, >=55 to 5%, else 0%.
It is disabled by default. Unavailable score => unavailable discount, not zero.
Credit = base premium x percentage /100. Net = base - credit.
The older manual scenario on Review is independent. Neither changes a real policy.
These thresholds are explicit capstone assumptions, not supported by the model's RR error.

## Follow-up and appointments

Rejected acquisition => repeat or human review. An illustrative index <70 offers follow-up;
it is not a disease label or emergency rule. The appointment form always requires confirmation.
Requests are not sent to a doctor. After contacting a clinic separately, operator can append
Confirmed, Completed or Cancelled with valid state transitions. A tentative .ics reminder
does not reserve a real appointment. Symptoms override the dashboard regardless of score.

## Verification commands

    .venv\Scripts\python.exe -m unittest discover -s tests -p "test_*connected*.py" -v
    .venv\Scripts\python.exe -m unittest discover -s tests -v

No physical controller or safety certification is implied by software tests.
