## Figures

Features of the [`figures`](https://github.com/Donshel/sleek-template/blob/master/include/libraries/figures.tex) library.

### Settings

* Increasing `array` and `tabular` line height by a factor `1.2`.

    ```latex
    \renewcommand{\arraystretch}{1.2}
    ```

### Commands

* `\noskipcaption` adds a caption to the current floating environment while removing the vertical skip after the environment.

    ```latex
    \begin{float}
        ...
        \noskipcaption{...}
    \end{float}
    ```
