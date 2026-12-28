# APES v1.3.3 · Pilot guide

**NASSP V8 • Orbiter 2016 Beta r90 • Windows x86**

This package is for the 32-bit simulator only. Keep your V9 installation and its 64-bit DLL separate. Both editions use version 1.3.3.

Take a Hasselblad still through a command module window, record a Maurer movie at a window or through the sextant, or run Apollo 9’s four-camera S065 experiment. The APES MFD shows the selected station and saves the results by mission and roll.

[Compatibility checkout](Compatibility-checkout.md) · [Credits](CREDITS.md) · [Software notices](THIRD-PARTY-NOTICES.txt)

## Set exposure on the B3 Hasselblad

Use the right B3 latch or **B3 → HBL**. The 500 EL floats side-on into the view you were using when you called it. It stays there when you turn your head. If space is tight, look toward an open part of the cabin and use **B3 → HBL** again. Click the numbered rings on the lens. Left-click for a faster shutter or a higher f-number. Right-click to go back. Click the front lip or glass to change lenses. The two lenses remember separate settings during the session.

| Lens | Ring closer to the camera body | Ring closer to the glass |
|---|---|---|
| 80 mm Planar | Aperture, f/2.8 to f/22 | Shutter |
| 250 mm Sonnar | Shutter | Aperture, f/5.6 to f/45 |

The aperture moves in half stops. Both shutters offer 1 second, then 1/2, 1/4, 1/8, 1/15, 1/30, 1/60, 1/125, 1/250 and 1/500 s. Both start at **1/250 s and f/8**. The camera arrives selected. Click the **center of the window** to place it after adjusting the lens. To check the settings again or move to another window, click the body. Press the hand release or **SHT** to save a still. Wait for the film advance to finish before adjusting a ring.

The settings change brightness in the preview and saved PNG. EV compensation is separate. To darken by one stop from the default, use 1/500 s at f/8 or 1/250 s at f/11. APES samples one rendered frame. It does not simulate motion blur, depth of field or bulb exposures. Each filename carries the setup, for example `80mm - 1-500s - f11`. Changing a lens or a setting keeps the current roll. The four-camera S065 array keeps its own exposure sequence.

## Maurer speed selector

The Maurer MODE lever turns on the round collar at the base of the arm. It keeps its setting when you move the camera or change lenses. Read the speed at the short end with the red dot. The longer arm is the grip. Click the lever to step through the speeds or click a printed number between takes. All five window positions face the raised selector toward the crew. The grip dial and the APES MFD show the same setting. Recording locks the speed.

## Set up the Maurer in hand

In the command module virtual cockpit, click the B3 inventory card or left latch. Look forward over the panel from the same seat. The Maurer arrives already selected. Left-drag a plain part of the case to turn it. Right-click the plain case to return to the starting view. A left click on the case shows the current settings.

| Control | Action in hand or at a window |
|---|---|
| Frame rate | Left-click MODE to cycle through 1, 6, 12 and 24 fps, or click a visible rate. |
| Shutter speed | Right-click MODE or left-click the small round dial beside the lens. Right-click the dial to go back. |
| Aperture | Left-click the side of the lens barrel to open the iris. Right-click to close it. When the case hides the barrel, hold Shift and use the same buttons on MODE. |
| Lens | Left-click the front rim or glass to swap between 18 and 75 mm. You can also hold Shift and left-click the barrel. |

Click the center of the chosen window to mount the camera. The settings carry over. The mount fixes the viewing angle. Click the release to start or stop a powered take. Stop recording to change the settings. Click B3 again to stow. The right latch serves the Hasselblad.

## Fixed Maurer mount and shutter

At Windows 2 and 4, look for the black C-shaped rail on the orange lower window rim. Its rectangular block stays in place when the camera returns to B3. Select the camera, then click the glass to attach it. The shoe lands on the block. The camera sits lower and farther left at Window 2 to clear the sloping edge. The case sits vertically in the channel. Its mirror faces forward along the spacecraft X axis. The wheel stays fixed. Stow COAS for a clear view at Window 2. Click the front rim to swap lenses or the case to transfer. Click the wired red hand release to start or finish recording.

Click the small shutter dial on the camera beside the lens, right-click the visible MODE plate, or select **SHR** (B) on the Maurer main page. **SHT** still takes a photograph. Each frame rate accepts 1/60, 1/125, 1/250, 1/500 and 1/1000 second. MODE or **FPS** changes frame rate alone. Both settings stay with the camera during a session. Stop the take to change them.

Window exposures use simulated half stops from f/2.8 to f/22. At 1/250 s, f/8 is the original neutral brightness. Moving to f/5.6 doubles the exposure and moving to f/11 halves it. The effect applies to the preview, PNG and MP4. The window MFD buttons **F+** and **F-** raise and lower the f-number. The sextant retains its fixed f/8 optics and separate EV trim. Window filenames include both settings, for example `f5.6 - 1-250s`. Bright values can clip. Each exposure samples one simulator frame without motion blur.

The magazine needle and MFD show film remaining. The red end lamp illuminates at zero and remains visible for at least 1.5 seconds across automatic rollover. The green lamp indicates recording. New magazines hold 5,200 frames. At the selected rate, 130 ft lasts about 86 min 40 s at 1 fps, 14 min 27 s at 6 fps, 7 min 13 s at 12 fps or 3 min 37 s at 24 fps if every frame arrives. A partially exposed older roll keeps its original capacity.

## Maurer framing

Each ivory utility lead has a single slack loop between its plugs. At Windows 1, 3 and 5 the Maurer has a handgrip under the body. Each handheld pose stays steady. Both mounted positions stay aligned with the docking axis. The side views look through their respective windows. At the hatch the grip sits under the case and the lens looks directly through the round pane. Use the live view to check framing before recording. The 75 mm lens gives a narrower field than the 18 mm lens.

## Cockpit detection

APES checks the four side and rendezvous window rims and the center hatch, using the NASSP V8 cockpit mesh. APES adds its equipment as separate meshes. It leaves the installed cockpit mesh in place.

## Install or upgrade

1. Use a writable copy of Orbiter 2016 Beta r90 (190914) with NASSP V8, the matching 32-bit D3D9Client (tested with 210722) and Lua 5.1. Install and enable XRSound 2.0 for cockpit audio. The simulator, NASSP, sound engine and graphics client are separate downloads.
2. Close Orbiter. Open the ZIP and back up any existing files listed in `Doc/APES/manifest.sha256`, including custom placements in `Config/APES/CameraLockers.cfg`. Back up the old manifest too.
3. Extract **APES-v1.3.3-NASSP-V8-x86.zip** into the folder containing **Orbiter_ng.exe**. Keep the DLL, meshes, sounds and textures together. Check `Modules/Plugin/APES.dll` under **Properties → Details** for version **1.3.3**.
4. With Orbiter closed, set `CustomCamMode = 1` in `D3D9Client.cfg`. Start **Orbiter_ng.exe** and enable **D3D9Client** and **APES** in the Modules tab. Load a V8 Apollo 9 orbital scenario and enter the command module virtual cockpit. Keep focus on Gumdrop. Select APES on a spacecraft MFD for the preview and sequencer.

Use your existing compatible cockpit and saves. The ZIP excludes NASSP scenarios and checklists. See the [cockpit checkout](Compatibility-checkout.md). **AIM** goes directly to mounted camera controls. You can rotate the Maurer while setting it up in hand.

## Personal B3 shutter sound

APES includes a synthesized click and film advance. To use your own recording for the single Hasselblad, close Orbiter and place a complete shutter and wind WAV at **Sound/APES/Hasselblad-500EL-local.wav**. The archive leaves that file alone. For a match to the drive flag, use mono 48 kHz 16-bit PCM with 80 ms for the shutter followed by 680 ms for the motor.

At startup APES prefers the local WAV. If XRSound rejects it during loading or playback, APES tries the standard sound. Check the **APES 500 EL** lines in Orbiter.log for the selected file and each saved frame. To restore the standard sound, close Orbiter and move your local WAV out of the folder. The S065 array uses separate sounds.

## First picture

Leave Panel 15 and Panel 16 off for this test. Choose **B3 → HBL** on the MFD. Check the lens when the Hasselblad arrives in front of you, then click the center of **Window 2**. Confirm the window number at the top of the MFD. Wait for a live image and press **SHT**. Look in `APES Photos/Apollo 9` under the Orbiter folder.

| Mount | Utility power | Equipment |
| --- | --- | --- |
| Windows 1 through 5 | Self-powered | Single B3 Hasselblad, including its filter presets |
| Windows 1, 2 and 3 | Panel 15, left | Maurer DAC |
| Window 3 | Panel 15, left | S065 array with all four leads and controller connected |
| Windows 4 and 5 | Panel 16, right | Maurer DAC |
| Sextant on Panel 121 | Panel 100 | Maurer DAC with adapter |

## B3 cameras

**Hand release.** In the spacecraft virtual cockpit, left-click the woven grip at 1, 3 or 5 or the separate red-capped release at 2 or 4. The trigger moves and returns. For the single Hasselblad, press the separate red button or its black grip. The Hasselblad takes one still. The Maurer starts a movie at 12 fps by default, or at the last speed you selected for that spacecraft in the current session. Click again to finish the MP4. The release waits for a fresh frame and mission time. A second click during startup cancels it. Right-click the Maurer grip between takes to cycle 1, 6, 12 and 24 fps. The grip dial, camera MODE lever, underside indicator and APES FPS button share one setting. The Hasselblad uses only the shutter button. Keep CSM focus and allow the film drive to finish. Use the MFD for additional settings, the sextant and automatic S065 passes.

**Window fit.** The Maurer has a white utility lead at every window. Each of the five stations has separate white cord routes for its two lens stops. If the S065 controller is connected, the array owns Panel 15. A Maurer at 1 or 2 must wait or move to 4 or 5. The single B3 Hasselblad is handheld at all five windows. The lens stays close to the glass and the exposure rings face the nearest crew seat. Swapping lenses keeps the same aim and changes the field of view. The fixed black rails on Windows 2 and 4 belong to the Maurer. No panel power is required.

**Cockpit sound.** With XRSound, the Maurer motor starts after the first successful MP4 frame and stops when the take ends. The packaged motor cue is shared across recording speeds.


The B3 placard or left latch selects the **Maurer 16 mm DAC**. The right side selects the **Hasselblad 500 EL**. The MFD shortcuts are **B3 → DAC** and **B3 → HBL**. Repeat the same choice to stow that camera. Wait for each transfer to finish.

![B3 placard and right-hand selection area](../media/01-b3.jpg)

- **Position the Maurer.** Look for the woven handle at 1, 3 and 5 or the bracket at 2 and 4. Stow COAS at Window 2. The sextant retains its own adapter.
- **Move a camera.** Either B3 camera arrives ready for a window click. For a camera already at a window, click the body, then the center of the chosen window. **WIN** cycles the MFD view. Look at the station title before shooting.
- **Change lenses.** On the Hasselblad, click the front lip or glass to swap the 80 and 250 mm lenses. Stop recording before changing the Maurer lens. At all five windows the Maurer takes 18 and 75 mm lenses. The camera body shifts 23.62 mm to keep the front of the lens in place. The 5 and 10 mm lenses are unavailable on these mounts.
- **Aim.** The view is fixed forward at Windows 2 and 4. The other three Maurer positions look directly through the lens. For other adjustable camera views press **AIM**, then **LFT**, **RGT**, **UP** or **DWN**. **STP** changes the step between 0.5°, 2° and 5°. **CTR** recenters the view. **BCK** returns to the main page.
- **Take a still.** Use **FLM** for film, **FLT** for filter and **EV− / EV+** for half-stop exposure changes on the Hasselblad. Press **SHT** when the image is live.
- **Listen for the 500 EL.** On the B3 Hasselblad, each saved shot gets one shutter click followed by one motor advance. With XRSound enabled, listen from inside the cabin. The white flag at the gold fitting turns once. Wait for **WIND** to clear before shooting again, changing lenses or moving the camera. The same cycle works with either lens and with a single-camera experiment preset.
- **Set FPS on the camera.** Between takes, left-click the MODE lever to step through 1, 6, 12 and 24 fps. Click a printed speed to select it directly. The plate follows the camera orientation. Use the red dot to read speed or click the MODE arm to cycle speeds. The cockpit message confirms the selection. The TIME marking does not set a timer. The grip starts and stops the take.
- **Set the movie speed on the MFD.** Select the mounted Maurer. On the main page use **FPS** (F) to cycle through 1, 6, 12 and 24 frames per second. The default is 12. Use 24 for smoother motion when the camera feed can keep up, or 6 for a longer roll.
- **Record.** Press **REC**, check the green lamp and look for **REC MP4** and a rising frame count. Press **END** and wait for the saved message before moving the camera, changing speed, switching vessels or closing Orbiter. Movie files contain the camera image only. The cockpit sounds and MFD controls stay out of the recording.

| Hasselblad lens barrel | Maurer controls on an earlier mount |
| --- | --- |
| ![Hasselblad lens and body](../media/hasselblad.jpg) | ![Earlier Maurer installation](../media/maurer.jpg) |

### Through the sextant

Power the **Panel 100** utility circuit. Open the optics cover and stow the native **right eyepiece**. Wait until it stops moving. Click the Maurer body, then the blank strip between the **SHAFT** and **TRUNNION** readouts on Panel 121. If the eyepiece blocks the transfer, wait until it clears and click the strip again. Confirm **SXT** on the MFD. Aim with the spacecraft’s shaft and trunnion controls. On V8 the shaft, trunnion and cover are sampled from the command module roughly four times per second while the Maurer is seated. Allow a moment after slewing. The alternate dual-view line of sight is unavailable from the V8 save fields.

![Panel 121 with SHAFT lower left and TRUNNION upper right, above the open eyepiece socket](../media/sextant.jpg)

## S065 at Window 3

**Manual release in the virtual cockpit**  
Connect the controller case to show the black hand grip with four white dots and a red button beside the array. Left-click its grip or cap once per cycle. The case still connects or disconnects power. Keep CSM focus and wait for the drives to finish winding. The cockpit message confirms each cycle or explains a hold. The MFD can stay closed for the entire manual sequence. Use **SHT** as an alternative or **PAD** for a scheduled pass. The hand release is locked while a pass is armed or running.

Leave the hatch window clear. Switch on **Panel 15**. Click either A10 grip or the lid once. **One bracket carries four bare cameras together.** The four magazines stay in A10 until you load them.

![A10 lid and latch positions](../media/05-a10.jpg)

| Step | Crew action | What to expect |
| --- | --- | --- |
| 1 · Wire the drives | Left-click the rear face of each **motor housing** with a side receptacle. Follow the housing around the rotated cameras. The square camera backs are for magazines. | Four white leads, one confirmation per camera. The side socket takes a metal plug. Left-clicking the drive back again leaves it connected. |
| 2 · Connect power | Click the controller box on the bracket where the four leads meet. | A common cord runs to Panel 15. |
| 3 · Dry cycle | With all four backs empty, press the red release. | The four flags turn. No film is consumed. |
| 4 · Load | Click the center of each bare **camera back** in turn. Wait for each magazine to seat. | Each matching magazine moves from its A10 pocket to its camera. |
| 5 · Withdraw slides | Click each black pull tab. The green BB magazine also accepts a click on the pale rear grip beside its pull. | All four slides must be out. Look from an angle for a hidden tab. |
| 6 · Loaded checkout | Press the release once and let the drives finish winding. | Each roll advances one frame. This check saves no photographs. |
| 7 · Expose | Press the release again. | One exposure set saves four images, one per roll. The separated shutter sounds cue a simultaneous exposure. |

![Bare S065 camera backs, drive connections and the bracket-mounted controller](../media/S065-bracket-controller.jpg)

The illustration shows the mounting hardware and connector positions. The installed leads follow the fitted cabin routes. The locker and single-camera pictures show earlier cockpit views for orientation.

### Inspect the four bands

At Window 3 use **CAM** to select the S065 view if needed. **FLM** toggles the four-panel preview. **FLT** steps through single bands. The MFD places **C and B** on top, **D and A** below. A shot records all four bands even when you inspect just one.

| Camera | Film / Wratten filter | Developed image |
| --- | --- | --- |
| A | SO-180 / 15 | Vivid false-color infrared |
| B | 3400 / 58 | Pale green monochrome |
| C | SO-246 / 89B | Near-infrared black and white |
| D | 3400 / 25A | Red-band black and white |

APES estimates near-infrared from the simulator’s visible RGB image. The comparison below uses one synthetic scene to show how water, vegetation and color targets change across bands. These images cannot provide measured spectral data.

![Comparison of four processed versions of a synthetic landscape, labeled A through D](../media/S065-filter-comparison.png)

### Run an automatic pass

In Apollo 9 Earth orbit, complete the loaded checkout, then enter the planned values manually on **PAD**. Choose seconds or ground-track kilometers with **UNT**. Set the spacing with **I− / I+** and the number of four-picture sets with **N− / N+**. 

**To schedule the first exposure**

1. On **PAD**, compare the live MET with the desired start. Press **MET** (E) and enter an absolute future mission time in **HHH:MM:SS**, for example **021:58:00**. Press Enter to accept or Esc to cancel. The suggested time is about one minute ahead.
2. Press **BCK**. With the array loaded, checkout complete, Panel 15 on and a live Window 3 feed, press **ARM** (R). Entering a time alone leaves the pass disarmed.
3. Check **ARMED** and the target MET. A countdown appears when space permits. The first four photos use the first fresh frame at or after the target. Each file shows the actual frame MET. Time intervals follow the requested start. Ground distance starts at the first photograph.
4. Press **END** to cancel a waiting start or stop a running pass. **PAD → NOW** (O) clears the time. Press **BCK → RUN** to start immediately.

Keep this MFD open and Gumdrop in focus. A lost feed, power, readiness or clock cancels the pass. A missed interval stops the timed pass without filling in missed photos. After a reload, set up and arm a new pass. Stay at 1x for checkout.

### Pack up

End the sequence. Reinsert each dark slide with its pull, then click the middle of that magazine to send it back to A10. Wait for all four to return. Click the ribbed plug at Panel 15 to disconnect the common cord and release. The controller case also toggles this connection. Pull each of the four smaller side plugs with a click, or right-click the rear of that drive if the plug is hidden. Either mouse button works directly on a fitted plug. Each disconnected lead disappears, leaving the fixed receptacle on the motor. Click the A10 lid to stow the bracket.

To reconnect, left-click each drive back or its empty socket. Connect the controller case and repeat the loaded checkout if the magazines are still fitted. Removing a lead cancels readiness and leaves the film counts unchanged.

## Find your images and movies

Each mission has its own folder under `APES Photos`. The camera name and roll number identify a folder even when a camera moves between windows. Still filenames carry the frame and setup details, including mission elapsed time, film, filter and exposure. A full roll starts a new folder. Keep the hidden `.apes` records with the photos to preserve numbering. The simulated S065 limits are 160 frames on A and 200 on B, C and D. The DAC allows 5,200 frames per magazine.

### Open or share a capture

| Camera | Still photograph | Movie |
| --- | --- | --- |
| Hasselblad 500 EL | 1536 × 1536 PNG | Still camera |
| S065 | Four 1536 × 1536 PNGs, one per roll | Still cameras |
| Maurer at a window | 1280 × 960 PNG | 1280 × 960 MP4 |
| Maurer on the sextant | 960 × 960 PNG | 960 × 960 MP4 with circular field |

The camera renders at its own resolution even on a small MFD. Open a PNG in a photo viewer or an H.264 MP4 in a video player. You can share just the finished files. Recipients need no Orbiter installation. Older photos and movies keep their original format and resolution.

APES records H.264 MP4 only. Recording requires Windows Media Foundation and its H.264 encoder. If the MFD shows **MP4 unavailable**, check the APES DAC messages in Orbiter.log and the Windows media features on your computer. A failed start leaves the film counter unchanged. You can still use the cameras for PNG photos. Choose a short, writable Orbiter folder if Windows rejects long filenames. APES abbreviates repeated details in long paths.

The film counter counts fresh camera images. The recording follows unpaused elapsed time. If Orbiter renders too slowly, the last image holds until a fresh one arrives. A full magazine starts another file on the next roll. End the take before copying a file. Stills share the same DAC magazine.

## Compatibility and troubleshooting

**Compatibility.** V8 pilot checks cover Beta 2675 and RC 2676 and 2680, on Orbiter 2016 Beta r90. Coverage varies by build. Use the [cockpit checkout](Compatibility-checkout.md) before a flight. On legacy D3D9 sketchpads, APES refreshes the filtered MFD preview at up to 10 Hz. Recording and full-resolution photos use the source camera frames independently.

- **Silent B3 Hasselblad.** Listen from the CSM cockpit with XRSound enabled. A saved photo starts the selected shutter and motor sound. If you only see **WIND**, look for the APES 500 EL entries in Orbiter.log. They report any skipped or failed request and check XRSound playback about 200 ms later.
- **Blank view or no fresh frame.** Confirm CSM focus, utility power for the Maurer or array, the MFD station and D3D9 custom cameras. A change of vessel can end a recording or a sequence.
- **Clock or sextant unavailable.** Give Orbiter write access to its own folder. APES reads the NASSP mission clock and CM optics via a temporary vessel file. Check Panel 100, optics cover, right eyepiece and camera seating. V8 does not require Saturn debug symbols.
- **Locker missing or cockpit gaps.** Check the complete archive and the cockpit version. Changed geometry or unavailable switches can limit physical controls. Report the Orbiter build, `NASSP_VERSION.txt`, scenario, vessel, action, expected result and APES lines from `Orbiter.log`. Include the APES revision, clock source and locker detection.
- **Roll back.** Disable APES, close Orbiter, restore your backups and remove only files newly added by the archive. Keep your saves and `APES Photos`.

All shutter, motor and plug sounds included in the ZIP are synthesized.
