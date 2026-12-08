


# Separate Primitive Policy (S2P) Report for Course Algorithm Analysis and Design

This repository contains a Jupyter Notebook that compares two simplified reinforcement-learning policies for a discrete peg-in-hole assembly task:

- **Joint policy:** learns locating and insertion actions together.
- **Separate policy:** learns the locating and insertion primitives independently.

The implementation is an educational analogue used to analyze the S2P concept. It is **not** a reproduction of S2P-DrQ-v2 or a full visual robotics system.

## Overview

The simulated robot has a peg state represented by:

```text
(x, y, depth)
```

- `x`, `y`: peg position on a `7 x 7` grid, ranging from `-3` to `3`
- `depth`: insertion progress with values from `0` to `2`

The locating primitive moves the peg by one grid unit in a horizontal or vertical direction. The insertion primitive holds, inserts one unit, or inserts two units.

The task is successful when the insertion depth reaches `2`.

## Implemented Policies

### Joint

The joint policy uses one Q-table that maps observations to combined locate-and-insert actions.

### Separate

The separate policy uses two Q-tables:

- One table for locating actions
- One table for insertion actions

This structure models the idea of decomposing the assembly task into separate primitives.

## Evaluation

Both policies are evaluated using five random seeds. Performance is reported after 100, 200, 400, 800, and 1200 training episodes.

The fixed evaluation set contains all 48 possible nonzero starting offsets, repeated twice.

| Metric | Description |
|---|---|
| Success | Percentage of evaluation episodes that complete the task |
| Cycles | Average number of steps used |
| Collisions | Average number of collision events |
| Return | Average cumulative reward |

## Example Results

The notebook saved the following output to `s2p_demo_results.npz`:

```text
Joint
 100 success= 85.21% +/- 3.05 pp cycles= 5.54 collisions= 2.65 return=-1.19
 200 success= 95.62% +/- 4.81 pp cycles= 3.47 collisions= 0.98 return= 3.38
 400 success= 99.58% +/- 0.83 pp cycles= 2.60 collisions= 0.16 return= 5.51
 800 success=100.00% +/- 0.00 pp cycles= 2.55 collisions= 0.16 return= 5.59
1200 success=100.00% +/- 0.00 pp cycles= 2.55 collisions= 0.16 return= 5.59

Separate
 100 success= 65.42% +/- 11.23 pp cycles= 6.26 collisions= 0.28 return= 0.31
 200 success= 88.33% +/- 7.86 pp cycles= 3.76 collisions= 0.03 return= 4.08
 400 success= 99.17% +/- 1.67 pp cycles= 2.62 collisions= 0.05 return= 5.62
 800 success=100.00% +/- 0.00 pp cycles= 2.54 collisions= 0.00 return= 5.81
1200 success=100.00% +/- 0.00 pp cycles= 2.54 collisions= 0.00 return= 5.81
```

The separate policy achieves a lower collision rate in this toy environment. These values are demonstrations of the learning setup rather than benchmarks for real robot systems.

## Requirements

- Python 3
- NumPy
- Jupyter Notebook or JupyterLab

Install Jupyter and NumPy when they are not already available:

```bash
python -m pip install numpy notebook
```

## How to Run

1. Open a terminal in the repository directory.
2. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

3. Open `report code.ipynb`.
4. Run all notebook cells.

You can also run the notebook's Python implementation through Jupyter or export the code to a `.py` file.

To rerun the main script after exporting the code:

```bash
python report_code.py
```

## Repository Contents

```text
.
|-- README.md
|-- report code.ipynb
`-- s2p_demo_results.npz
```

- `report code.ipynb`: notebook implementation and printed experiment output
- `s2p_demo_results.npz`: NumPy archive containing the experiment results
- `README.md`: project documentation

## Loading Saved Results

Use NumPy to inspect the saved results:

```python
import numpy as np

results = np.load("s2p_demo_results.npz")

print(results.files)
print(results["Joint"].shape)
print(results["Separate"].shape)
```

The results array contains columns for:

1. Success
2. Cycles
3. Collisions
4. Return

## Limitations

- No physical peg, hole, camera, or robot simulator is used.
- Images are represented by a small synthetic two-channel grid.
- Actions are discretized and the state space is manually simplified.
- The Q-learning update is a didactic approximation.
- Reported performance should not be interpreted as physical robot performance or a direct reproduction of a published S2P implementation.
