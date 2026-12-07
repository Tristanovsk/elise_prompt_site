# Sonification

Listening to the motion data reveals what plots hide: who leads, who follows, when the group breathes together, the
periodicity of a gesture. Two approaches are provided.

## Parameter mapping: one voice per student

{func}`~elise_prompt.sonify.sonify_take` writes a stereo WAV file where each student drives a continuous FM voice:

| sound parameter | movement | details |
|---|---|---|
| pitch | height of the right hand relative to the chest | -0.6 to +0.5 m on `octaves` octaves (2), quantized to a scale; the voices are a fifth apart |
| loudness | quantity of motion | silent when the student is still or lost |
| brightness (FM index) | speed of the left hand | |
| stereo position | place of the student in the room (x of the hips) | |
| plucked notes | impulsive gestures | pitch from the height of the gesture, loudness from its peak speed |

```python
take.sonify('take.wav', speed=1.0, scale='pentatonic', base_note=48, start=30, end=90)
```

`speed` accelerates (2) or slows down (0.5) the playback; `scale` is one of `pentatonic`, `major`, `minor`, `dorian`,
`whole_tone`, `chromatic`.

## Gestures as MIDI notes

{func}`~elise_prompt.sonify.gestures_to_midi` writes each gesture as a MIDI note, one track and channel per student:
pitch from the height of the effector (feet an octave below the hands, head an octave above), velocity from the peak
speed, duration from that of the gesture. The file can be played or arranged in any sequencer. Needs `mido`
(`pip install elise_prompt[sound]`).

```python
from elise_prompt.sonify import gestures_to_midi
gestures_to_midi(take.gestures, 'take.mid', bpm=120)
```

## References

- Dubus, G. and Bresin, R. (2013). A systematic review of mapping strategies for the sonification of physical
  quantities. *PLoS ONE*, 8(12), e82491.
- Hermann, T., Hunt, A. and Neuhoff, J. G. (eds.) (2011). *The Sonification Handbook*. Logos.
