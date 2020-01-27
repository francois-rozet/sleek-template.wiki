## Units

Features of the [`units`](https://github.com/Donshel/sleek-template/blob/master/include/libraries/units.tex) library.

### Settings

* If a decimal sign is defined, use it.

    ```latex
    \ifx\decimalsign\undefined
    \else
        \sisetup{output-decimal-marker = \decimalsign}
    \fi
    ```
