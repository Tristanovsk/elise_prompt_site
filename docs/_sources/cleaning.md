# Cleaning

Motive loses an avatar when too few of its markers are seen (occlusions by the instruments or by the other students),
and may then leave a gap, hold the last pose or swap markers between bones. {func}`~elise_prompt.clean.clean` applies:

| step | function | default |
|---|---|---|
| implausible positions set to NaN: out of the capture volume, jumps faster than `max_speed`, farther than `max_deviation` from the running median (0.25 s), values held strictly constant for more than `frozen_s` | {func}`~elise_prompt.clean.flag_glitches` | 6 m/s, 0.25 m, 0.1 s |
| identity swaps: two skeletons closer than `min_distance` (hips); the one farther from its usual place is removed | {func}`~elise_prompt.clean.flag_glitches` | 0.35 m |
| sign continuity of the quaternions ($q$ and $-q$ are the same rotation) | {func}`~elise_prompt.clean.quaternion_continuity` | |
| linear interpolation of the gaps shorter than `max_gap` (quaternions renormalized) | {func}`~elise_prompt.clean.fill_gaps` | 0.5 s |
| Savitzky-Golay smoothing of the positions (order 3) | {func}`~elise_prompt.clean.smooth` | 0.15 s |
| removal of the leading and trailing frames where all the avatars are lost | {func}`~elise_prompt.clean.trim` | |

The thresholds come from the takes of January 22, 2026: in the clean takes, the hands of the students never exceed
4 m/s and the hips 1.5 m/s, whereas Groupe3 Impro1 shows jumps of more than 100 m/s, values held over several frames
and skeletons fitted on the markers of another student (a 3.7-m jump of the hips in one frame).

The swap test assumes that the students mostly stay at their place (seated or standing at their interface): it should
be revised for sessions where they walk around or touch each other.

The longer gaps stay NaN and are flagged in the `lost` variable; the gestures are not detected there.
{func}`~elise_prompt.clean.quality_report` gives, per avatar, the missing fraction, the number and the longest duration
of the tracking losses, the glitches and what remains missing after cleaning. It is the first table of each dashboard.

The derivatives (velocity, acceleration, jerk) are computed with Savitzky-Golay filters as well
({func}`~elise_prompt.features.derivative`), which smooth and differentiate in one step.
