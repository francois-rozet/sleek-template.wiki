# Welcome

This wiki acts both as a sleek-template [features' wiki](#features) and a latex essential [packages inventory](#packages).

## Features

In addition to being highly modular, Sleek Template has some built-in latex features such as additional macros, commands and environments.

#### Mathematics

* `\rbk`, `\sbk` and `\cbk` are macros that draw respectively round, square and curly brackets around their argument.
```latex
$$
    \rbk{\frac{\pi}{2}} \quad \sbk{\frac{\pi}{2}} \quad \cbk{\frac{\pi}{2}}
$$
```
<p align="center">
    <img src="resources/jpg/mathematics/features/bk.jpg" width="40%">
</p>

* `\fact` is meant to display the factorial of its argument which means adding `!` after it.
```latex
$$
    \fact{n} = \prod_{i = 1}^{n} i
$$
```
<p align="center">
    <img src="resources/jpg/mathematics/features/fact.jpg" width="40%">
</p>

* `\deriv` draws a roman `d`, typical to derivatives and integrals.
```latex
$$
    \frac{\deriv \bm{x}}{\deriv t} = \bm{v}
$$
```
<p align="center">
    <img src="resources/jpg/mathematics/features/deriv.jpg" width="40%">
</p>

#### Theorems

```latex
\begin{env}[arg1*]
    ...
\end{env}
```

Where

* `env` can take the values `thm`, `proof`, `lem`, `prop`, `defn`, `hyp`, `quest`, `answ`, `expl`, `rmk`, `note` or `tip` for common theorem-like environments and `framedthm`, `framedprf`, `frameddefn`, `framedquest` or `framedansw` for framed ones.

* `arg1*` is the optional given name.

## Packages

#### Mathematics

|      Package       | Description                                                                   |
|:------------------:|:----------------------------------------------------------------------------- |
|     `amsmath`      | Provides environments (`align`, `alignat`, ...) to display aligned equations. |
|     `amssymb`      | Provides additional math symbols.                                             |
|        `bm`        | Defines the com­mand `\bm` which makes its ar­gu­ment bold.                   |
| [`cancel`](cancel) | Defines commands to cross out math formulas.                                  |
|  [`esint`](esint)  | Provides al­ter­nate in­te­gral sym­bols.                                     |

#### Units

|                Package                 | Description                                                              |
|:--------------------------------------:|:------------------------------------------------------------------------ |
| [`SIunits`](siunits) | Provides tools to typeset phys­i­cal units fol­low­ing the S.I. rules.   |
| [`SIstyle`](sistyle) | Provides tools to nicely display numerical values with or without units. |

#### Figures

|                   Package                   | Description                                                     |
|:-------------------------------------------:|:--------------------------------------------------------------- |
|                   `float`                   | Provides the `h` positioning letter for floats.                 |
|                  `caption`                  | Pro­vides ways to customize cap­tions in floating environments. |
|                   `array`                   | Modifies some `array` and `tabular` settings.                   |
| [`multicol`](multicol) | Defines commands to concatenate multiple columns.               |
| [`multirow`](multirow) | Defines commands to concatenate multiple rows.                  |

#### Others

|                Package                | Description                                                               |
|:-------------------------------------:|:------------------------------------------------------------------------- |
| [`lipsum`](lipsum) | Gives access to the *Lorem Ip­sum* text.                                  |
| [`mhchem`](mhchem) | Defines a chemical environment to typeset chemical formulas or equations. |
