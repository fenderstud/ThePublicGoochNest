# APES v1.3.3 for Project Apollo – NASSP

Use the Maurer 16 mm camera to record H.264 movies, take Hasselblad stills, or run Apollo 9’s four-camera S065 experiment from the command module virtual cockpit.

## Choose your installation

| Simulator | Download | Instructions |
| --- | --- | --- |
| NASSP V9 · 64-bit Orbiter with D3D9 custom cameras | [APES-v1.3.3.zip](https://github.com/fenderstud/ThePublicGoochNest/releases/download/apes-v1.3.3/APES-v1.3.3.zip) | [Pilot guide](NASSP9/) · [Cockpit checkout](NASSP9/Compatibility-checkout.md) · [Credits](NASSP9/CREDITS.md) |
| NASSP V8 · 32-bit Orbiter 2016 Beta r90 with D3D9Client | [APES-v1.3.3-NASSP-V8-x86.zip](https://github.com/fenderstud/ThePublicGoochNest/releases/download/apes-v1.3.3/APES-v1.3.3-NASSP-V8-x86.zip) | [Pilot guide](NASSP8/) · [Cockpit checkout](NASSP8/Compatibility-checkout.md) · [Credits](NASSP8/CREDITS.md) |

[Release notes and downloads](https://github.com/fenderstud/ThePublicGoochNest/releases/tag/apes-v1.3.3) · [SHA-256 checksums](SHA256SUMS.txt)

Close Orbiter and back up existing APES files, including custom locker positions. Extract just the matching ZIP into your Orbiter folder. Enable APES and D3D9 custom cameras. Start V9 with `Orbiter.exe` or V8 with `Orbiter_ng.exe`. Load a compatible CSM save, enter the virtual cockpit and keep focus on the command module. The packages leave your scenarios and NASSP cockpit mesh in place.

## First flight

- **B3, right latch** brings the Hasselblad side-on into view. Click the lens rings to set aperture and shutter speed. Click the front rim to swap the 80 and 250 mm lenses, then click your preferred window. The camera runs on internal power.
- **B3, left latch** brings out the Maurer. Rotate the case to see the controls. Select the frame rate, shutter, aperture and lens. Click a window, switch on the matching utility and use the hand release to start and stop recording.
- **A10** holds the S065 assembly. Set it up at Window 3 and power Panel 15. Connect the controller and four camera leads. Run a dry cycle, load the magazines, withdraw the slides and run the loaded checkout. The next exposure saves one image to each roll. Use PAD for a timed pass. Infrared effects are simulated from RGB.

## Test coverage

**Flight checks.** On NASSP V9 Alpha 368, v1.3.3 saved two Hasselblad stills and a 30-second Maurer movie. All 360 video frames decoded. The S065 array completed its dry cycle, loaded checkout and four-roll save. The four images were black. The estimated view missed Earth, so confirmation of a daylight capture is still pending. Check for visible Earth detail in the Window 3 preview before starting a pass.

**Compatibility.** Offline checks covered V9 cockpit meshes from Alphas 368, 370, 441 and 483 and V8 meshes from 2675, 2676 and 2680. The V8 flight checks used APES v1.3.0. Use a copy of your save for the first flight.

Thanks to **A. Bálint** for the Maurer bracket model, camera capability research and testing, and to the **Project Apollo – NASSP** contributors for the cockpit. I used AI assistance with APES programming.

[All downloads](../../)
