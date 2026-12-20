# Watch MFD on NASSP 8

The x86 Watch candidate was tested with Orbiter Beta r90, build 190914, and the upstream NASSP 8 Beta 2675 and release candidate 2676 archives. GitHub marks both archives as prereleases. [Beta 2675](https://github.com/orbiternassp/NASSP/releases/tag/NASSP-V8.0-Beta-Orbiter2016-2675) · [RC 2676](https://github.com/orbiternassp/NASSP/releases/tag/NASSP-V8.0-RC-Orbiter2016-2676)

Watch reads the focus spacecraft’s native NASSP `MissionTime` after verifying that its vessel DLL matches a supported image. The two builds contain independently identified Saturn5, Saturn1b and LEM DLLs. The field location was verified from each DLL’s native `MISSNTIME` scenario writer. The audit compared live MET with the shipped scenario’s saved `MISSNTIME`. The differences were 0.010–0.024 seconds at the first sampled simulation step. Countdown durations follow Orbiter simulation time. Watch reports MET unavailable when the DLL identity is unknown.

The v1.0.0 release was rebuilt from the same Watch code. Its executable code section matches the tested DLL byte for byte. The differences are timestamps, the module date and compiler-generated type names. The scenario results below come from the earlier flight runs. The release rebuild did not undergo another flight test.

## Scenario results

Each test opened Watch in a disposable copy of the shipped scenario, started a ten-second countdown, observed Orbiter return from 10× to 1× at expiry, sent ACK, and saved a test scenario.

| Shipped scenario | Focus spacecraft | Beta 2675 | RC 2676 |
| --- | --- | --- | --- |
| Apollo 5 launch | LM-1 | Pass | Pass |
| Apollo 7 launch | AS-205, Saturn IB | Pass | Pass |
| Apollo 8 launch | AS-503, Saturn V | Pass | Pass |
| Apollo 9 launch | Gumdrop | Pass | Pass |
| Apollo 10 launch | Charlie Brown | Pass | Pass |
| Apollo 11 launch | Columbia | Pass | Pass |
| Apollo 11 powered-descent setup | Eagle | Pass | Pass |
| Apollo 12 launch | Yankee Clipper | Pass | Pass |
| Apollo 12 powered-descent setup | Intrepid | Pass | Pass |

Orbiter r90 owns registered module instances. The x86 Watch build leaves their deletion to Orbiter. Several initially inconclusive starts were rerun with the shutdown fix and a longer startup allowance.

A separate Beta 2675 test armed a native MET alarm on Intrepid at **110:07:07**. The audit fixture supplied the displayed target through Watch’s ordinary input callback. The alarm brought Orbiter back to 1× and the driver sent ACK.

## Cockpit walkthrough on RC 2676

The illustrated guide uses a separate Apollo 12 Intrepid session with the audit driver disabled. Watch was selected from the second page of the glass cockpit mode menu. The SET dialog accepted the default duration. Pressing −1M reduced the one-minute preset to ten seconds. The display showed RUNNING, COUNTDOWN ALARM at zero, then STOPPED with ten seconds restored after ACK.

The MET dialog suggested **110:09:48** at **110:08:48**. Enter armed the alarm. The display showed the alarm at exactly **110:09:48**, with normal time acceleration and the interval timer still stopped. ACK returned the display to MET ALARM OFF. These observations cover the visual indications and normal input dialogs. Audible output was not independently monitored.

The matrix covers one launch for each of the seven bundled Apollo missions and two lunar descent setups. Other saved checkpoints, mission phases and NASSP 8 build numbers remain outside this tested matrix.
