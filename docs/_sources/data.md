# Data: Motive exports of the PROMPT sessions

Each session (take) is recorded with an OptiTrack system and exported from Motive as a CSV file (format 1.24) of 2 to
4 minutes, at 120 Hz or 30 Hz. A take usually holds four students (a quartet), each one tracked as a skeleton
(avatar) named after the student.

## Objects of a take

| | markers | skeleton bones (segments) |
|---|---|---|
| number per avatar | 41 | 51 |
| nature | points seen by the cameras | virtual bones computed by Motive |
| data | position (X Y Z) | orientation (quaternion X Y Z W) and position (X Y Z) |
| columns per avatar | 123 | 357 |
| use | control, check, precise point trajectories | gestures and postures |

The export also holds *unlabeled* markers (`Unlabeled 1528`...), points that Motive could not assign to a skeleton.
Only the bones are read by {func}`~elise_prompt.io.read_take`.

## File layout

Seven header lines precede the data:

1. take metadata as key, value pairs: `Take Name`, `Capture Frame Rate`, `Export Frame Rate`, `Capture Start Time`,
   `Total Exported Frames`, `Rotation Type` (Quaternion), `Length Units` (Millimeters), `Coordinate Space` (Global);
2. empty line;
3. object type of each column: `Bone`, `Bone Marker` or `Marker`;
4. object name `<avatar>:<bone>`; the root bone (hips) is named after the avatar (`Ann:Ann`) and is renamed `Hip`;
5. object ID;
6. quantity: `Rotation` or `Position`;
7. `Frame`, `Time (Seconds)` and the component (X, Y, Z, W) of each column.

The positions are in millimeters in the global frame of the room, Y up; they are converted to meters.

The `Capture Start Time` is written on a 12-hour clock without AM/PM (`01.59.11` for a take at 14:00): the date and
time of the take are taken from its name, `Take <date> <hh>_<mm>_<group>_<label>`
({func}`~elise_prompt.session.parse_take_name`).

## Bones

| # | bones | kept |
|---|---|---|
| 1-5 | Hip (root), Ab (abdomen), Chest, Neck, Head | yes |
| 6-9 | LShoulder, LUArm (upper arm), LFArm (forearm), LHand | yes |
| 10-24 | left fingers: LThumb1-3, LIndex1-3, LMiddle1-3, LRing1-3, LPinky1-3 | no |
| 25-28 | RShoulder, RUArm, RFArm, RHand | yes |
| 29-43 | right fingers | no |
| 44-47 | LThigh, LShin, LFoot, LToe | yes |
| 48-51 | RThigh, RShin, RFoot, RToe | yes |

No marker is placed on the fingers: their bones are computed by Motive without information and are dropped by default
(list in {data}`elise_prompt.skeleton.BODY`; use {data}`elise_prompt.skeleton.ALL_BONES` to keep them).

## Sessions of January 22, 2026

| take | group | label | rate (Hz) | size |
|---|---|---|---|---|
| 12:11 | Groupe1 | Impro1 | 120 | 0.40 GB |
| 12:17 | Groupe1 | Impro2Bis | 30 | 0.14 GB |
| 14:00 | Groupe2 | decouverte | 120 | 0.46 GB |
| 14:04 | Groupe2 | Impro_1 | 120 | 0.69 GB |
| 14:11 | Groupe3 | Impro1 | 30 | 0.19 GB |
| 14:11 | Groupe3 | impro2 | 30 | 0.20 GB |

## Per-student files and metadata

The analysis of each student needs information that is not in the Motive files: first name, session (date, time,
instructions) and interface. It is kept in the metadata table ({func}`~elise_prompt.session.metadata_template`) and
written into the per-student files by {func}`~elise_prompt.io.export_avatars`.
