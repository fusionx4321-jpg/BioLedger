# BioLedger technical references

## Respiratory-rate estimation

- [CapnoBase waveform dataset](https://doi.org/10.5683/SP2/NLB8IT) — development recordings for the frozen respiratory-rate estimator.
- [BIDMC PPG and Respiration Dataset, v1.0.0](https://physionet.org/content/bidmc/1.0.0/) — independent waveform benchmark used for the estimator evaluation.
- [Pimentel et al., Toward a Robust Estimation of Respiratory Rate From Pulse Oximeters](https://doi.org/10.1109/TBME.2016.2613124) — methodological context for deriving breathing rate from optical pulse signals. Its reported performance is not BioLedger's performance.

## Periodic assessments and hardware

- [CDC NHANES](https://www.cdc.gov/nchs/nhanes/) — reference for periodic assessment variable definitions, not a validation of the kiosk.
- [FDA pulse oximeter information](https://www.fda.gov/medical-devices/products-and-medical-procedures/pulse-oximeters) — background on oxygen estimates and their limitations.
- [Analog Devices MAX30102](https://www.analog.com/en/products/max30102.html) — optical sensor documentation.
- [Texas Instruments TMP117](https://www.ti.com/product/TMP117) — temperature sensor documentation.

Public dataset links are provided for provenance. The dashboard runs with the bundled synthetic fixtures and frozen model; no external dataset download is required to launch it.

