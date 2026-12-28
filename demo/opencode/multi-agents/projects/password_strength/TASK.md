# Demo task: password strength checker

Build a tiny Python function that gives a password a score from 0 to 4.

## Function contract

```python
password_score(password: str) -> int
```

## Scoring rules

Add one point for each rule that matches:

1. The password is at least 8 characters long.
2. It contains a lowercase letter (`a`–`z`).
3. It contains an uppercase letter (`A`–`Z`).
4. It contains a digit (`0`–`9`).

The maximum score is 4. An empty password scores 0.

## Examples

| Password | Expected score |
| --- | ---: |
| `""` | 0 |
| `"abc"` | 1 |
| `"ABCDEFGH"` | 2 |
| `"abcdefg1"` | 3 |
| `"Abcdefg1"` | 4 |

## Constraints

- Use only the Python standard library.
- Use `unittest` for tests.
- Do not build a UI or call an external service.

## Expected artifacts and owners

- Analyst: `REQUIREMENTS.md` and `DESIGN.md`
- Developer: `password_strength.py` and `test_password_strength.py`
- Reviewer: `REVIEW.md`
- Lead: `DEMO.md`
