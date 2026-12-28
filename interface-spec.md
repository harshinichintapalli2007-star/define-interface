# Sensor Monitor – Virtual Sensor Interface Specification

## 1. Purpose
This document defines a virtual interface for a simulated sensor monitor. It uses only the supplied fictional practice dataset; it does not connect to physical sensors or production systems.

## 2. Interface format
Transport: CSV file (one record per sample). Encoding: UTF-8. Header row required. Each record represents one sensor reading and its configured threshold.

| Field | Data type | Required | Unit / format | Description |
|---|---|---:|---|---|
| `sample_id` | string | Yes | Text identifier | Unique sample identifier; preserve leading zeros and text form. |
| `timestamp` | string | Yes | ISO 8601 UTC, e.g. `2026-01-01T08:00:00Z` | Time the sample was recorded. |
| `sensor` | enum/string | Yes | `voltage`, `current`, `temperature` | Virtual sensor channel. |
| `value` | numeric | Yes | Depends on sensor | Measured fictional value. |
| `threshold` | numeric | Yes | Same unit as `value` | Comparison threshold for that sensor. |
| `status` | enum | Yes | `open`, `pending`, `closed` | Supplied workflow status; preserved without reinterpretation. |
| `value_unit` | string | Output metadata | `V`, `A`, `degC` | Unit assigned from the sensor mapping. |
| `threshold_unit` | string | Output metadata | Same as `value_unit` | Threshold unit; must match the value unit. |

## 3. Sensor-to-unit mapping (documented assumption)
- `voltage` → volts (`V`)
- `current` → amperes (`A`)
- `temperature` → degrees Celsius (`degC`)

The source dictionary calls `value` and `threshold` fictional practice values and does not define physical units. The mapping above is an explicit interface-design assumption for this exercise, not verified calibration or real-world measurement metadata.

## 4. Data and validation rules
1. All six source fields must be present and non-empty.
2. `sample_id` is treated as text and must be unique.
3. `timestamp` must parse as ISO 8601 and include a timezone (`Z` is accepted).
4. `sensor` must be one of the three supported names above.
5. `value` and `threshold` must be numeric; no missing values are silently replaced.
6. `status` must be `open`, `pending`, or `closed`.
7. `value_unit` and `threshold_unit` are generated from the sensor mapping and must match.

No arbitrary numeric operating range is imposed because the supplied brief does not define calibrated ranges. Negative readings are not rejected solely on sign; physical range checks would require sensor-specific requirements.

## 5. Example record
`SAMPLE-0001,2026-01-01T08:00:00Z,voltage,42,60,open,V,V`

## 6. Interface behavior
The input interface accepts the original six columns. The output interface preserves those columns and appends unit metadata. It does not modify sample values, thresholds, timestamps, identifiers, or statuses.
