# Demo task: palindrome checker

Build a tiny Python function that checks whether text is a palindrome.

## Function contract

```python
is_palindrome(text: str) -> bool
```

## Rules

- The input contains letters and spaces only.
- Ignore spaces and letter case.
- Return `True` when the remaining text reads the same forward and backward.
- An empty string returns `True`.

## Examples

| Text | Expected result |
| --- | --- |
| `"Race car"` | `True` |
| `"level"` | `True` |
| `"hello"` | `False` |
| `"ab"` | `False` |
| `""` | `True` |

## Constraints

- Use only the Python standard library.
- Use `unittest` for tests.
- Do not build a UI or call an external service.

## Expected artifacts and owners

- Analyst: `REQUIREMENTS.md` and `DESIGN.md`
- Developer: `palindrome_checker.py` and `test_palindrome_checker.py`
- Reviewer: `REVIEW.md`
- Lead: `DEMO.md`
