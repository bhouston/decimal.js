# VerifyScript contracts

This branch adds [VerifyScript](https://verifyscript.org) contracts to the digit calculations of `decimal.mjs`, the ES module.

```sh
npx verifyscript@0.0.22 check --isolated decimal.mjs
```

The check verifies 41 functions with no diagnostics. It takes about one minute.

VerifyScript cannot check methods on a prototype, functions that use `this` outside a class, or functions that create or change a Decimal. The branch therefore moves calculations into small functions in the same file. The public methods use them. For example, `plus` uses `addWords`, and `times` uses `multiplyWords`.

The contracts cover:

- the sum, the product and the difference of arrays of base 1e7 words, and the merge of the words that `sum` adds
- comparisons, signs, decimal places, precision, and whether a number is whole or odd
- the decision whether to round up, for all nine rounding modes, and the check of the five rounding digits
- the texts in exponential and fixed-point notation, groups of digits, and conversions between bases
- the exponents of words, the quadrant of an angle, and the checks of integer arguments

`decimal.js`, the file for CommonJS and browsers, holds the same code without the changes of this branch.
