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

The `Capture Start Time` is written on a 12-hour clock without AM/PM (`01.59.11` for a take started at 13:59).
{func}`~elise_prompt.session.capture_start` takes the hour as AM or PM, whichever is closer to the time in the take
name, `Take <date> <hh>_<mm>_<group>_<label>` ({func}`~elise_prompt.session.parse_take_name`). The time in the name
alone is not reliable: it is the time the take was named, and the takes of `Groupe3`, all named `14_11`, started at
15:14 and 15:20. {func}`~elise_prompt.session.list_takes` gives the capture start in its `start` column, and
{func}`~elise_prompt.io.read_take` in the `take_start` attribute.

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

The groups of the session log (G4 to G7sup) are not those of the Motive take names (Groupe1 to Groupe3). Each group
played four scenes: free exploration (scene 1) then free improvisation (scene 1.2) on a first interface, and the same
on a second interface (scenes 2 and 2.2); each student changes interface between the two rounds.

| Motive take | start | group | scene | mode | rate (Hz) | size |
|---|---|---|---|---|---|---|
| Groupe1 Impro1 | 12:12:39 | G4 | 1.2 | free improvisation, interface 1 | 120 | 0.40 GB |
| Groupe1 Impro2Bis | 12:17:46 | G4 | 2.2 | free improvisation, interface 2 | 30 | 0.14 GB |
| Groupe2 decouverte | 13:59:11 | G5 | 1 | free exploration, interface 1 | 120 | 0.46 GB |
| Groupe2 Impro_1 | 14:02:55 | G5 | 1.2 | free improvisation, interface 1 | 120 | 0.69 GB |
| Groupe3 Impro1 | 15:14:03 | G6 | 1.2 | free improvisation, interface 1 | 30 | 0.19 GB |
| Groupe3 impro2 | 15:20:52 | G6 | 2.2 | free improvisation, interface 2 | 30 | 0.20 GB |

The other scenes have no Motive file: the session log names two takes that are not in the data
(`12_15_Groupe1_Impro2`, scene 2 of G4, and `14_11_Groupe3_decouverte1`, scene 1 of G6), and gives no take for the
other scenes, including both scenes of G7sup. In G6, a fifth student wore data gloves without a skeleton.

## Session log

The session log is the spreadsheet kept during the session (`Data_Optitrack_GROUPES_4_5_6_7sup_22janvier2026.xlsx`):
one row per scene and student, with the Motive take, the duration, the videos, the room recording, the interface and its
sound, the status of the group (prepared or not, observed another group or not) and the instructions.
{func}`~elise_prompt.session.read_session_log` reads it (the merged cells of the spreadsheet are carried down),
{func}`~elise_prompt.session.check_log` compares it with the takes, and
{func}`~elise_prompt.session.metadata_from_log` fills the metadata table from it, matching the students to the avatars
by their first name (letters only: a student written with a digit in the log matches the avatar without it):

```bash
elise-prompt log --check     # scenes of the log, take found or missing, durations
elise-prompt log             # also fill the metadata table (student and notes columns are kept)
```

The log of 22 January 2026 gives `12_11_Groupe1_Impro1` for scene 1 of G4 (about 3'10"), but the take starts at
12:12:39, seven minutes after the start of the group, and lasts 128 s, like the video of scene 1.2 (126 s): it is
scene 1.2, and the take of scene 1 is the missing one. {data}`~elise_prompt.session.LOG_CORRECTIONS` holds this
correction, applied by default.

## Videos and room recordings

The media directory ({data}`~elise_prompt.paths.MEDIA_DIR`, `data` next to the repository, or `ELISE_PROMPT_MEDIA`)
holds one folder per group with the video of each scene (`Groupe4_SCENE_12.mp4` for scene 1.2), the screen captures of
Motive and the room recording of the group (`220126_120646_TrMic.WAV`, 48 kHz stereo, no recording for G5).
{func}`~elise_prompt.media.media_index` lists them. The WAV files of the recorder hold their start time (Broadcast WAV
`bext` chunk), so that {func}`~elise_prompt.media.take_audio` cuts the part of a recording that matches a take from its
capture start.

The clocks of the recorder and of the Motive computer are not synchronized. The scene videos hold both the movement
and the sound, and link the two clocks:

- {func}`~elise_prompt.media.locate_audio` finds the sound track of a video in the room recording (GCC-PHAT on 20 s
  windows, which agree within 10 to 40 ms): start of the video on the recorder clock;
- {func}`~elise_prompt.media.video_lag` fits the motion of the video by cells of the image
  ({func}`~elise_prompt.media.video_motion`) to the quantity of motion of the take: start of the video in the take.

In the four takes of 22 January 2026 with a room recording (G4 1.2, G4 2.2, G6 1.2, G6 2.2), the recorder clock is
2.2 s behind Motive. This is {data}`~elise_prompt.media.RECORDER_LAG_S`, the default `lag` of `take_audio` (pass
`lag=0` for the clocks as they are). {data}`~elise_prompt.media.VIDEO_LAGS` holds the start of each video in its take;
G5 has no room recording, and {func}`~elise_prompt.media.take_video_audio` gives its sound from the videos. Both values
hold for the session of 22 January 2026 only: the clocks are set by hand, so measure them again for a new session with
`elise-prompt align` (reads every take and video; needs ffmpeg).

```python
from elise_prompt import list_takes, media

takes = list_takes()
index = media.media_index()
t = takes.iloc[0]
rec = media.find_recording(t.start, t.duration_s, index)
time, x, sr = media.take_audio(rec.path, t.start, t.duration_s, pad=5)
time_db, level = media.loudness(x, sr)        # room level in dBFS, 10 values per second
```

```bash
elise-prompt align -o align.csv   # video lag and recorder clock of each take with a video
```

## Per-student files and metadata

The analysis of each student needs information that is not in the Motive files: first name, session (date, time,
instructions) and interface. It is kept in the metadata table ({func}`~elise_prompt.session.metadata_template`, or
{func}`~elise_prompt.session.metadata_from_log` from the session log) and written into the per-student files by
{func}`~elise_prompt.io.export_avatars`. With the metadata, the gesture table has the columns `interface`,
`session_group`, `scene`, `round` and `mode`.
