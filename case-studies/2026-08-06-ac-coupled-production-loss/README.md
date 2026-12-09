# AC-coupled production-loss event on 2026-08-06

- **What happened.** Estimated AC-coupled solar output fell from about 2.9 kW to effectively zero in roughly two seconds and stayed near zero for about eight minutes. Recorded AC voltage and frequency stayed near nominal, and the battery was below the configured charge cutoff.
- **Broader impact.** This is one of many documented dropouts in a residential off-grid system. The system owner estimates that overall solar production is roughly **40–60% below expectations**.
- **What would you measure next?** Which signals would you capture together, and at what time resolution, to determine what happened first and test whether other dropouts follow the same sequence? See [what the monitoring records](#what-the-monitoring-records) for the signals available for comparison.

This owner-authorized case study publishes a minimized, sanitized derivative of the privately retained evidence.

## Context and anonymity limit

The system used a nominal 12 kW, 120/240 V split-phase grid-forming inverter; six grid-following microinverters connected through an AC-coupling port; approximately 5.37 kW of photovoltaic modules; and two parallel 16-cell lithium-iron-phosphate battery banks totaling approximately 32 kWh.

New material in this directory omits manufacturer names and model identifiers. The repository's pre-existing README identifies manufacturers and models elsewhere, so this case study is not fully anonymous when read in the broader repository context. Those pre-existing references were not rewritten for this release.

## Event timeline

All times are UTC.

| Time | Observation |
| --- | --- |
| 15:21:38.175 | The independent one-leg meter supported an estimated split-phase AC-coupled output of 2,920 W. |
| 15:21:39.161 | Output stepped to an estimated 940 W; measured one-leg real power was 469.8 W. |
| 15:21:40.160 | Output reached an estimated 2 W; measured one-leg real power was 1.0 W. |
| 15:21:40.160-15:29:43.145 | 484 consecutive approximately one-second samples remained at or below 100 W. This is about 8 minutes 3 seconds, which is more precise than the earlier approximate description of a seven-minute event. |
| 15:39:59.114 | Output first recovered to at least 75% of the pre-event level. |

The published electrical extract starts about 60 seconds before the first step and ends about 60 seconds after the 75% recovery threshold.

## Established observations

### Independent electrical measurements

- During the 484-sample near-zero interval, measured L1-neutral voltage stayed between 120.1 and 120.5 V.
- Frequency stayed between 59.9 and 60.0 Hz.
- Every published sample retained the instrument's `qualified_energized` status.
- Measurement and successful-response sequence counters were continuous across the published window.
- The instrument measured one leg. The `estimated_split_phase_power_w` column is a firmware-derived two-times-L1 estimate for a nominally balanced system, not a second independent measurement.

### Corroborating device and battery reports

- Device-reported telemetry showed 2,952 W at 15:17:40, then 0 W at 15:21:41 and 15:27:44. The reported AC-coupling flow flag changed from enabled to disabled during the loss and later returned to enabled.
- The same low-rate device source reported normal status with fault and warning codes of zero in every retained poll. Those device-reported fields do not prove that the electrical waveform was normal between polls.
- The battery-monitoring service reported 88% state of charge, 53.5 V and +28.2 A at 15:21:36.042. At 15:21:46.588 it reported 88%, 53.3 V and -25.6 A.
- The retained configuration showed an AC-coupling stop threshold of 56.4 V and 100% state of charge. The recorded battery state was below both thresholds.

## What the evidence does not establish

The retained data establishes a real loss of AC-coupled production while ordinary one-second RMS voltage and frequency measurements remained near nominal. It does not identify the initiating mechanism.

The following remain hypotheses or open questions, not findings:

- a sub-second voltage, frequency, phase or waveform disturbance between samples;
- a protection response within the grid-following generation equipment;
- a grid-forming control transition not represented by the low-rate status fields;
- waveform distortion, switching noise or another power-quality condition not measurable by the available instrument; or
- an interaction among control thresholds, loads, generation and battery behavior.

No component defect, manufacturer responsibility or root cause is established by this event alone.

## What the monitoring records

The monitoring system brings together measurements and equipment reports on a common timeline. Each source has its own cadence and timing limits. The project estimates that it records more than 3 million diagnostic values per day across its monitoring sources.

- **Independent AC measurements** track voltage, frequency, current, real power, and power factor. The electrical extract includes sample-quality flags and a calculated estimate of total AC-coupled power.
- **Inverter telemetry** reports production, operating state, and fault and warning codes. Retained settings provide context for interpreting the event.
- **Battery monitoring** reports voltage, current, power, and state of charge, which helps show how the battery responded around a dropout.

If another parameter or event window would help test an explanation, tell us what signal, timing, and measurement resolution you’d need. Where records are available, we can query those channels and share a sanitized extract and a parameter list.

## Published files

- `electrical-measurements.csv` - 1,220 complete measurement cycles from the independent electrical instrument. It contains UTC time, relative time, phase labels, measured L1 values, the documented split-phase estimate, quality state and sequence counters.
- `corroborating-context.csv` - selected low-rate device-reported and battery-monitoring samples around the event.
- `RELEASE-MANIFEST.csv` - SHA-256, byte length, source basis and transformation notes for the published case-study files.

## Private-source verification

- Private source archive SHA-256: `9e6019170b443943d1290d6954656472914ef68e261c1d7c1055da9e02e46056`.
- Archive integrity test: passed for all compressed entries.
- Package manifest: all 104 included files matched recorded byte lengths and SHA-256 values.
- `SHA256SUMS.txt`: all 104 listed files matched.
- End-to-end parsing: 14 CSV files / 129,583 data rows, 89 JSON files and one NDJSON file parsed without errors.
- PDF review: all three pages were text-extracted and visually rendered. The PDF contained no embedded images, file attachments, forms, annotations or JavaScript. Its source metadata was not copied into the public release.
- The private originals remain outside this public repository.

## Redactions and exclusions

| Category | Public treatment |
| --- | --- |
| Manufacturer and vendor names; product model identifiers | Replaced with generic equipment roles and necessary electrical specifications. |
| Equipment serial; internal machine/event identifiers | Omitted. |
| Support case, return authorization and order identifiers | Omitted. |
| Personal names, email addresses, account/login identifiers | Omitted; correspondence was not reproduced. |
| LAN address, endpoint URLs, source MAC and site-specific source filenames | Omitted. The source package contained repeated local endpoint data and one source MAC. |
| Weather-station/location context and local-time-zone details | Omitted; published timestamps use UTC only. |
| Firmware codes and collector implementation metadata | Omitted unless needed to interpret measurement quality; only generic quality and sequence fields remain. |
| Raw JSON lines, private paths, private repository references and raw API responses | Not published. No private repository URL was found in the audited archive. |
| Original PDF and its document metadata | Not published. Findings were restated in new plain-text material. |

## Reproducibility and limitations

The CSVs are direct selections and field-level transformations of the verified private source. No smoothing, interpolation or gap filling was applied. Phase labels are derived from the documented event boundaries. Empty cells in the context file mean that a source did not report that field.

The sources were not synchronized to sub-second precision. Cross-source ordering is reliable only to the coarser source's polling interval. The independent electrical instrument recorded approximately one response per second and is not a waveform recorder; it cannot rule out shorter disturbances or characterize harmonic distortion.

This material is for technical research discussion. It is not installation guidance, a safety certification or proof of a product defect.
