# BioLedger

BioLedger is a workplace wellness kiosk prototype. It records quality-checked finger scans, periodic assessments and follow-up requests. Its wellness reward calculator is an illustrative scenario, not a medical assessment or actual insurance quote.

## Run the connected dashboard

1. Extract [BIOLEDGER_Source.zip](BIOLEDGER_Source.zip).
2. Run `SETUP_FINAL_DASHBOARD.bat` once to install the required packages, then run `START_FINAL_DASHBOARD.bat`.
3. Open [localhost:8502](http://127.0.0.1:8502/) on that computer and start with **Synthetic replay**.

For USB, run `INSTALL_HARDWARE_SUPPORT.bat` and follow the [hardware setup guide](HARDWARE_HOSTING_GUIDE.md) and [ESP32 data contract](ESP32_DATA_CONTRACT.md). The source includes the receiver and upload gateway, but not board-specific ESP32 firmware. ECG and automatic fingerprint identification are not integrated.

## Evidence and documentation

- [Technical references](REFERENCES.md) — the datasets, methods and sensor references relevant to the build.
- [Research manuscript](BioLedger_Formatted_Manuscript.pdf) — existing project write-up, unchanged. It retains its original citations and draft markers.

The source archive contains the dashboard, setup scripts, frozen respiratory estimator, synthetic fixtures, tests and deployment configuration. It does not contain real captures, a private database, credentials or copies of third-party datasets.

