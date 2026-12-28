# Original-to-output workflow

1. Open `practice-data.csv` and review its six source fields and 24 fictional records.
2. Keep an unchanged copy of the supplied input as `practice-data.csv`.
3. Read `interface-spec.md`; record the unit mapping as an assumption because the source dictionary does not provide units.
4. Create `sensor-interface-output.csv` by preserving all six source fields and appending `value_unit` and `threshold_unit`.
5. Run `python validate.py` from this folder.
6. Compare the console output with `validation-template.csv`. The validation script does not alter the source file.

## Validation cases
- T01 normal: valid source row is accepted and its unit metadata is assigned.
- T02 empty input: an empty dataset is rejected with a clear error; no defaults are inserted.
- T03 constraint violation: an unsupported sensor name is rejected because it has no defined unit mapping.

## Reproduction
Use Python 3.8 or newer. Run locally from the project directory. The script uses only Python's standard library.
