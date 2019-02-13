## SIstyle

Features of the [`sistyle`](https://ctan.org/pkg/sistyle) package.

### Commands

| Command | Display                    |    Arguments     |
|:-------:|:-------------------------- |:----------------:|
| `\num`  | Numerical value            |    `{value}`     |
|  `\SI`  | Numerical value with units | `{value}{units}` |

Where

* `value` follows the scientific formatting of numbers.
* `units` should be typeset using the [SIunits](SIunits.md) formatting.

### Examples

```latex
$$
    \num{1} \quad \num{1.0} \quad \num{-1} \quad \num{3.14159} \quad \num{e100} \quad \num{2.048e3}
$$
```
<p align="center">
    <img src="resources/packages/units/sistyle/jpg/example_num.jpg" width="50%">
</p>

```latex
$$
    \SI{9.81}{\meter\usk\second\rpsquared} \quad \SI{299.6e6}{\meter\per\second}
$$
```
<div align="center">
    <img src="resources/packages/units/sistyle/jpg/example_SI.jpg" width="50%">
</div>
