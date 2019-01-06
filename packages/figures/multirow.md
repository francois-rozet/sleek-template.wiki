## Multirow

Features of the [`multirow`](https://ctan.org/pkg/multirow) package.

### Commands

|   Command   | Description                   |       Arguments       |
|:-----------:|:----------------------------- |:---------------------:|
| `\multirow` | Concatenates boxes vertically | `{n}{width}{content}` |

Where

* `n` is the number of boxes to concatenate.
* `width` is the width of the created box.
* `content` is the content of the created box.

#### Examples

```latex
\begin{tabular}{|l|c|r|}
    \hline
    \multirow{3}{2cm}{a} &   b   &    c \\ \cline{2-3}
                         &  de   &   fg \\ \cline{2-3}
                         &  hij  &  klm \\ \hline
    nopq                 & rstuv & wxyz \\ \hline
\end{tabular}
```
<p align="center">
    <img src="resources/packages/figures/multirow/jpg/example.jpg" width="40%">
</p>

> `\cline{a-b}` draws an horizontal line from the box number `a` to the box number `b`.
