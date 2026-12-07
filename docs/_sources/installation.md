# Installation

`elise_prompt` needs Python 3.10 or later and only packages from PyPI (NumPy, SciPy, pandas, xarray, netCDF4, Plotly).

```bash
git clone https://github.com/Tristanovsk/elise_prompt.git
cd elise_prompt
pip install -e .
```

Optional extras:

```bash
pip install -e ".[sound]"     # MIDI export of the gestures (mido)
pip install -e ".[parquet]"   # Parquet export of the per-student files (pyarrow)
pip install -e ".[test]"      # pytest
```

## Data location

The Motive CSV exports are not distributed with the package. Their directory is read from environment variables:

| variable | default | content |
|---|---|---|
| `ELISE_PROMPT_DATA` | `../PROMPT` next to the repository | Motive CSV exports (`Take <date> <hh>_<mm>_<group>_<label>.csv`) |
| `ELISE_PROMPT_METADATA` | `elise_prompt_metadata.csv` in the data directory | metadata table (students, interfaces, instructions) |
| `ELISE_PROMPT_OUTPUT` | `../output` next to the repository | dashboards, sounds and per-student files |

## Memory and time

Only the 21 body bones of the skeletons are read. The dashboard of the largest take (3.6 min at 120 Hz, 0.69 GB of CSV)
takes about 2 minutes and 0.9 GB of memory; a take at 30 Hz takes about 30 s. Use `frame_step=4` (`--frame-step 4`)
to work at 30 Hz.

## Documentation

```bash
pip install -r docs/requirements.txt
cd docs
make html
```
