# Usage

## 1. List the sessions and prepare the metadata

```python
from elise_prompt import list_takes, metadata_template

list_takes()            # date, time, group, label, frame rate, duration and avatars of each take
metadata_template(out_csv='PROMPT/elise_prompt_metadata.csv')
```

The metadata table has one row per take and avatar. Fill in the columns `student` (first name, prefilled with the
avatar name), `interface` (musical interface played) and `instructions` (instructions of the take); the table is then
used by all the steps below. Running `metadata_template` again only appends the rows of new takes.

When the session log (spreadsheet of the session) is available, `elise-prompt log` fills the table from it instead
(interface, instructions, scene, group status, videos and room recording): see [the data page](data.md).

## 2. Process a take

```python
from elise_prompt import load_metadata, process_take

take = process_take('PROMPT/Take 2026-01-22 14_04_Groupe2_Impro_1.csv', metadata=load_metadata())
```

{func}`~elise_prompt.pipeline.process_take` reads the take ({func}`~elise_prompt.io.read_take`), cleans it
({func}`~elise_prompt.clean.clean`), computes the kinematics ({func}`~elise_prompt.features.kinematics`) and detects the
gestures ({func}`~elise_prompt.gestures.detect_gestures`). The returned {class}`~elise_prompt.pipeline.Take` holds:

| attribute | content |
|---|---|
| `raw` | `xarray.Dataset` as read: `position` (time, avatar, bone, axis) in m, `quaternion` (time, avatar, bone, quat) |
| `cleaned` | cleaned data, with `glitch` and `lost` flags |
| `kin` | `velocity`, `speed`, `acceleration`, `jerk`, `angular_speed`, `qom` (quantity of motion), `body` (body-centered positions) |
| `gestures` | `pandas.DataFrame`, one row per gesture |
| `quality` | data quality per avatar |

## 3. One file per student

```python
from elise_prompt import export_avatars

export_avatars(take.cleaned, 'output/avatars', fmt='nc', metadata=load_metadata())
```

NetCDF files keep the metadata (student, interface, session, instructions) in their attributes; CSV and Parquet files
get a JSON sidecar.

## 4. Dashboards and sound

```python
take.dashboard('output/take.html')
take.sonify('output/take.wav', speed=1.5, scale='dorian')
```

and for the gesture catalog of all the sessions:

```python
import pandas as pd
from elise_prompt import list_takes
from elise_prompt.gestures import cluster_gestures, catalog
from elise_prompt.dashboard import catalog_dashboard

g = pd.concat([process_take(p, metadata=load_metadata()).gestures for p in list_takes().path])
g = cluster_gestures(g)
catalog(g, by=('interface', 'function_hint'))
catalog_dashboard(g, 'output/gesture_catalog.html')
```

## Command line

The same steps are available from the `elise-prompt` command (`elise-prompt <command> --help`):
`takes`, `template`, `split`, `dashboard`, `catalog`, `sonify`. Add `--anonymize` for outputs to be shared.
