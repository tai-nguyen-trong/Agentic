# Demo task: temperature converter

Build two tiny Python functions for converting temperatures.

## Function contract

```python
celsius_to_fahrenheit(celsius: float) -> float
fahrenheit_to_celsius(fahrenheit: float) -> float
```

## Conversion rules

- Celsius to Fahrenheit: `celsius * 9 / 5 + 32`
- Fahrenheit to Celsius: `(fahrenheit - 32) * 5 / 9`
- Return the numeric result; do not round it.

## Examples

| Function call | Expected result |
| --- | ---: |
| `celsius_to_fahrenheit(0)` | 32 |
| `celsius_to_fahrenheit(100)` | 212 |
| `fahrenheit_to_celsius(32)` | 0 |
| `fahrenheit_to_celsius(-40)` | -40 |

## Constraints

- Use only the Python standard library.
- Use `unittest` for tests.
- Do not build a UI or call an external service.

## Expected artifacts and owners

- Analyst: `REQUIREMENTS.md` and `DESIGN.md`
- Developer: `temperature_converter.py` and `test_temperature_converter.py`
- Reviewer: `REVIEW.md`
- Lead: `DEMO.md`
