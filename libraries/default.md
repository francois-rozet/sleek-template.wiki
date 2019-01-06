## Default

Features of the [`default`](https://github.com/Donshel/sleek-template/blob/master/include/libraries/default.tex) library.

### Settings

* Setting paper type to A4 (`a4paper`) and margins to `2.5cm`.

    ```latex
    \geometry{paper=a4paper,top=3.5cm,bottom=2.5cm,right=2.5cm,left=2.5cm}
    ```

    > `top` is set to `3.5cm` in order to let space for the header.

* Setting page style to `fancy` and choosing what is displayed in header and footer.

    ```latex
    \pagestyle{fancy}
    \fancyhead[L]{}
    \fancyhead[R]{\leftmark}
    \fancyfoot[C]{\thepage}
    ```

    > `L`, `R` and `C` mean left, right and center, respectively.

    > `\leftmark` is the current `section` in an `article` and the current `chapter` in a `report`.

* Removing the head rule.

    ```latex
    \renewcommand{\headrulewidth}{0pt}
    ```

* Restoring the text indentations to normal.

    ```latex
    \restoreparindent
    ```

    > This line is commented (`%`) by default.

### Commands

* `\romantableofcontents` displays the table of contents in a new page while temporarily changing the page numbering to `roman`.

    ```latex
    \romantableofcontents
    ```
