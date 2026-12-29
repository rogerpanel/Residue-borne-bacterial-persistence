# Anonymous review package

This archive holds the LaTeX source and the compiled PDF of a manuscript
submitted for double-anonymous peer review.

Author names, affiliations, funding, acknowledgements, repository identifiers
and the project README have been withheld. They are removed from the source in
this package, not merely switched off, so recompiling will not reveal them.

## Compiling

    latexmk -pdf main.tex

`main.pdf` is included for reviewers who would rather not compile.

## Data status

Quantitative values in this version are generated from the declared parameter
priors rather than measured, and every figure and table built from them is
stamped accordingly in the document itself. The front matter states what the
paper offers for assessment and what it does not claim.
