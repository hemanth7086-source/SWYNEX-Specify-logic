# SWYNEX Task 01: Specify Logic

This is my logic specification and validation work for the simulated digital controller task.

## Files Included
* `practice-data.csv`, `data-dictionary.csv`, `validation-template.csv` — Original files.
* `Truth_table.ods`,`Validation_file.ods`  — My working file with the truth table, assumptions, and validation results.
* Screenshots — Evidence showing the truth table and validation checks.

## Tools Used
* **LibreOffice Calc** on Zorin OS to review the data, test the logic, and record results.

## Logic & Assumptions
* **Inputs & Output:** All logic signals (`reset`, `enable`, `input_a`, `input_b`, `expected_output`) are binary (`0` or `1`). `case_id` is kept as text.
* **Clock:** Assumes single-cycle, steady-state behavior on a positive clock edge.
* **Reset:** Active-high. When `reset = 1`, the output is always `0`.
* **Logic Rule:** When `reset = 0`, the output is `1` only if `enable`, `input_a`, and `input_b` are all `1` (`~reset & enable & input_a & input_b`).
* **Bad/Missing Inputs:** Blank cells are flagged as `INVALID_MISSING` (never quietly changed to `0`), and numbers other than `0` or `1` are flagged as `INVALID_CONSTRAINT`.

## Validation Summary
1. **Normal Case:** Checked all 16 rows (`T01`–`T16`) from `practice-data.csv`; all matched `expected_output`.
2. **Missing Input:** Added synthetic row `T17_SYN` with a blank `input_a` and confirmed it was flagged as missing.
3. **Constraint Violation:** Added synthetic row `T18_SYN` with `input_a = 8` and confirmed it was flagged as invalid.

## Limitations
* Uses synthetic practice data only.
