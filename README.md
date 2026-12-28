# Running form coach

A treadmill running coach that runs entirely in the browser. Point your phone at yourself from behind or from the side, and it gives calm, encouraging voice cues, one at a time, about every 25 seconds.

**Live page:** https://aileene9-personal.github.io/runningcoach/

- **From behind:** cadence, bounce, hip drop, feet crossing the midline, arms crossing the body.
- **From the side:** cadence, bounce, landing reach (overstriding), knee drive, posture. Foot strike type is shown in the report as an estimate.
- Steady runs or intervals, with a 10-second warning before each hard section.
- Main focus setting (default: hip drop) that gets priority cues and praise when it's good.
- Long-run friendly: repeated cues back off, optional battery saver.
- End-of-run report with cadence and hip-drop charts, plus a short summary to paste into Strava or Coros.

Pose tracking is powered by Google's free MediaPipe Pose Landmarker model, running in the browser. No video leaves the device.

This is a training aid, not medical advice. Readings are estimates from a single camera. If you have pain, an injury or a health condition, see a doctor, physiotherapist or qualified running coach.

## How form is judged

| Reading | Measured as | Cue (Normal / Gentle) |
|---|---|---|
| Hip drop | Pelvis tilt averaged over mid-stance, relative to your own average tilt | above 6° / 8° |
| Overstriding | Shin angle at the moment the foot reaches the belt, confirmed by reach ahead of the hip | above 10° / 13° and more than 22 / 26 cm (170 cm runner, scaled to height, a little more above 10 km/h) |
| Bounce | Hip movement at your step rhythm, scaled by height | above 10 / 11 cm, or vertical ratio above 9 / 10% with bounce above 9 / 10 cm |
| Feet crossing | Share of landings past the midline, corrected for a tilted phone | above 50 / 60% of steps |
| Knee drive | Peak thigh angle plus trunk lean | below 35° / 30°, rising to 55° / 50° between 13 and 18 km/h |
| Cadence | Your target | 3 or more below target; about 5% slack in warm-up, recovery and cool-down |

A fault is cued once it has lasted about 6 seconds and only while it is still happening. Praise needs a reading that is clearly inside the limit. Because hip drop is relative to your own average, a pelvis that always sits lower on one side can't be told apart from a tilted phone.
