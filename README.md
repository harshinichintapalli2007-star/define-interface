# Task 1 – Define Interfaces (Embedded Systems Internship)

## Project
Simulated sensor monitor / virtual sensor interface. All records are fictional practice data.

## Files
- `practice-data.csv` – original six-column input dataset (24 records).
- `sensor-interface-output.csv` – working output; preserves all original fields and adds `value_unit` and `threshold_unit`.
- `interface-spec.md` – interface definition, units, assumptions, and constraints.
- `validation-template.csv` – completed validation record for three required cases.
- `validate.py` – local validation script.
- `workflow.md` – original-to-output workflow and reproduction steps.

## Tools and setup
Python 3.8+; standard library only (`csv`, `datetime`, `pathlib`). No packages, accounts, credentials, network access, or hardware are required.

## Run
From this folder:
```bash
python validate.py
```
The script checks the supplied input and unit mapping, then prints PASS/FAIL for the normal, empty-input, and invalid-sensor tests.

## Assumptions
The supplied dictionary does not specify engineering units. For this interface exercise, the explicit mapping is voltage = V, current = A, and temperature = degC. These are design assumptions for fictional data, not verified physical units. `threshold` uses the same unit as its sensor's `value`.

## Limitations
This is a file-based virtual interface only. It does not read hardware, calibrate sensors, define electrical protocols, or establish safe operating ranges. The source status values are preserved as workflow labels and are not derived from threshold comparisons. Missing values are rejected rather than imputed.
