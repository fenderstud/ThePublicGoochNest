# Watch MFD v1.0.0 for NASSP 8

**Orbiter Beta r90 · Windows x86 · NASSP 8 Beta 2675 or RC 2676**

Use **SET** for a duration, such as ten seconds. Use **MET** for a point on the spacecraft’s mission clock, such as a checklist event at 110 hours. Either alarm brings Orbiter back to **1×**. Press **ACK** to silence it.

**[Download the v1.0.0 ZIP](https://github.com/fenderstud/ThePublicGoochNest/releases/download/nassp8-watch-mfd-v1.0.0/NASSP8-WatchMFD-v1.0.0-x86.zip)** · [Release notes and SHA-256](https://github.com/fenderstud/ThePublicGoochNest/releases/tag/nassp8-watch-mfd-v1.0.0)

Use the versioned ZIP above. Leave the earlier unversioned audit archive quarantined if Windows flagged it.

![Astronaut Watch aboard Intrepid with the default one-minute countdown stopped, current MET above it and all twelve buttons visible](images/ready.jpg)

*Apollo 12, Intrepid. The top line shows the spacecraft’s live mission elapsed time (MET). The green digits show time remaining on a separate countdown.*

## 1 · Install and open Watch

1. Close Orbiter. Use the folder containing `orbiter_ng.exe` for your **32-bit r90** installation. Keep the 64-bit build in its own simulator folder.
2. Back up any existing `Modules/Plugin/WatchMFD.dll`, `Sound/WatchMFD/alarm.wav` and `Add-on Docs/WatchMFD` folder. Extract the ZIP into the Orbiter folder, merging the three folders. Skip the WAV if you want to keep a custom alarm.
3. Start Orbiter as usual. In **Launchpad → Modules**, expand **GoochNest** and check **WatchMFD**. Keep your usual graphics and NASSP modules enabled.
4. Load an Apollo scenario. In cockpit view, cycle **F8** to the glass cockpit if needed. If the display is off, press **PWR**. Press **SEL** and look for **Watch MFD**. Press **SEL** again for more modes. Click the side button next to Watch.

| Enable the module | Select the display |
| --- | --- |
| ![Launchpad Modules showing WatchMFD checked under GoochNest](images/launchpad.jpg) | ![The left MFD mode selector shows Watch MFD on page 2 with LShift-W](images/select.jpg) |
| Look under **GoochNest**. | Page order depends on your installed modules. Here the left display also offers **Left Shift + W**. |

## 2 · Try a ten-second countdown

On a fresh watch, check for **STOPPED** and **00:01:00**. Press **−1M** once. The adjustment buttons stop at ten seconds. Press **STA** and watch the green digits count down.

| While running | At zero |
| --- | --- |
| ![Countdown running with eight seconds left out of ten](images/running.jpg) | ![Yellow COUNTDOWN ALARM at zero and the ACK or STP prompt](images/countdown-alarm.jpg) |
| **SET 00:00:10** stays fixed while the time above it falls. | Press **ACK**. The preset returns, ready for **STA**. |

### Choose another duration

![Countdown duration input box with a one-minute preset](images/set.jpg)

Press **SET**, replace the value with a duration such as `000:02:30`, then press **Enter**. The range is one second to 24 hours. **SET** and **RST** preserve the running or stopped state. For a fresh countdown that waits for your signal, press **STP** before **SET**.

## 3 · Set an alarm by mission time

![Alarm at NASSP MET dialog offering 110:09:48](images/met-input.jpg)

1. Read the top **MET** line. Press **MET** to open the alarm box. A new alarm suggests a time about one minute ahead.
2. Accept the suggestion or enter a future target as `HHH:MM:SS`. Press **Enter**. Look for **AT** and **MET ALARM ARMED**. No press of **STA** is needed.
3. Press **OFF** to cancel before the target. Once the alarm sounds, press **ACK**.

| Armed on Intrepid | At the target |
| --- | --- |
| ![Intrepid MET 110:08:54 with a mission alarm armed for 110:09:48](images/met-armed.jpg) | ![Live MET matches the target at 110:09:48 and the yellow MET alarm appears](images/met-alarm.jpg) |
| The countdown stays stopped at ten seconds. | The top line matches **AT 110:09:48**. Only the MET alarm fired. |

**Before launch**, negative times move toward zero. At `-004:00:00`, a target of `-003:55:00` is five mission minutes ahead. During a hold, the MET alarm waits for the spacecraft clock. A countdown continues whenever simulation time advances.

## 4 · Button reference

| Left side | What it does | Right side | What it does |
| --- | --- | --- | --- |
| **STA** | Start or resume. | **MET** | Set and arm a future mission time. |
| **STP** | Stop the countdown and silence audio. | **OFF** | Cancel the MET target. |
| **RST** | Return to the preset. A running timer keeps running. | **+10** | Add ten seconds while stopped. |
| **SET** | Enter a duration and reset to it. | **−10** | Subtract ten seconds while stopped. |
| **+1M** | Add one minute while stopped. | **TST** | Preview the sound once. |
| **−1M** | Subtract one minute while stopped. | **ACK** | Silence audio and clear expired alarms. |

**ACK** leaves a running countdown alone when the MET alarm fires. **STP** also stops that countdown. **RST** and **OFF** do not silence audio that is already playing.

## 5 · During a mission

- **Time acceleration.** Pausing Orbiter pauses the countdown. At high acceleration a single simulation step may cross the target. Watch returns to 1× on that step and leaves the simulation at its new time.
- **Changing displays.** Both displays on the same vessel share one watch. You can switch MFD pages or vessels. An armed watch can still sound and change the simulation rate. Return to the vessel that owns the alarm to clear its indication.
- **Saving.** NASSP restores the spacecraft clock from the scenario. Watch presets and armed alarms last only for the current session. Set them again after reloading.
- **Sound.** Press **TST** to hear “Comms check. How do you read?” A real alarm repeats until **ACK** or **STP**, even if you pause. If you hear three chirps, check `Sound/WatchMFD/alarm.wav`. You can replace it with a PCM WAV while playback is stopped. If silent, check Orbiter in the Windows volume mixer.

## 6 · Compatibility and removal

**COUNTDOWN ONLY** means Watch cannot verify a live NASSP clock for this vessel. **MET SOURCE LOST** means an armed alarm no longer has a readable clock. Use **OFF** and check your focus vessel and build before rearming. Watch never invents a launch time. Countdown timing comes from Orbiter.

This build recognizes the original Saturn V, Saturn IB and LEM vessel modules from [Beta 2675](https://github.com/orbiternassp/NASSP/releases/tag/NASSP-V8.0-Beta-Orbiter2016-2675) and [RC 2676](https://github.com/orbiternassp/NASSP/releases/tag/NASSP-V8.0-RC-Orbiter2016-2676). The [compatibility report](Compatibility.md) covers 18 scenario runs across Apollo 5 and Apollo 7–12. Other builds, including any later final release, need separate verification.

**Missing from the menu?** Check that you enabled Watch in the same Launchpad you used to start the flight. The DLL belongs directly inside `Modules/Plugin`. Look through every **SEL** page.

**To remove Watch**, uncheck **WatchMFD** in Launchpad, close Orbiter and remove only the files you installed. See `Add-on Docs/WatchMFD/Install.txt` for the file list. Restore your backups. Keep any custom sound you want to reuse.

## Credits

- **Martha Gooch · The Gooch Nest** directed the Watch workflow and tested it in the simulator.
- **Martin Schweiger and the [Orbiter contributors](https://github.com/orbitersim/orbiter)** created the simulator, SDK, MFD interface and simulation clock. See the [Orbiter software notice](Orbiter-Notice.txt).
- **[Project Apollo – NASSP contributors](https://github.com/orbiternassp/NASSP)** created the spacecraft, mission scenarios and live mission clocks used here. **Jarmo Nikkanen, Peter Schneider and the D3D9Client contributors** provided the graphics client used for the cockpit screenshots.
- **Adobe Firefly** supplied the synthetic Liam voice in US English. The project added radio filtering, static and generated tones, with [NASA’s JSC-10013](https://ntrs.nasa.gov/citations/19760015149) as a technical reference. The callout is a modern simulation effect. It contains no archival Apollo transmission.

Watch MFD is an independent add-on. The Orbiter, NASSP and graphics client installations remain separate.
