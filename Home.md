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
    <img src="resources/mathematics/features/jpg/bk.jpg" width="40%">
</p>

* `\abs` and `\norm` are respectively the absolute value and the norm of their argument.
```latex
$$
    \abs{\frac{\pi}{2}} \quad \norm{\frac{\pi}{2}}
$$
```
<p align="center">
    <img src="resources/mathematics/features/jpg/norm.jpg" width="40%">
</p>

* `\fact` is meant to display the factorial of its argument which means adding `!` after it.
```latex
$$
    \fact{n} = \prod_{i = 1}^{n} i
$$
```
<p align="center">
    <img src="resources/mathematics/features/jpg/fact.jpg" width="40%">
</p>

* `\deriv` draws a roman `d`, typical to derivatives and integrals.
```latex
$$
    \frac{\deriv \bm{x}}{\deriv t} = \bm{v}
$$
```
<p align="center">
    <img src="resources/mathematics/features/jpg/deriv.jpg" width="40%">
</p>

#### Theorems

* `thm`, `lem`, `prop`, `proof`, `defn`, `hyp`, `meth`, `quest`, `answ`, `expl`, `rmk`, `note` and `tip` are theorem-like environments with slightly different display styles.
```latex
\begin{env}[arg*]
    ...
\end{env}
```

* `framedthm`, `framedlem`, `framedprop`, `framedprf`, `frameddefn`, `framedhyp`, `framedmeth`, `framedquest`, `framedansw` and `framedexpl` are framed environments with theorem's titles.
```latex
\begin{framedenv}[arg*]
    ...
\end{framedenv}
```
They all have an unnumbered version `framedenv*`.
```latex
\begin{framedenv*}
    ...
\end{framedenv*}
```

> `arg1*` is the optional given name.

##### Examples

```latex
\begin{thm}[Triangle inequality]
    Let be a triangle in Euclidean space. Then the sum of the lengths of two of its sides always surpass or equals the length of the third.
\end{thm}
```
<p align="center">
    <img src="resources/theorems/features/jpg/thm.jpg" width="75%">
</p>

```latex
\begin{proof}
    Let $a$, $b$ and $c$ be the lengths of the sides of a triangle in Euclidean space and $\alpha$, $\beta$, $\gamma$ their respective opposite angle. By the generalized Pythagoras' theorem, we have
    \begin{alignat*}{2}
                              &  & c^2 & = a^2 + b^2 - 2ab \cos\gamma \\
                              &  &     & \leq a^2 + b^2 + 2ab         \\
                              &  &     & \leq (a + b)^2               \\
        \Leftrightarrow \quad &  & c   & \leq a + b
    \end{alignat*}
    Therefore in any triangle, the sum of the lengths of two sides always surpass or equals the length of the third.
\end{proof}
```
<p align="center">
    <img src="resources/theorems/features/jpg/proof.jpg" width="75%">
</p>

###### Examples

```latex
\begin{framedthm}[Triangle inequality]{\label{thm:Triangle inequality}}
    Let be a triangle in Euclidean space. Then the sum of the lengths of two of its sides always surpass or equals the length of the third.
\end{framedthm}
```
<p align="center">
    <img src="resources/theorems/features/jpg/framedthm.jpg" width="75%">
</p>

```latex
\begin{framedprf}
    Let $a$, $b$ and $c$ be the lengths of the sides of a triangle in Euclidean space and $\alpha$, $\beta$, $\gamma$ their respective opposite angle. By the generalized Pythagoras' theorem, we have
    \begin{alignat*}{2}
                              &  & c^2 & = a^2 + b^2 - 2ab \cos\gamma \\
                              &  &     & \leq a^2 + b^2 + 2ab         \\
                              &  &     & \leq (a + b)^2               \\
        \Leftrightarrow \quad &  & c   & \leq a + b
    \end{alignat*}
    Therefore in any triangle, the sum of the lengths of two sides always surpass or equals the length of the third. \qedadd
\end{framedprf}
```
<p align="center">
    <img src="resources/theorems/features/jpg/framedprf.jpg" width="75%">
</p>

```latex
\begin{framedquest*}
    Based on the theorem \ref{thm:Triangle inequality}, what is the shortest path from a point $A$ to a point $B$ in Euclidean geometry ?
\end{framedquest*}
```
<p align="center">
    <img src="resources/theorems/features/jpg/framedquest_unnumbered.jpg" width="75%">
</p>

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

|       Package        | Description                                                              |
|:--------------------:|:------------------------------------------------------------------------ |
| [`SIunits`](siunits) | Provides tools to typeset phys­i­cal units fol­low­ing the S.I. rules.   |
| [`SIstyle`](sistyle) | Provides tools to nicely display numerical values with or without units. |

#### Theorems

|  Package   | Description                                         |
|:----------:|:--------------------------------------------------- |
|  `amsthm`  | Provides tools to define theorem-like environments. |
| `thmtools` | Provides the command `\listoftheorems`.             |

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
