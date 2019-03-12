## Siuntix

Features of the [`siuntix`](https://ctan.org/pkg/siuntix) package.

### Commands

#### Units

<div align="center">
    <img src="resources/packages/units/siunitx/jpg/units.jpg" width="60%">
</div>

#### Operators

|    Command    | Description     | Positioning |
|:-------------:|:--------------- |:-----------:|
|    `\per`     | Inverse         |   Before    |
|  `\squared`   | Square          |    After    |
|   `\cubed`    | Cube            |    After    |

#### Display

| Command | Display                    |    Arguments     |
|:-------:|:-------------------------- |:----------------:|
| `\num`  | Numerical value            |    `{value}`     |
|  `\si`  | Units                      |    `{units}`     |
|  `\SI`  | Numerical value with units | `{value}{units}` |

Where `value` follows the scientific formatting of numbers.

### Examples

```latex
$$
    \num{1} \quad \num{1.0} \quad \num{-1} \quad \num{3.14159} \quad \num{e100} \quad \num{2.048e3}
$$
```
<p align="center">
    <img src="resources/packages/units/siunitx/jpg/example_num.jpg" width="50%">
</p>

```latex
$$
    \si{\joule} = \si{\newton\meter} = \si{\kilogram\meter\per\second\squared\meter} = \si{\kilogram\meter\squared\per\second\squared}
$$
```
<div align="center">
    <img src="resources/packages/units/siunitx/jpg/example_lowercase_si.jpg" width="50%">
</div>

```latex
$$
    \SI{9.81}{\meter\per\second\squared} \quad \SI{299.6e6}{\meter\per\second}
$$
```
<div align="center">
    <img src="resources/packages/units/siunitx/jpg/example_uppercase_si.jpg" width="50%">
</div>
