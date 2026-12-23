# Data

Place the Latin Hypercube Sampling dataset here as `LHS.csv`.

The data file is not included in this repository.

Expected columns:

- `x1`, `x2`, `x3`, `x4`, `x5`, `x6`, `x7`, `x8` — design variables
- `Tot-Deformation-Max` — maximum total deformation
- `Stress-Max` — maximum stress
- `Life-Min` — minimum fatigue life

The notebooks resolve `LHS.csv` automatically from this `data/` directory or
from the current/notebook directory.
