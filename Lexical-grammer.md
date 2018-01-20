## Text encoding

The encoding of source code must be UTF-8 strictly.
Otherwise, you will get following error.

```
TokenError:Invalid UTF-8 sequence
```

## Line terminating

The end-of-line character must be LF (\n).
Any control characters except LF(\n) and TAB(\t) causes following error.

```
TokenError:Unknown character '\r'
```

Expressions in parentheses, brackets or curly braces can be split over more than one physical line.

```
let a = (b + c + d +
         e + f + g)
```

Semicolon splits a physical line over more than one logical line.
```
let a = 10; puts a
```
