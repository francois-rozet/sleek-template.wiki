## Theorems

Features of the [`theorems`](https://github.com/Donshel/sleek-template/blob/master/include/libraries/theorems.tex) library.

### Settings

* Renewing of `\qedsymbol` to a black square.

    ```latex
    \renewcommand{\qedsymbol}{$\blacksquare$}
    ```

### Environments

* `thm`, `lem`, `prop`, `proof`, `defn`, `hyp`, `meth`, `quest`, `answ`, `expl`, `rmk`, `note` and `tip` are theorem-like environments with slightly different display styles.

    ```latex
    \begin{env}[arg*]
        ...
    \end{env}
    ```

* `framedthm`, `framedlem`, `framedprop`, `framedprf`, `frameddefn`, `framedhyp`, `framedmeth`, `framedquest`, `framedansw` and `framedexpl` are framed environments with theorem titles.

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

### Examples

```latex
\begin{thm}[Triangle inequality]
    Let be a triangle in Euclidean space. Then the sum of the lengths of two of its sides always surpass or equals the length of the third.
\end{thm}
```
<p align="center">
    <img src="resources/libraries/theorems/jpg/thm.jpg" width="75%">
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
    <img src="resources/libraries/theorems/jpg/proof.jpg" width="75%">
</p>

```latex
\begin{framedthm}[Triangle inequality]{\label{thm:Triangle inequality}}
    Let be a triangle in Euclidean space. Then the sum of the lengths of two of its sides always surpass or equals the length of the third.
\end{framedthm}
```
<p align="center">
    <img src="resources/libraries/theorems/jpg/framedthm.jpg" width="75%">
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
    <img src="resources/libraries/theorems/jpg/framedprf.jpg" width="75%">
</p>

```latex
\begin{framedquest*}
    Based on the theorem \ref{thm:Triangle inequality}, what is the shortest path from a point $A$ to a point $B$ in Euclidean geometry ?
\end{framedquest*}
```
<div align="center">
    <img src="resources/libraries/theorems/jpg/framedquest_unnumbered.jpg" width="75%">
</div>
