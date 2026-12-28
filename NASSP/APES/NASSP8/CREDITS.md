# APES credits · v1.3.3

[Back to the pilot guide](README.md) · [Third-party notices](THIRD-PARTY-NOTICES.txt)

## Camera hardware and flight testing

I’m Martha Gooch. I designed how the cameras work in the cockpit and tested the transfers, lockers and wiring in flight. I modeled and positioned the lockers, scaled the Hasselblad using dimensions and reference images, and made and applied the original Maurer markings. I used Cords-R-Us to fit the four camera leads and the cable to Panel 15.

**A. Bálint** modeled the Maurer camera bracket and researched the camera’s technical capabilities. I also thank A. Bálint for testing. Windows 2 and 4 use the supplied fixed CM bracket and right-angle mirror. APES supplies the mating rail and black window adapters. I marked the mounting locations in the NASSP cockpit. The [Apollo Operations Handbook, section 2.12, p. 2.12-66](https://www.ibiblio.org/apollo/ApolloProjectOnline/Documents/SMA2A-03-BLOCK%20II%20Volume%201%2019691015/aoh-v1-2-12-crew.pdf#page=70) describes the indexed 18 and 75 mm lens positions.

I used AI assistance with APES programming.

The packaged shutter clicks and motor wind are synthesized. Personal B3 sound files remain local and are excluded from the archive. The four S065 cameras expose together, with the clicks spaced out so you can hear each camera.

Thank you to **Karabiner83** for reporting the cockpit change in NASSP Folgers Alpha 441.

## Command module cockpit

The cabin visible in the guide and behind the equipment in flight comes from the [Project Apollo – NASSP](https://github.com/orbiternassp/NASSP) contributors. APES uses the cockpit and its native surface textures from the pilot’s NASSP installation.

- **jalexb88** contributed command module cockpit and panel geometry and graphics.
- **Jordan-64** contributed the side hatch at Window 3 and implemented the original [sextant and telescope eyepiece animations](https://github.com/orbiternassp/NASSP/commit/f706d0f9e79826d91a090604049f513726959a7a).
- **indy91** merged the [virtual cockpit integration](https://github.com/orbiternassp/NASSP/pull/1235).

## Simulator and tools

- **Martin Schweiger and the Orbiter contributors** provided [Orbiter](https://github.com/orbitersim/orbiter), its SDK and the GenericCamera example used as a reference for the camera feed.
- **Jarmo Nikkanen and the D3D9Client contributors** provided the graphics client and custom-camera interface.
- **Douglas Beachy** provided XRSound and its SDK. See the [XRSound SDK notice](XRSound-Notice.txt).
- **Lua.org and PUC-Rio** provided Lua. **Bitstream and the DejaVu contributors** provided the typeface used for the rebuilt Maurer 5 mm focus scale. No font installation is required.

## Historical references

The APES hardware draws on NASA’s [Apollo 9 S065 installation photograph S69-30123](https://www.nasa.gov/wp-content/uploads/2019/03/apollo_9_s065_set_up_in_cm_window_s69-30123.jpg) and the [Apollo Lunar Surface Journal dark-slide photographs](https://www.apollojournals.org/alsj/alsj-DarkSlide.html). The Smithsonian National Air and Space Museum collection records A20190311000 and A19790875000 provided camera and magazine references.

The film and filter assignments follow [NASA SP-275, page 9](https://ntrs.nasa.gov/api/citations/19720010681/downloads/19720010681.pdf#page=9) and [NASA TM X-1947, table III-I](https://ntrs.nasa.gov/api/citations/19700013371/downloads/19700013371.pdf#page=34). The visible color treatments, synthetic infrared estimates and roll limits are simulation choices.

## Camera and recording references

The [Apollo 9 press kit, p. 34](https://ntrs.nasa.gov/api/citations/19760066718/downloads/19760066718.pdf#page=63) gives the selectable sequence camera speeds. [NASA's Maurer camera settings, table 5-5](https://ntrs.nasa.gov/api/citations/19770025235/downloads/19770025235.pdf#page=69) give the vertical fields for the 5, 10, 18 and 75 mm window lenses. APES uses rectilinear projection. The wide-angle lens distortion and exact horizontal field remain approximations. The 4:3 digital window frame, pixel sizes and 12 fps default are simulation choices.

APES uses the [Windows H.264 encoder](https://learn.microsoft.com/en-us/windows/win32/medfound/h-264-video-encoder) and [MP4 file sink](https://learn.microsoft.com/en-us/windows/win32/medfound/mpeg-4-file-sink) when available. No separate video encoder is bundled.

## Window equipment

The handheld 500 EL uses a pushbutton release based on the [Apollo Operations Handbook, section 2.12, Fig. 2.12-34 and surrounding text](https://www.ibiblio.org/apollo/ApolloProjectOnline/Documents/SMA2A-03-BLOCK%20II%20Volume%201%2019691015/aoh-v1-2-12-crew.pdf#page=72). The [Smithsonian Apollo 11 mount record](https://www.si.edu/object/mount-hasselblad-camera-70mm-apollo-11%3Anasm_A19791651000) informed the earlier mounted version. The CM power plug and remote are modeled from the [NASA pilot equipment handbook, sections 2.13 and 2.16](https://www.apollolab.eu/tcc/wp-content/uploads/2020/TAXVIF/Annexes/07_JSC-07210PltOpsEquip.pdf#page=53). The EHC socket locations, finishes, shortened leads and button travel are estimates for this cockpit. The visible red button is a simulator cue. The handbook photograph of the selector shows the later -305 unit. The APES collar uses the four supported Apollo camera speeds. The Hasselblad release has no speed function. Cords-R-Us supplies the editable utility routes. Motor timing and sounds are illustrative.

The S065 wired hand release, four-dot collar and red cap are simulator controls. Their layout is an approximation for cockpit use.

The APES MODE control uses the supplied Maurer markings. Its mounting collar, pointer travel, underside click area, S065 connectors and cable boots are cockpit approximations. The four white leads and Panel 15 cord follow the saved Cords-R-Us routes with local bends at the plugs and clearance for camera C’s mounting foot.

The shape and top markings follow the Smithsonian National Air and Space Museum [Apollo 11 command module camera, image PS04](https://ids.si.edu/ids/deliveryService?id=NASM-A19980001000_PS04&max=900). The pivot hole follows the [lunar module camera, NASM2020-04779](https://ids.si.edu/ids/deliveryService?id=NASM-NASM2020-04779). See also [NASA JSC-07210, figures 2.1-1 and 2.1-2](https://www.apollolab.eu/tcc/wp-content/uploads/2020/TAXVIF/Annexes/07_JSC-07210PltOpsEquip.pdf#page=24). The dimensions, finish and underside indicator are estimates. The simulated positions retain the Apollo 9 rates.

The black C-shaped rails follow the orange trim on the two rendezvous windows. The rails, clearance feet and rectangular four-screw receivers are estimates based on cockpit photographs and the installed NASSP mesh. The reference photographs are excluded from this package.

The handheld Maurer uses the late Apollo grip and woven side panels from the supplied Rev J camera set. The grip fit, trigger travel, short cable and three handheld poses are APES estimates. The original grip file contains no verified attachment transform.

[CSM-101 launch stowage list Rev D, item 427](https://apollojournals.org/alsj/a410/A7StowageRevD_LaunchOnlyHSI-33793.pdf#page=20) identifies V36-752001. [Apollo Operations Handbook, Fig. 2.12-33](https://www.ibiblio.org/apollo/ApolloProjectOnline/Documents/SMA2A-03-BLOCK%20II%20Volume%201%2019691015/aoh-v1-2-12-crew.pdf#page=68) shows the mount, with shutter and magazine information on the adjacent pages.

The [Apollo 9 press kit](https://www.nasa.gov/wp-content/uploads/static/apollo50th/pdf/A09_PressKit.pdf#page=63) describes the 80 mm camera. The [NASA photographic equipment report](https://tothemoon.ser.asu.edu/files/apollo/apollo_experience_report_photographic_equipment_and_operations_during_manned_missions.pdf#page=57) lists the lens and shutter ranges. The click areas and simulated brightness response are APES implementations.
