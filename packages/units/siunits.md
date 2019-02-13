## SIunits

Features of the [`SIunits`](https://ctan.org/pkg/siunits) package.

> Since `\usepackage` command is case sensitive, this package has to be called with uppercase `SI`.

### Commands

#### Units

<div align="center">
    <img src="resources/packages/units/siunits/jpg/commands.jpg" width="60%">
</div>

#### Operators

|    Command    | Description     | Positioning |
|:-------------:|:--------------- |:-----------:|
|    `\usk`     | Product dot     |   Between   |
|    `\per`     | Division slash  |   Between   |
|  `\squaren`   | Square          |   Before    |
|  `\squared`   | Square          |    After    |
|   `\cubed`    | Cube            |    After    |
| `\reciprocal` | Inverse         |    After    |
| `\rpsquared`  | Inversed square |    After    |

### Examples

```latex
$$
    \joule = \newton\usk\meter = \kilogram\usk\meter\usk\second\rpsquared\usk\meter = \kilogram\usk\square\meter\per\second\squared
$$
```
<div align="center">
    <img src="resources/packages/units/siunits/jpg/example.jpg" width="50%">
</div>
