# Demo task: word counter

Build a tiny Python function that counts whitespace-separated words.

## Function contract

```python
count_words(text: str) -> int
```

## Counting rules

- Words are separated by whitespace.
- An empty string or a string containing only whitespace has zero words.
- Punctuation stays attached to a word; for example, `hello,` is one word.

## Examples

| Text | Expected count |
| --- | ---: |
| `""` | 0 |
| `"   "` | 0 |
| `"hello"` | 1 |
| `"hello world"` | 2 |
| `"hello, world!"` | 2 |
| `"one\ntwo\tthree"` | 3 |

## Constraints

- Use only the Python standard library.
- Use `unittest` for tests.
- Do not build a UI or call an external service.

## Expected artifacts and owners

- Analyst: `REQUIREMENTS.md` and `DESIGN.md`
- Developer: `word_count.py` and `test_word_count.py`
- Reviewer: `REVIEW.md`
- Lead: `DEMO.md`
