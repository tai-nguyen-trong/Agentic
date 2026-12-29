# Demo task: meter and mile converter

Build two tiny Python functions for converting between meters and miles.

## Function contract

```python
meters_to_miles(meters: float) -> float
miles_to_meters(miles: float) -> float
```

## Conversion rules

Use the exact conversion factor: **1 mile = 1609.344 meters**.

- Meters to miles: `meters / 1609.344`
- Miles to meters: `miles * 1609.344`
- Return the numeric result; do not round it.

## Examples

| Function call | Expected result |
| --- | ---: |
| `meters_to_miles(1609.344)` | 1 |
| `meters_to_miles(1000)` | approximately 0.621371 |
| `miles_to_meters(1)` | 1609.344 |
| `miles_to_meters(2.5)` | 4023.36 |
| `meters_to_miles(0)` | 0 |
| `miles_to_meters(0)` | 0 |

## Constraints

- Use only the Python standard library.
- Use `unittest` for tests.
- Do not build a UI or call an external service.

## Expected artifacts and owners

- Analyst: `REQUIREMENTS.md` and `DESIGN.md`
- Developer: `meter_mile.py` and `test_meter_mile.py`
- Reviewer: `REVIEW.md`
- Lead: `DEMO.md`
