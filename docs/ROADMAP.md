# Project roadmap

**Current phase: planning.** The ideas below are proposals. The final scope and acceptance criteria are open.

## 1. Establish the driving baseline

Finish and evaluate [Assignment 4](https://github.com/itavs/AutonomousCar-Ex4) in its own repository. Before starting an extension, record the following here.

| Item | Evidence to capture |
| --- | --- |
| Reproducible version | Ex4 tag or full commit SHA, setup and controller settings |
| Physical performance | Repeated runs on a documented track, completed laps per minute, lap times, lane departures and interventions |
| Control reliability | Camera and control latency, response to missing frames, stop behavior |
| Known limits | Examples of missed lane boundaries, difficult corners and failure conditions |

The Ex4 minimum is one full lap in under 60 seconds while staying in the lane. Decide what counts as repeatable performance from a set of runs before selecting the final project baseline. No baseline revision has been chosen.

## 2. Select one testable extension

| Candidate | First question to test |
| --- | --- |
| Speed adaptation | Can a forward view predict an upcoming bend without frequent false alarms on straights? |
| Traffic lights | Can the car distinguish stop and go signals under different lighting conditions? |
| Obstacles | Can the system distinguish a blocked lane from an object beside the track? |
| Reverse and recovery | Can the computer command reverse reliably, and how will the system verify clearance behind the car? |
| Track learning | Can repeated observations locate the car along a lap accurately enough to anticipate turns? |
| Driver display | Can a viewer identify what the car detected and why it changed speed or stopped? |

Manual reverse is available through the phone controller. Computer control and rear clearance sensing still need verification. Parking and overtaking remain longer-term ideas.

## 3. Evaluate and demonstrate

1. Choose a scenario and define a measurable success criterion before testing.
2. Compare the baseline and the proposed behavior on the same inputs. Include at least one case where the feature should remain inactive.
3. Use simulation or controlled track runs to test how the car responds to its own decisions. Record conditions and failures as well as successes.
4. Compare lane departures, interventions and lap performance with the baseline. Explain any intentional trade-off, such as time spent stopped at a red light.
5. Prepare a short demonstration with reproducible steps, measured results and remaining limitations.

## Decisions to revisit

- Which Ex4 revision should serve as the reference, and how should its code be reused?
- Which extension fits the course expectations, available hardware and remaining time?
- Which measurements will determine whether to keep, revise or drop the extension?
