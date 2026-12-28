# Demo task: Fibonacci number

Build a tiny Python function that returns a Fibonacci number.

## Function contract

```python
fibonacci(n: int) -> int
```

## Rules

- `n` is a non-negative integer; behavior for negative values is not required.
- The sequence starts with `F(0) = 0` and `F(1) = 1`.
- For `n >= 2`, use `F(n) = F(n - 1) + F(n - 2)`.

## Examples

| Call | Expected result |
| --- | ---: |
| `fibonacci(0)` | 0 |
| `fibonacci(1)` | 1 |
| `fibonacci(2)` | 1 |
| `fibonacci(3)` | 2 |
| `fibonacci(5)` | 5 |
| `fibonacci(10)` | 55 |

## Constraints

- Use only the Python standard library.
- Use `unittest` for tests.
- Do not build a UI or call an external service.

## Expected artifacts and owners

- Analyst: `REQUIREMENTS.md` and `DESIGN.md`
- Developer: `fibonacci.py` and `test_fibonacci.py`
- Reviewer: `REVIEW.md`
- Lead: `DEMO.md`
