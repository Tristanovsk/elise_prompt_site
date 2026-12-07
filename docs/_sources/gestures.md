# Gestures and their categories

## Segmentation

A gesture is a movement unit of an effector between two pauses. For each avatar and effector (left and right hands,
head, left and right feet), {func}`~elise_prompt.gestures.detect_gestures` computes the speed of the effector relative
to the body (the hands relative to the chest, the head relative to the hips), so that walking or turning does not count
as a gesture, and segments it with two thresholds (hysteresis): a gesture starts where the speed exceeds `on` and extends
both ways while it stays above `off`.

| effector | reference | on (m/s) | off (m/s) |
|---|---|---|---|
| LHand, RHand | Chest | 0.30 | 0.15 |
| Head | Hip | 0.20 | 0.10 |
| LFoot, RFoot | room | 0.35 | 0.18 |

Gestures separated by less than 0.1 s are merged and those shorter than 0.15 s dropped. The thresholds are a first
guess: they should be tuned on a few annotated minutes of video (see the roadmap).

## Descriptors

| descriptor | definition |
|---|---|
| `duration`, `start`, `end` | s |
| `peak_speed`, `mean_speed` | m/s, relative to the reference bone |
| `peak_position` | time of the peak speed over the duration (0: start, 1: end) |
| `n_peaks` | number of speed peaks (prominence > 30 % of the maximum) |
| `path_length`, `displacement` | length of the path and distance between start and end, in the body frame (m) |
| `straightness` | displacement / path length (1: straight line, 0: back to the start) |
| `height` | mean height relative to the chest (m) |
| `extension`, `extension_change` | mean distance to the chest, and its change between start and end (m) |
| `vertical_share`, `front_share` | share of the path along the vertical and the front axes |
| `smoothness` | log dimensionless jerk (Hogan and Sternad, 2009): higher is smoother |
| `bimanual` | correlation with the speed of the other hand (hands only) |

The body frame turns with the student: `front` is perpendicular to the shoulders, `up` is vertical
({func}`~elise_prompt.features.body_coordinates`).

## Categories from musicology

The categories proposed here are built on the gesture typologies of musicology. Three of them can be computed from the
motion alone; the others need the sound, the interface or the videos.

### Action type: energy profile (Schaeffer, Godøy)

Godøy (2006) transposes Schaeffer's typology of sound objects (*impulsion*, *entretien*, *itération*) to the gestures
that produce or follow them. It is computed for every gesture (`action`):

| category | criterion | examples |
|---|---|---|
| **impulsive** | short (< 0.5 s) or peak speed early and much higher than the mean | hit, tap, pluck, short pointing |
| **sustained** | continuous energy, single peak | bowing, sliding, slow tracing, swell |
| **iterative** | at least three pulses faster than 1 per second | tremolo, shaking, rubbing, rocking on the beat |

### Shape: kinematic form

`shape`: *stroke* (displacement under 10 cm), *reach* and *retract* (straight, away from or toward the chest), *raise*
and *lower* (straight, mostly vertical), *tracing* (long curved path), *oscillation* (back and forth in place) or *free*.

### Function (Jensenius et al., 2010; Cadoz, 1988; Delalande, 1988)

The functional typology of Jensenius et al. (2010) is the reference of the field:

| function | definition | sub-categories |
|---|---|---|
| **sound-producing** | gestures that produce or modify the sound (Delalande's *effective* gestures) | *excitation*, instantaneous or continuous; *modification*, parametric or structural; *selection* (Cadoz, 1988; Cadoz and Wanderley, 2000) |
| **sound-facilitating** | gestures that support the sound-producing ones (Delalande's *accompanying* gestures) | *support* (preparation, follow-through), *phrasing* (marking the phrases), *entrained* (body following the beat) |
| **sound-accompanying** | gestures that follow the sound without producing it | dancing, air-playing, tracing the melodic contour |
| **communicative** | gestures directed to the others | *endogenous* (for oneself), *exogenous* (to the other musicians or the audience): cues, glances, pointing |

The function of a gesture depends on the interface and on the sound, which are not in the motion files: the column
`function_hint` is therefore only a **candidate**, from simple rules
({func}`~elise_prompt.gestures.function_hint`): hands above the head or wide reaches are *communicative*; impulsive,
iterative and small gestures in the playing space are *sound-producing* (excitation); slow sustained and tracing
gestures are *sound-accompanying*; the remaining hand gestures (reaches, retracts, raises: preparation) and the head
gestures are *sound-facilitating*; iterative foot gestures (tapping the beat) are *sound-accompanying*. These hints are
meant to be checked against the videos and corrected, and the rules tuned for each interface (e.g. a hand above the head
is sound-producing on a vertical interface).

## Frequency: recurring and original gestures

{func}`~elise_prompt.gestures.cluster_gestures` clusters the gestures of each effector family (k-means on the
standardized descriptors) over one or several takes. Each cluster is labeled from its share of the family:

| frequency | share of the family |
|---|---|
| **recurring** | ≥ 15 % |
| **occasional** | 5 to 15 % |
| **rare** | < 5 % |

The gestures farther from their cluster centroid than 97 % of the family are flagged as **original**: they are the
first to look at in the videos. {func}`~elise_prompt.gestures.catalog` counts the gestures by any combination of
categories, e.g. `catalog(g, by=('interface', 'function_hint'))` for the classification by interface.

## References

- Cadoz, C. (1988). Instrumental gesture and musical composition. *Proceedings of the ICMC*, Köln.
- Cadoz, C. and Wanderley, M. M. (2000). Gesture-music. In M. M. Wanderley and M. Battier (eds.), *Trends in Gestural
  Control of Music*, IRCAM.
- Delalande, F. (1988). La gestique de Gould: éléments pour une sémiologie du geste musical. In G. Guertin (ed.),
  *Glenn Gould pluriel*, Louise Courteau.
- Godøy, R. I. (2006). Gestural-sonorous objects: embodied extensions of Schaeffer's conceptual apparatus.
  *Organised Sound*, 11(2), 149-157.
- Hogan, N. and Sternad, D. (2009). Sensitivity of smoothness measures to movement duration, amplitude, and arrests.
  *Journal of Motor Behavior*, 41(6), 529-534.
- Jensenius, A. R., Wanderley, M. M., Godøy, R. I. and Leman, M. (2010). Musical gestures: concepts and methods in
  research. In R. I. Godøy and M. Leman (eds.), *Musical Gestures: Sound, Movement, and Meaning*, Routledge.
- Leman, M. (2008). *Embodied Music Cognition and Mediation Technology*. MIT Press.
- Schaeffer, P. (1966). *Traité des objets musicaux*. Seuil.
