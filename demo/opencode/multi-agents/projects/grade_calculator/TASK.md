# Demo task: grade calculator

Build a tiny Python function that converts a numeric score to a letter grade.

## Function contract

```python
calculate_grade(score: float) -> str
```

## Grading rules

The score is between 0 and 100 inclusive; behavior outside that range is not required.

- 90 or higher: `"A"`
- 80 or higher, but below 90: `"B"`
- 70 or higher, but below 80: `"C"`
- 60 or higher, but below 70: `"D"`
- Below 60: `"F"`

## Examples

| Score | Expected grade |
| ---: | --- |
| 100 | `"A"` |
| 90 | `"A"` |
| 89.9 | `"B"` |
| 80 | `"B"` |
| 79.9 | `"C"` |
| 60 | `"D"` |
| 59.9 | `"F"` |
| 0 | `"F"` |

## Constraints

- Use only the Python standard library.
- Use `unittest` for tests.
- Do not build a UI or call an external service.

## Expected artifacts and owners

- Analyst: `REQUIREMENTS.md` and `DESIGN.md`
- Developer: `grade_calculator.py` and `test_grade_calculator.py`
- Reviewer: `REVIEW.md`
- Lead: `DEMO.md`
