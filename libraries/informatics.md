## Informatics

Features of the [`informatics`](https://github.com/Donshel/sleek-template/blob/master/include/libraries/informatics.tex) library.

### Commands

* `\Nstyle` creates a version of an existing listing style with line numbering.

    ```latex
    \Nstyle{java}
    ...
    \begin{lstlisting}[style=Njava]
    ```

* `\Fstyle` creates a version of an existing listing style with an all around frame.

    ```latex
    \Nstyle{python}
    ...
    \begin{lstlisting}[style=Fpython]
    ```

* `\tbFstyle` creates a version of an existing listing style with a top and bottom frame.

    ```latex
    \tbFstyle{matlab}
    ...
    \begin{lstlisting}[style=tbFmatlab]
    ```

* `\NFstyle` creates a version of an existing listing style with line numbering and an all around frame.

    ```latex
    \NFstyle{c}
    ...
    \begin{lstlisting}[style=NFc]
    ```
    > In the process of generating `NFstyle`, `Fstyle` is also generated.

* `\NtbFstyle` creates a version of an existing listing style with line numbering and a top and bottom frame.

    ```latex
    \NtbFstyle{cpp}
    ...
    \begin{lstlisting}[style=NtbFcpp]
    ```
    > In the process of generating `NtbFstyle`, `tbFstyle` is also generated.

### Styles

Some styles are already built-in within the library.

* `default` is a neutral style : no line numbering, no frame, only good old black code. However, `N`, `F`, `tbF`, `NF` and `NtbF` versions of `default` are also provided.

* `monokai` is an all-framed style reproducing the iconic Monokai colormap. The `N` version of `monokai` is provided as well.

If you wish to use a language with one of the above style, take care of doing so _before_ setting the style.

```latex
\begin{lstlisting}[language=fortran, style=monokai]
```

### Languages

A few programming languages have their own style built-in.

| Languages |  Style   |
|:---------:|:--------:|
|     C     |   `c`    |
|    C++    |  `cpp`   |
|  MATLAB   | `matlab` |
|  Python   | `python` |
|   Java    |  `java`  |

However, feel free to add further languages to the library.

### Examples

```latex
\Nstyle{python}
\begin{listing}[style=Npython]
import numpy as np # Unnecessary import

a, b = 1, 2

if a < b:
    print(str(a) + " is smaller than " + str(b))
\end{listing}
```
<p align="center">
    <img src="resources/libraries/informatics/jpg/example.jpg" width="50%">
</p>

Writing this code in a file `stupid-script.py` and using the command `\lstinputlisting` has the exact same output.

```latex
\Nstyle{python}
\lstinputlisting[style=Npython]{stupid-script.py}
```
