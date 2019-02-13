## Mhchem

Features of the [`mhchem`](https://ctan.org/pkg/mhchem) package.

### Commands

| Command | Description                  |  Arguments  |
|:-------:|:---------------------------- |:-----------:|
|  `\ce`  | Opens a chemical environment | `{content}` |

Where `content` is a chemical expression such as formulas or equations.

#### Equation symbols

```latex
\ce{A + B} \quad \ce{A - B} \quad \ce{A * B}
```
<div align="center">
    <img src="resources/packages/others/mhchem/jpg/symbols.jpg" width="80%">
</div>

#### Arrows

```latex
\ce{A -> B} \; \ce{A <- B} \; \ce{A <-> B} \; \ce{A <--> B} \; \ce{A <=> B} \; \ce{A <=>> B} \; \ce{A <<=> B} \; \ce{A ->[C] B}
```
<div align="center">
    <img src="resources/packages/others/mhchem/jpg/arrows.jpg" width="80%">
</div>

#### Bonds

```latex
\ce{A-B} \quad \ce{A=B} \quad \ce{A#B}
```
or
```latex
\ce{A\bond{1}B} \quad \ce{A\bond{2}B} \quad \ce{A\bond{3}B}
```
<div align="center">
    <img src="resources/packages/others/mhchem/jpg/bonds.jpg" width="80%">
</div>

#### Exponents & subscripts

```latex
\ce{H2} \quad \ce{H^+} \quad \ce{O^{-2}} \quad \ce{CaCO3}
```
<div align="center">
    <img src="resources/packages/others/mhchem/jpg/exponents_subscripts.jpg" width="80%">
</div>

### Examples

```latex
\ce{H2SO4 + H2O <=>[H2O] HSO4^- + H3O^+}
```
<p align="center">
    <img src="resources/packages/others/mhchem/jpg/example_1.jpg" width="80%">
</p>

```latex
\ce{6CO2 + 6H2O ->[\text{Light}] C6H12O6 + 6O2}
```
<div align="center">
    <img src="resources/packages/others/mhchem/jpg/example_2.jpg" width="80%">
</div>
