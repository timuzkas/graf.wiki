# otter

Otter is a small symbolic-to-numeric math engine that parses a single line of graphing notation, identifies what it represents, and compiles it into **real-valued** ( no complex for now sowy :< ) functions that can then be sampled and evaluated.

It is the math engine behind Graf and also, it exposes a pretty simple python API which you can freely use. It basically has only two functions - one to parse an expression and another to then evaluate the callback that the parser has returned.


## Synopsis

```python
from otter import parse_relation

curve = parse_relation("y = x^2")
curve.evaluate(3, 0)   # 9.0
```

`parse_relation(source, variables, functions) -> ParsedRelation`

## Input basics

- Case-insensitive. ( meaning `SIN(X)`, `Pi`, `Y = ...` all work )
- Numbers. ( `2`, `1.5`, `.5`, `1e-3`, `2E+4` )
- Implicit multiplication. ( `2x`, `3(x+1)`, `2sin(x)`, `x(y+1)` )
- Adjacent letters split greedily into known names. (`xy` = `x*y`,
  `pix` = `pi*x`, `ex` = `e*x` )
- Whitespace is ignored.

## Operators


| Operator        | Meaning                                      |
| --------------- | -------------------------------------------- |
| `+x` `-x`       | unary sign                                   |
| `^`             | power (right-associative)                    |
| `!`             | factorial, postfix (non-negative integers)   |
| `°` (or `~`)    | degrees to radians, postfix                   |
| `*` `/` `%`     | multiply, divide, modulo                     |
| `+` `-`         | add, subtract                                 |
| `<` `<=` `>` `>=` `!=` `==` | comparison, yields `0` or `1`    |
| `=`             | relation / assignment (one per row!!)          |

## Built-in functions

`sin` `cos` `tan` `asin` `acos` `atan` `sqrt` `abs` `exp`
`ln` (natural log) `log` (base 10) `floor` `ceil`

Functions always need parentheses: `sin(x)` ( `sin x` is an error! )

Some helpers take a function as their argument: 

| Call                    | Result                                    |
| ----------------------- | ----------------------------------------- |
| `derivative(f, x)`      | numerical derivative at `x`               |
| `integral(f, a, b)`     | numerical integral over `[a, b]`          |
| `table(f, [x1, x2, ...])` | list of `(x, f(x))` points              |

Examples: `derivative(sin, 2)`, `integral(f, 0, 1)`, `table(f, [1, 2, 3])`.

## Constants

`pi`, `e`

## Special variables

| Name      | Meaning                                              |
| --------- | ---------------------------------------------------- |
| `x`, `y`  | graph coordinates                                    |
| `t`       | parametric parameter                                 |
| `theta`   | polar angle                                          |
| `ans`     | previous row's numeric answer                        |
| `ans[n]`  | nth previous answer, 1-based (`ans[1]` = most recent) |

## Rows

Each row is one of the following. Order matters: later rows can use names
defined earlier.

| You write                          | Kind         |
| ---------------------------------- | ------------ |
| `y = x^2`                          | explicit curve |
| `x^2`                              | explicit curve (bare expression) |
| `2 + 3`                            | scalar answer |
| `a = 2`                            | assignment |
| `a = 2 [-5, 5, 0.5]`               | assignment with slider defintion |
| `f(x) = x^2 + 1`                   | function definition |
| `f(x, y) = x + y`                  | multi-argument function |
| `r = 1 + cos(theta)`               | polar curve |
| `(cos(t), sin(t))`                 | parametric curve |
| `(1, 2)`                           | point |
| `[(1,2), (3,4)]`                   | list (drawn as points) |
| `polygon((1,2),(3,4),(5,1))`       | polygon |
| `polygon([(1,2),(3,4)])`           | polygon from a list |
| `polygon([1,2,3], [4,5,6])`        | polygon from x's and y's |
| `x^2 + y^2 = 4`                    | implicit curve |
| `y < x + 1`                        | inequality (filled region) |
| `{x < 0: -1, x >= 0: 1}`           | piecewise |

## Sliders

A constant assignment becomes a slider automatically and its value can be changed in the UI, HOWEVER, you can override its range by
appending `[min, max, step]`:

```
a = 2 [-5, 5, 0.5]
```

Bounds must be finite constants with `min < max` and `step > 0`.

## Domain and conditions

Append trailing `{condition}` groups to restrict where a row is drawn.
Stacking them means AND:

```
y = sqrt(x){x > 0}
2x^a{x > 1}{y > 2}
```

_p.s._: use a colon (`{cond: value}`) to write a piecewise branch instead.

## Errors

Bad input raises `ExpressionError` with a short message.

The message should be descriptive, but most of the time its one of those issues:

- Unknown name ( typo or it doesn't exist in otter )
- Function written without parentheses.
- Trying to redefine a constant or built-in.
- Function parameters that aren't names.
- More than one relation operator in a row.
- Slider range not `min < max` with a positive step.
- Factorial of a negative or non-integer value.
