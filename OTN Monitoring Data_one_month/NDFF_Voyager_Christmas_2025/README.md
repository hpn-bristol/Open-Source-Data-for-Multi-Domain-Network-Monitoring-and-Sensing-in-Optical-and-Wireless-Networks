# NDFF Voyager monitoring data: Christmas 2025 campaign

This directory contains field telemetry collected from the same 339-km
National Dark Fibre Facility (NDFF) optical loop used by the earlier Voyager
monitoring campaign:

`Bristol -> Bradley Stoke -> Froxfield -> Reading -> Power Gate -> Bristol`

The CSV in this directory is a separate, later acquisition campaign. It must
not be confused with the 15-minute, 2023-12-26 to 2024-01-26 Voyager dataset
elsewhere in this repository.

## File and acquisition details

- File: `Voyager_NDFF_339km_2025-12-22_to_2026-01-24_raw.csv`
- Observation period: 2025-12-22 16:38:43 to 2026-01-24 16:10:55
- Timestamps: real acquisition timestamps as recorded; no anonymisation,
  resampling, or timezone conversion has been applied to this raw file
- Valid telemetry records: 20,960
- Columns: one `Timestamp` column and eight channel BER columns
  (`Voyager_ch1_BER` to `Voyager_ch8_BER`)
- BER values: dimensionless bit-error-rate values reported by the Voyager
  monitoring system
- SHA-256:
  `879d7b6143b04b995165360d1600b81b8134312fed08b2bdeb577b5cb8b6e209`

## Raw-file note

The file is preserved exactly as used for the associated semantic-fusion
experiments. It contains 20,999 physical lines: one initial header, 20,960
valid data rows, and 38 repeated embedded header rows resulting from the
concatenation of 39 acquisition segments. Consumers should remove rows whose
`Timestamp` value is the literal string `Timestamp` before parsing dates.

Successive valid records are usually approximately 70--72 seconds apart, but
the raw campaign contains acquisition gaps. Users should therefore calculate
actual time differences rather than assume a fixed sampling interval.

Use of these data is governed by the terms stated in the repository-level
README.
