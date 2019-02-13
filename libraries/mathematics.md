## Mathematics

Features of the [`mathematics`](https://github.com/Donshel/sleek-template/blob/master/include/libraries/mathematics.tex) library.

### Macros

* `\rbk`, `\sbk` and `\cbk` are macros that draw respectively round, square and curly brackets around their argument.

    ```latex
    $$
        \rbk{\frac{\pi}{2}} \quad \sbk{\frac{\pi}{2}} \quad \cbk{\frac{\pi}{2}}
    $$
    ```
    <div align="center">
        <img src="resources/libraries/mathematics/jpg/bk.jpg" width="40%">
    </div>

* `\abs` and `\norm` are respectively the absolute value and the norm of their argument.

    ```latex
    $$
        \abs{\frac{\pi}{2}} \quad \norm{\frac{\pi}{2}}
    $$
    ```
    <div align="center">
        <img src="resources/libraries/mathematics/jpg/norm.jpg" width="40%">
    </div>

* `\fact` is meant to display the factorial of its argument which means it adds an exclamation mark to it.

    ```latex
    $$
        \fact{n} = \prod_{i = 1}^{n} i
    $$
    ```
    <div align="center">
        <img src="resources/libraries/mathematics/jpg/fact.jpg" width="40%">
    </div>

* `\deriv` draws a roman `d`, typical to derivatives and integrals.

    ```latex
    $$
        \frac{\deriv \bm{x}}{\deriv t} = \bm{v}
    $$
    ```
    <div align="center">
        <img src="resources/libraries/mathematics/jpg/deriv.jpg" width="40%">
    </div>
