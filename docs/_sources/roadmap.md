# Roadmap

This first version (0.1.0, December 2026) is a draft: the processing chain runs from the Motive exports to the
dashboards and the sounds, but the gesture categories rest on thresholds and rules that have not been checked against
annotated videos yet.

## 1. Metadata

Fill in the metadata table (students, interfaces, instructions of each take) from the session documents, so that the
gestures can be classified by interface.

## 2. Validation of the segmentation and of the categories

Annotate a few minutes of video per group (gesture boundaries and functions, e.g. in ELAN), then tune the thresholds of
{data}`~elise_prompt.gestures.EFFECTOR_SETTINGS` and the rules of {func}`~elise_prompt.gestures.function_hint` per
interface, and measure the agreement (precision and recall of the boundaries, confusion matrix of the categories).

## 3. Markers and fingers

Use the labeled markers to check the bone positions in the occlusions, and the hand markers (if any) to describe the
grasp and the orientation of the hands (quaternions of `LHand`, `RHand`).

## 4. Sound and interface data

Synchronize the audio, MIDI or OSC logs of the interfaces with the motion: the sound-producing gestures could then be
identified from the sound onsets instead of the kinematics, and the gesture-sound relations measured (Caramiaux et al.,
2010, canonical correlation).

## 5. Group dynamics

Significance of the synchrony against surrogates (windows of one student shifted in time): the current maximum lagged
correlation reaches r ≈ 0.4 for independent signals, about what the first takes show. Then leader-follower analysis (Granger causality or transfer entropy of the quantity of motion), phases of the improvisation
(segmentation of the group synchrony), proxemics (interpersonal distances, orientation of the students toward each
other).

## 6. Real-time sonification

Stream the skeletons from Motive (NatNet) and the sonification to SuperCollider or Pure Data through OSC, for
sessions where the students hear their own gestures.
