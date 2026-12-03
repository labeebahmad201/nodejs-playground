# Character Ranges Without `ord`

*Python compares one-character strings by code point, so `"a" <= ch <= "z"` already is an ASCII range check. `ord` is only needed when the integer itself is the value.*

Part of the [`leetcode/`](../) techniques.

## The equivalence

For a one-character string, lexicographic order is just code-point order. These two checks are the same:

```python
def isDigit(ch: str) -> bool:
    return "0" <= ch <= "9"

def isDigit(ch: str) -> bool:
    return ord("0") <= ord(ch) <= ord("9")
```

`ord("0")` is `48`, `ord("9")` is `57`, `ord("a")` is `97`, and `ord("z")` is `122`. The chained comparison is `"0" <= ch and ch <= "9"`, and each step compares code points.

## The useful shape

```python
def isAlphanumeric(ch: str) -> bool:
    lower = ch.lower()
    return "0" <= lower <= "9" or "a" <= lower <= "z"
```

Lowercase first when case should not matter. Digits are unaffected. The two ranges also exclude the ASCII punctuation between them: `"["` is `91`, which is after `"Z"` (`90`) and before `"a"` (`97`), so `"a" <= "[" <= "z"` is false.

## When to keep `ord`

Use `ord` when the number itself is needed: arithmetic on the code, a lookup array such as `ord(ch) - ord("a")`, or converting back with `chr`. For a yes-or-no range check, comparing the character directly says the rule with less noise.

## The caveat

The one-character assumption matters. With arbitrary Unicode, `.lower()` can return multiple code points, and a lexicographic range comparison is not a single code-point range. For LeetCode's printable-ASCII inputs, every character is exactly one code point. Outside that constraint, use `str.isalnum()` or normalize the text explicitly.

## To remember

One-character strings compare by code point, so `"a" <= ch <= "z"` is the ASCII range check. Lowercase first, keep `ord` for arithmetic, and do not assume the same shortcut for multi-character or arbitrary Unicode strings.
