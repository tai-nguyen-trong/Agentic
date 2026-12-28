# Demo task: shopping cart total

Build a tiny Python function that calculates a discounted shopping-cart total.

## Function contract

```python
calculate_total(prices: list[float], discount_percent: float = 0) -> float
```

## Calculation rules

1. Add all prices together.
2. Apply `discount_percent` as a percentage off the sum.
3. Round the final total to two decimal places.
4. An empty price list returns `0.0`.
5. `discount_percent` is between 0 and 100; behavior outside that range is not required.

## Examples

| Call | Expected result |
| --- | ---: |
| `calculate_total([10, 20])` | 30.0 |
| `calculate_total([10, 20], 10)` | 27.0 |
| `calculate_total([9.99, 5.01])` | 15.0 |
| `calculate_total([], 25)` | 0.0 |

## Constraints

- Use only the Python standard library.
- Use `unittest` for tests.
- Do not build a UI or call an external service.

## Expected artifacts and owners

- Analyst: `REQUIREMENTS.md` and `DESIGN.md`
- Developer: `shopping_cart.py` and `test_shopping_cart.py`
- Reviewer: `REVIEW.md`
- Lead: `DEMO.md`
